<script lang="ts">
  import axios from "axios";
  import debounce from "debounce";
  import { get, getDatabase, ref, set, update } from "firebase/database";
  import { onMount } from "svelte";
  import { Link } from "svelte-routing";
  import { writable } from "svelte/store";
  import { games, header } from "../utils/data";
  import { firebase } from "../utils/firebase";
  import {
    phaseGroupSetsQuery,
    streamQueueQuery,
    tournamentQuery,
  } from "../utils/gqlQueries";
  import type {
    Commentator,
    GameInfo,
    Player,
    QueuedMatch,
    QueuedPlayer,
    ScoreboardsSimple,
    Teammate,
    UpdateData,
  } from "../utils/types";

  interface GrandFinalResetContext {
    tournamentId: string;
    phaseGroupId: string;
    submittedSetId: string;
    players: [Player, Player];
  }

  const players = writable<Player[]>([]);
  const commentators = writable<Commentator[]>([]);
  const scoreboardId = writable<string>("");
  const scoreboards = writable<ScoreboardsSimple[]>([]);
  const gameInfo = writable<GameInfo>({ title: "sf6", round: "" });
  const isTeams = writable<boolean>(false);
  const tournamentUrl = writable<string>("");
  const tournamentId = writable<string>("");
  const currentSetId = writable<string>("");
  const streamChannel = writable<string>("");
  const leftTeammates = writable<string[]>([]);
  const rightTeammates = writable<string[]>([]);
  const queueBusy = writable<boolean>(false);
  const isTransitioning = writable<boolean>(false);
  const isLoading = writable<boolean>(false);
  const errMsg = writable<string | null>(null);
  const nextMatchHasTBD = writable<boolean>(false);
  const awaitingMatchLoad = writable<boolean>(false);

  const grandFinalResetContext = writable<GrandFinalResetContext | null>(null);

  let currentStartGGSet: any | null = null;
  let forcedGrandFinalResetSet: any | null = null;
  let lastVisibleStreamSets: any[] = [];
  let queueOrderOverride: string[] = [];
  let queueOrderInitialized = false;
  let activeTournamentSlug = "";
  let lastLoadedGameId = "";
  let scoreboardWrite: Promise<boolean> = Promise.resolve(true);

  const submittedSetIds = new Set<string>();

  const getSetId = (setData: any): string => {
    return setData?.id?.toString() ?? "";
  };

  const getGameId = (setData: any): string => {
    return setData?.event?.videogame?.id?.toString() ?? "";
  };

  const normalizeGameName = (name: string | null | undefined): string => {
    return (name ?? "")
      .normalize("NFKD")
      .toLowerCase()
      .replace(/[^a-z0-9]/g, "");
  };

  const resolveScoreboardGame = (setData: any): string => {
    const videogame = setData?.event?.videogame;

    const gameNames = [
      normalizeGameName(videogame?.name),
      normalizeGameName(videogame?.displayName),
    ].filter(Boolean);

    const matchedGame = games.find((game) =>
      gameNames.includes(normalizeGameName(game.name)),
    );

    if (matchedGame) {
      return matchedGame.data;
    }

    const aliases: Record<string, string> = {
      streetfighter6: "sf6",
      streetfighteriii3rdstrike: "sf33s",
      streetfighteriiithirdstrikefightforthefuture: "sf33s",
      superstreetfighter2turbo: "st",
      avatarlegends: "avatar",
      avatarlegendsthefightinggame: "avatar",
      marveltokonfightingsouls: "tokon",
      undernightinbirthii: "uni2",
    };

    for (const name of gameNames) {
      const gameKey = aliases[name];

      if (gameKey && games.some((game) => game.data === gameKey)) {
        return gameKey;
      }
    }

    return "sf33s";
  };

  const getPhaseGroupId = (setData: any): string => {
    return setData?.phaseGroup?.id?.toString() ?? "";
  };

  const normalizeScore = (score: number): number => {
    return Number.isFinite(score) ? Math.max(0, Math.floor(score)) : 0;
  };

  const serializeFirebaseData = <T,>(data: T): T => {
    return JSON.parse(JSON.stringify(data));
  };

  const copyScene = (scene: string): void => {
    navigator.clipboard.writeText(
      `${window.location.origin}/${scene}/${$scoreboardId}`,
    );
  };

  const writeScoreboard = (
    updatedPlayers: Player[],
    updatedGameInfo: GameInfo,
  ): Promise<boolean> => {
    if (!$scoreboardId || updatedPlayers.length < 2) {
      return Promise.resolve(false);
    }

    const db = getDatabase(firebase);
    const reference = ref(db, `/scoreboards/${$scoreboardId}`);

    const updateInfo: UpdateData = serializeFirebaseData({
      players: updatedPlayers.map((player) => ({
        ...player,
        score: normalizeScore(player.score),
      })),
      commentators: $commentators,
      gameInfo: updatedGameInfo,
      startGGUri: $tournamentUrl,
    });

    scoreboardWrite = scoreboardWrite
      .catch(() => false)
      .then(async () => {
        try {
          await update(reference, updateInfo);
          return true;
        } catch (err: any) {
          errMsg.set(err?.message ?? "Error updating scoreboard.");
          return false;
        }
      });

    return scoreboardWrite;
  };

  const updateScoreboard = (): Promise<boolean> => {
    return writeScoreboard($players, $gameInfo);
  };

  const debouncedUpdate = debounce(() => {
    void updateScoreboard();
  }, 3000);

  const scheduleScoreboardUpdate = (): void => {
    debouncedUpdate();
  };

  const runQueueOperation = async (
    operation: () => Promise<void>,
    transition = false,
  ): Promise<void> => {
    if ($queueBusy) {
      return;
    }

    queueBusy.set(true);
    isLoading.set(true);
    isTransitioning.set(transition);
    errMsg.set(null);

    try {
      await operation();
    } catch (err: any) {
      errMsg.set(err?.message ?? "Unable to complete stream queue operation.");
    } finally {
      queueBusy.set(false);
      isLoading.set(false);
      isTransitioning.set(false);
    }
  };

  const throwGraphQLErrors = (response: any): void => {
    if (!response.data?.errors?.length) {
      return;
    }

    throw new Error(
      response.data.errors.map((error: any) => error.message).join("; "),
    );
  };

  const startGGRequest = async (
    query: string,
    variables: Record<string, any>,
  ): Promise<any> => {
    const response = await axios.post(
      "https://api.start.gg/gql/alpha",
      {
        query,
        variables,
      },
      {
        headers: header,
        timeout: 15000,
      },
    );

    throwGraphQLErrors(response);

    if (!response.data?.data) {
      throw new Error("Start.gg returned no response data.");
    }

    return response.data.data;
  };

  const generateSlug = (): string => {
    return $tournamentUrl
      .trim()
      .replace(/^https?:\/\/(?:www\.)?start\.gg\//i, "")
      .replace(/\/+$/, "")
      .split("?")[0];
  };

  const normalizeRoundText = (roundText: string | null | undefined): string => {
    return (roundText ?? "").toLowerCase().replace(/[^a-z0-9]/g, "");
  };

  const isGrandFinal = (setData: any): boolean => {
    const roundText = normalizeRoundText(setData?.fullRoundText);

    return roundText === "grandfinal" || roundText === "grandfinals";
  };

  const isGrandFinalReset = (setData: any): boolean => {
    const roundText = normalizeRoundText(setData?.fullRoundText);

    return roundText === "grandfinalreset" || roundText === "grandfinalsreset";
  };

  const getDisplayRound = (setData: any): string => {
    switch (normalizeRoundText(setData?.fullRoundText)) {
      case "winnerssemifinal":
      case "winnerssemifinals":
      case "winnerssemis":
        return "Winners Semis";

      case "winnersfinal":
      case "winnersfinals":
        return "Winners Finals";

      case "losersquarterfinal":
      case "losersquarterfinals":
      case "losersquarters":
      case "losersqtrs":
        return "Losers Qtrs";

      case "loserssemifinal":
      case "loserssemifinals":
      case "loserssemis":
        return "Losers Semis";

      case "losersfinal":
      case "losersfinals":
        return "Losers Finals";

      case "grandfinal":
      case "grandfinals":
      case "grandfinalreset":
      case "grandfinalsreset":
        return "Grand Finals";

      default:
        return "Pools";
    }
  };

  const isCompletedSet = (setData: any): boolean => {
    return (
      Number(setData?.state) === 3 || submittedSetIds.has(getSetId(setData))
    );
  };

  const isSetFullyPopulated = (setData: any): boolean => {
    return Boolean(
      Array.isArray(setData?.slots) &&
        setData.slots.length >= 2 &&
        setData.slots[0]?.entrant?.id != null &&
        setData.slots[1]?.entrant?.id != null,
    );
  };

  const isForcedReset = (setData: any): boolean => {
    return Boolean(
      forcedGrandFinalResetSet &&
        $grandFinalResetContext &&
        getSetId(forcedGrandFinalResetSet) === getSetId(setData),
    );
  };

  const dependsOnSet = (
    candidateSet: any,
    prerequisiteSetId: string,
  ): boolean => {
    if (!Array.isArray(candidateSet?.slots)) {
      return false;
    }

    const unresolvedSlots = candidateSet.slots.filter(
      (slot: any) => !slot?.entrant,
    );

    if (unresolvedSlots.length !== 1) {
      return false;
    }

    const unresolvedSlot = unresolvedSlots[0];

    return (
      unresolvedSlot?.prereqType?.toLowerCase() === "set" &&
      unresolvedSlot?.prereqId?.toString() === prerequisiteSetId
    );
  };

  const restoreQueueOrder = async (): Promise<void> => {
    if (queueOrderInitialized) {
      return;
    }

    const streamName = $streamChannel.trim();

    if (!streamName) {
      throw new Error("No stream channel is configured for this scoreboard.");
    }

    const db = getDatabase(firebase);
    const reference = ref(db, `/streamQueue/${streamName}`);
    const snapshot = await get(reference);
    const value = snapshot.val();

    const storedQueue: QueuedMatch[] = value
      ? Array.isArray(value)
        ? value
        : Object.values(value)
      : [];

    queueOrderOverride = storedQueue
      .filter((match) => Boolean(match?.id))
      .map((match) => match.id.toString());

    queueOrderInitialized = true;
  };

  const applyQueueOrderOverride = (sets: any[]): any[] => {
    const setsById = new Map<string, any>();

    sets.forEach((setData) => {
      const id = getSetId(setData);

      if (id && !isCompletedSet(setData)) {
        setsById.set(id, setData);
      }
    });

    const orderedSets: any[] = [];

    queueOrderOverride.forEach((setId) => {
      if (!setsById.has(setId)) {
        return;
      }

      orderedSets.push(setsById.get(setId));
      setsById.delete(setId);
    });

    const newSets = Array.from(setsById.values());

    const activeGameId =
      getGameId(currentStartGGSet) ||
      lastLoadedGameId ||
      getGameId(orderedSets[0]) ||
      getGameId(newSets[0]);

    newSets.forEach((setData) => {
      const gameId = getGameId(setData);

      if (!activeGameId || gameId !== activeGameId) {
        orderedSets.push(setData);
        return;
      }

      let lastMatchingIndex = -1;

      orderedSets.forEach((queuedSet, index) => {
        if (getGameId(queuedSet) === activeGameId) {
          lastMatchingIndex = index;
        }
      });

      orderedSets.splice(lastMatchingIndex + 1, 0, setData);
    });

    return orderedSets;
  };

  const prioritizeGrandFinalReset = (sets: any[]): any[] => {
    if (!forcedGrandFinalResetSet) {
      return sets;
    }

    const resetId = getSetId(forcedGrandFinalResetSet);

    const refreshedReset = sets.find(
      (setData) => getSetId(setData) === resetId,
    );

    if (refreshedReset) {
      forcedGrandFinalResetSet = refreshedReset;
    }

    return [
      forcedGrandFinalResetSet,
      ...sets.filter((setData) => getSetId(setData) !== resetId),
    ];
  };

  const getQueuedPlayer = (slot: any): QueuedPlayer => {
    const entrant = slot?.entrant;

    if (!entrant) {
      return {
        name: "",
        teamName: "",
        isResolved: false,
      };
    }

    const entrantName = entrant.name ?? "";

    return {
      name: entrantName.replace(/^.*\s\|\s/, ""),
      teamName: entrantName.includes("|")
        ? entrantName
            .replace(/\s*\|\s*[^|]+$/, "")
            .replace(/\s*\|\s*/g, "")
            .trim()
        : "",
      isResolved: true,
    };
  };

  const getQueuedPlayerFromPlayer = (player: Player): QueuedPlayer => {
    return {
      name: player.playerName,
      teamName: player.teamName,
      isResolved: true,
    };
  };

  const makePlayer = (setData: any, i: 0 | 1): Player => {
    const entrant = setData.slots[i].entrant;
    const participant = entrant.participants?.[0];
    const user = participant?.user;
    const entrantName = entrant.name ?? "";

    const twitter =
      user?.authorizations?.find(
        (authorization: any) => authorization.type === "TWITTER",
      )?.externalUsername ?? "";

    return {
      id: i + 1,
      playerName: entrantName.replace(/^.*\s\|\s/, ""),
      teamName: entrantName.includes(" | ")
        ? entrantName.replace(/\|.*/, "").trim()
        : "",
      score: 0,
      isLosersBracket:
        isGrandFinalReset(setData) || (isGrandFinal(setData) && i === 1),
      startId: entrant.id.toString(),
      xHandle: twitter,
      pronouns: user?.genderPronoun ?? "",
      seed: entrant.initialSeedNum,
      teammates: [],
    };
  };

  const clonePlayersForGrandFinalReset = (): [Player, Player] => {
    return [
      {
        ...$players[0],
        id: 1,
        score: 0,
        isLosersBracket: true,
        teammates: ($players[0].teammates ?? []).map((teammate) => ({
          ...teammate,
        })),
      },
      {
        ...$players[1],
        id: 2,
        score: 0,
        isLosersBracket: true,
        teammates: ($players[1].teammates ?? []).map((teammate) => ({
          ...teammate,
        })),
      },
    ];
  };

  const persistGrandFinalResetContext = async (): Promise<void> => {
    const db = getDatabase(firebase);

    const reference = ref(
      db,
      `/scoreboards/${$scoreboardId}/grandFinalResetContext`,
    );

    await set(reference, serializeFirebaseData($grandFinalResetContext));
  };

  const fetchPhaseGroupSets = async (phaseGroupId: string): Promise<any[]> => {
    const data = await startGGRequest(phaseGroupSetsQuery, {
      phaseGroupId,
    });

    const sets = data?.phaseGroup?.sets?.nodes;

    return Array.isArray(sets) ? sets : [];
  };

  const isValidGrandFinalReset = (
    setData: any,
    context: GrandFinalResetContext,
  ): boolean => {
    if (
      !getSetId(setData) ||
      !isGrandFinalReset(setData) ||
      isCompletedSet(setData) ||
      getPhaseGroupId(setData) !== context.phaseGroupId ||
      getSetId(setData) === context.submittedSetId
    ) {
      return false;
    }

    const expectedEntrantIds = new Set(
      context.players.map((player) => player.startId.toString()),
    );

    const knownEntrantIds = (setData?.slots ?? [])
      .map((slot: any) => slot?.entrant?.id?.toString())
      .filter(Boolean);

    return knownEntrantIds.every((entrantId: string) =>
      expectedEntrantIds.has(entrantId),
    );
  };

  const findGrandFinalResetSet = async (
    affectedSets: any[],
  ): Promise<any | null> => {
    const context = $grandFinalResetContext;

    if (!context) {
      return null;
    }

    const affectedReset = affectedSets.find((setData) =>
      isValidGrandFinalReset(setData, context),
    );

    if (affectedReset) {
      return affectedReset;
    }

    const phaseSets = await fetchPhaseGroupSets(context.phaseGroupId);

    return (
      phaseSets.find((setData) => isValidGrandFinalReset(setData, context)) ??
      null
    );
  };

  const updateStreamQueue = async (sets: any[]): Promise<void> => {
    const streamName = $streamChannel.trim();

    if (!streamName) {
      throw new Error("No stream channel is configured for this scoreboard.");
    }

    const streamQueue: QueuedMatch[] = sets.map((setData: any) => {
      const context = $grandFinalResetContext;
      const usePreservedPlayers = isForcedReset(setData) && context !== null;

      const leftPlayer = usePreservedPlayers
        ? getQueuedPlayerFromPlayer(context!.players[0])
        : getQueuedPlayer(setData?.slots?.[0]);

      const rightPlayer = usePreservedPlayers
        ? getQueuedPlayerFromPlayer(context!.players[1])
        : getQueuedPlayer(setData?.slots?.[1]);

      return {
        id: getSetId(setData),
        game: setData?.event?.videogame?.name ?? "Unknown Game",
        players: [leftPlayer, rightPlayer],
      };
    });

    const db = getDatabase(firebase);
    const reference = ref(db, `/streamQueue/${streamName}`);

    await set(reference, streamQueue);
  };

  const publishStreamQueue = async (sets: any[]): Promise<void> => {
    lastVisibleStreamSets = sets;

    queueOrderOverride = sets.map(getSetId).filter(Boolean);

    const nextSet = sets[0];

    nextMatchHasTBD.set(
      Boolean(
        nextSet && !isForcedReset(nextSet) && !isSetFullyPopulated(nextSet),
      ),
    );

    await updateStreamQueue(sets);
  };

  const loadSetOntoScoreboard = async (
    setData: any,
    playerOverride: [Player, Player] | null = null,
  ): Promise<boolean> => {
    const setId = getSetId(setData);

    if (!setId || isCompletedSet(setData)) {
      return false;
    }

    if (!playerOverride && !isSetFullyPopulated(setData)) {
      return false;
    }

    const gameTitle = resolveScoreboardGame(setData);

    if ($currentSetId === setId) {
      currentStartGGSet = setData;
      lastLoadedGameId = getGameId(setData) || lastLoadedGameId;

      if ($gameInfo.title !== gameTitle) {
        const updatedGameInfo: GameInfo = {
          ...$gameInfo,
          title: gameTitle,
        };

        debouncedUpdate.clear();

        const scoreboardUpdated = await writeScoreboard(
          $players,
          updatedGameInfo,
        );

        if (!scoreboardUpdated) {
          return false;
        }

        gameInfo.set(updatedGameInfo);
      }

      return true;
    }

    const previousTransitionState = $isTransitioning;

    isTransitioning.set(true);
    debouncedUpdate.clear();

    try {
      const updatedPlayers: Player[] = playerOverride
        ? playerOverride.map((player, index) => ({
            ...player,
            id: index + 1,
            score: 0,
            isLosersBracket: true,
          }))
        : [makePlayer(setData, 0), makePlayer(setData, 1)];

      const updatedGameInfo: GameInfo = {
        ...$gameInfo,
        title: gameTitle,
        round: getDisplayRound(setData),
      };

      const scoreboardUpdated = await writeScoreboard(
        updatedPlayers,
        updatedGameInfo,
      );

      if (!scoreboardUpdated) {
        return false;
      }

      players.set(updatedPlayers);
      gameInfo.set(updatedGameInfo);
      currentSetId.set(setId);
      currentStartGGSet = setData;
      lastLoadedGameId = getGameId(setData);

      return true;
    } finally {
      isTransitioning.set(previousTransitionState);
    }
  };

  const advanceScoreboard = async (): Promise<void> => {
    if (!$awaitingMatchLoad) {
      return;
    }

    if ($grandFinalResetContext && !forcedGrandFinalResetSet) {
      return;
    }

    const nextSet = lastVisibleStreamSets[0];

    if (!nextSet) {
      nextMatchHasTBD.set(false);
      return;
    }

    const usePreservedPlayers = isForcedReset(nextSet);

    if (!usePreservedPlayers && !isSetFullyPopulated(nextSet)) {
      nextMatchHasTBD.set(true);
      return;
    }

    const scoreboardUpdated = await loadSetOntoScoreboard(
      nextSet,
      usePreservedPlayers ? ($grandFinalResetContext?.players ?? null) : null,
    );

    if (scoreboardUpdated) {
      awaitingMatchLoad.set(false);
      nextMatchHasTBD.set(false);
    }
  };

  const retrieveStreamQueue = async (): Promise<void> => {
    if (!$tournamentId) {
      return;
    }

    if (!$streamChannel.trim()) {
      throw new Error("No stream channel is configured for this scoreboard.");
    }

    await restoreQueueOrder();

    const data = await startGGRequest(streamQueueQuery, {
      tournamentId: $tournamentId,
    });

    if (!Array.isArray(data.streamQueue)) {
      throw new Error("Start.gg returned an invalid stream queue.");
    }

    const targetStreamName = $streamChannel.trim().toLowerCase();

    const stream = data.streamQueue.find(
      (queueEntry: any) =>
        queueEntry?.stream?.streamName?.trim().toLowerCase() ===
        targetStreamName,
    );

    const startGGSetList = Array.isArray(stream?.sets) ? stream.sets : [];

    let visibleSets = applyQueueOrderOverride(startGGSetList);

    if ($grandFinalResetContext && !forcedGrandFinalResetSet) {
      try {
        forcedGrandFinalResetSet = await findGrandFinalResetSet(visibleSets);
      } catch (err: any) {
        errMsg.set(
          err?.message ??
            "Waiting for Start.gg to populate Grand Finals Reset.",
        );
      }
    }

    visibleSets = prioritizeGrandFinalReset(visibleSets);

    await publishStreamQueue(visibleSets);
    await advanceScoreboard();
  };

  const retrieveTournament = async (): Promise<void> => {
    const slug = generateSlug();

    if (!slug) {
      throw new Error("A tournament URL is required.");
    }

    const data = await startGGRequest(tournamentQuery, { slug });

    const id = data?.tournament?.id?.toString();

    if (!id) {
      throw new Error("Unable to retrieve tournament from Start.gg.");
    }

    if ($tournamentId && $tournamentId !== id) {
      submittedSetIds.clear();
      queueOrderOverride = [];
      queueOrderInitialized = false;
      lastVisibleStreamSets = [];
      lastLoadedGameId = "";
      forcedGrandFinalResetSet = null;

      currentSetId.set("");
      currentStartGGSet = null;
      grandFinalResetContext.set(null);

      await persistGrandFinalResetContext();
    }

    if (
      $grandFinalResetContext &&
      $grandFinalResetContext.tournamentId !== id
    ) {
      grandFinalResetContext.set(null);
      forcedGrandFinalResetSet = null;

      await persistGrandFinalResetContext();
    }

    tournamentId.set(id);
    activeTournamentSlug = slug;

    if ($grandFinalResetContext) {
      submittedSetIds.add($grandFinalResetContext.submittedSetId);
    }

    awaitingMatchLoad.set(true);

    await retrieveStreamQueue();
  };

  const requestStreamQueue = async (): Promise<void> => {
    await runQueueOperation(async () => {
      if (!$tournamentId || generateSlug() !== activeTournamentSlug) {
        await retrieveTournament();
        return;
      }

      awaitingMatchLoad.set(true);

      await retrieveStreamQueue();
    }, true);
  };

  const rotateStreamQueue = async (): Promise<void> => {
    await runQueueOperation(async () => {
      if ($grandFinalResetContext) {
        throw new Error(
          "The stream queue cannot be rotated during a Grand Finals reset.",
        );
      }

      if (lastVisibleStreamSets.length < 2) {
        throw new Error("There is no other match available to rotate to.");
      }

      const currentSet = lastVisibleStreamSets[0];
      const followingSet = lastVisibleStreamSets[1];

      const shouldMoveFollowingSet =
        followingSet && dependsOnSet(followingSet, getSetId(currentSet));

      const moveCount = shouldMoveFollowingSet ? 2 : 1;

      if (lastVisibleStreamSets.length <= moveCount) {
        throw new Error(
          "There is no independent match available to rotate to.",
        );
      }

      const movedSets = lastVisibleStreamSets.slice(0, moveCount);

      const remainingSets = lastVisibleStreamSets.slice(moveCount);

      const reorderedSets = [...remainingSets, ...movedSets];

      debouncedUpdate.clear();

      currentSetId.set("");
      currentStartGGSet = null;
      awaitingMatchLoad.set(true);

      await publishStreamQueue(reorderedSets);
      await advanceScoreboard();
    }, true);
  };

  const rotateTeammates = (side: string): void => {
    const playerIndex = side === "left" ? 0 : side === "right" ? 1 : -1;

    if (playerIndex === -1) {
      return;
    }

    players.update((currentPlayers) => {
      const player = currentPlayers[playerIndex];

      if (!player) {
        return currentPlayers;
      }

      const teammates = [...(player.teammates ?? [])];
      const nextPlayer = teammates.shift();

      if (!nextPlayer) {
        return currentPlayers;
      }

      const prevPlayer: Teammate = {
        name: player.playerName,
        isEliminated: false,
      };

      teammates.push(prevPlayer);

      return currentPlayers.map((currentPlayer, index) =>
        index === playerIndex
          ? {
              ...currentPlayer,
              playerName: nextPlayer.name,
              teammates,
            }
          : currentPlayer,
      );
    });

    debouncedUpdate.clear();
    void updateScoreboard();
  };

  const eliminatePlayer = (side: string): void => {
    const playerIndex = side === "left" ? 0 : side === "right" ? 1 : -1;

    if (playerIndex === -1) {
      return;
    }

    players.update((currentPlayers) => {
      const player = currentPlayers[playerIndex];

      if (!player) {
        return currentPlayers;
      }

      const teammates = [...(player.teammates ?? [])];
      const nextPlayer = teammates.shift();

      if (!nextPlayer) {
        return currentPlayers;
      }

      const prevPlayer: Teammate = {
        name: player.playerName,
        isEliminated: true,
      };

      teammates.push(prevPlayer);

      return currentPlayers.map((currentPlayer, index) =>
        index === playerIndex
          ? {
              ...currentPlayer,
              playerName: nextPlayer.name,
              teammates,
            }
          : currentPlayer,
      );
    });

    debouncedUpdate.clear();
    void updateScoreboard();
  };

  const clearScores = (e: Event): void => {
    e.preventDefault();

    players.update((currentPlayers) =>
      currentPlayers.map((player) => ({
        ...player,
        score: 0,
      })),
    );

    debouncedUpdate.clear();
    void updateScoreboard();
  };

  const updateScore = (side: string, operand: "+" | "-"): void => {
    const targetIndex = side === "left" ? 0 : side === "right" ? 1 : -1;

    if (targetIndex === -1) {
      return;
    }

    players.update((currentPlayers) =>
      currentPlayers.map((player, index) => {
        if (index !== targetIndex) {
          return player;
        }

        const currentScore = normalizeScore(player.score);

        return {
          ...player,
          score:
            operand === "+" ? currentScore + 1 : Math.max(0, currentScore - 1),
        };
      }),
    );

    scheduleScoreboardUpdate();
  };

  const submitResults = async (e: Event): Promise<void> => {
    e.preventDefault();

    await runQueueOperation(async () => {
      if ($players.length < 2) {
        throw new Error("No match is currently loaded.");
      }

      if (!$currentSetId || !currentStartGGSet) {
        throw new Error("No Start.gg set is currently loaded.");
      }

      if ($awaitingMatchLoad) {
        throw new Error("The scoreboard is waiting for the next match.");
      }

      const leftScore = normalizeScore($players[0].score);

      const rightScore = normalizeScore($players[1].score);

      if (leftScore === rightScore) {
        throw new Error("Match results cannot be submitted with a tied score.");
      }

      const submittedSetId = $currentSetId;

      if (submittedSetIds.has(submittedSetId)) {
        throw new Error("This match has already been submitted.");
      }

      const winnerIndex = leftScore > rightScore ? 0 : 1;
      const loserIndex = winnerIndex === 0 ? 1 : 0;

      const winnerPlayer = $players[winnerIndex];
      const loserPlayer = $players[loserIndex];

      const winnerId = winnerPlayer.startId;
      const loserId = loserPlayer.startId;

      if (!winnerId || !loserId) {
        throw new Error("The current match is missing Start.gg entrant IDs.");
      }

      const winnerScore = normalizeScore(winnerPlayer.score);

      const loserScore = normalizeScore(loserPlayer.score);

      const needsGrandFinalReset =
        isGrandFinal(currentStartGGSet) && winnerPlayer.isLosersBracket;

      const submittingGrandFinalReset = isGrandFinalReset(currentStartGGSet);

      const phaseGroupId = getPhaseGroupId(currentStartGGSet);

      if (needsGrandFinalReset && !phaseGroupId) {
        throw new Error("Unable to identify the Grand Finals phase group.");
      }

      const resetContext: GrandFinalResetContext | null = needsGrandFinalReset
        ? {
            tournamentId: $tournamentId,
            phaseGroupId,
            submittedSetId,
            players: clonePlayersForGrandFinalReset(),
          }
        : null;

      const gameData: {
        winnerId: string;
        gameNum: number;
      }[] = [];

      let gameNum = 1;

      for (let i = 0; i < loserScore; i++) {
        gameData.push({
          winnerId: loserId,
          gameNum: gameNum++,
        });
      }

      for (let i = 0; i < winnerScore; i++) {
        gameData.push({
          winnerId,
          gameNum: gameNum++,
        });
      }

      const query = `
        mutation ReportSetMutation(
          $setId: ID!,
          $winnerId: ID,
          $gameData: [BracketSetGameDataInput]
        ) {
          reportBracketSet(
            setId: $setId,
            winnerId: $winnerId,
            gameData: $gameData
          ) {
            id
            fullRoundText
            round
            state
            phaseGroup {
              id
            }
            slots {
              id
              slotIndex
              prereqId
              prereqType
              prereqPlacement
              entrant {
                id
                team {
                  id
                  name
                }
                name
                initialSeedNum
                participants {
                  prefix
                  user {
                    authorizations {
                      externalUsername
                      type
                    }
                    genderPronoun
                  }
                }
              }
            }
            event {
              id
              videogame {
                name
                displayName
                id
              }
            }
          }
        }
      `;

      debouncedUpdate.clear();

      await updateScoreboard();

      const data = await startGGRequest(query, {
        setId: submittedSetId,
        winnerId,
        gameData,
      });

      const affectedSets = Array.isArray(data.reportBracketSet)
        ? data.reportBracketSet
        : [];

      const reportedSet = affectedSets.find(
        (setData: any) =>
          getSetId(setData) === submittedSetId && Number(setData?.state) === 3,
      );

      if (!reportedSet) {
        throw new Error(
          "Start.gg did not confirm completion of the submitted set.",
        );
      }

      submittedSetIds.add(submittedSetId);

      affectedSets.forEach((setData: any) => {
        if (Number(setData?.state) === 3) {
          const id = getSetId(setData);

          if (id) {
            submittedSetIds.add(id);
          }
        }
      });

      lastLoadedGameId = getGameId(currentStartGGSet) || lastLoadedGameId;

      currentSetId.set("");
      currentStartGGSet = null;
      awaitingMatchLoad.set(true);
      nextMatchHasTBD.set(false);

      queueOrderOverride = queueOrderOverride.filter(
        (setId) => !submittedSetIds.has(setId),
      );

      let remainingSets = lastVisibleStreamSets.filter(
        (setData) => !isCompletedSet(setData),
      );

      const affectedSetsById = new Map<string, any>(
        affectedSets.map((setData: any) => [getSetId(setData), setData]),
      );

      remainingSets = remainingSets.map(
        (setData) => affectedSetsById.get(getSetId(setData)) ?? setData,
      );

      if (submittingGrandFinalReset) {
        forcedGrandFinalResetSet = null;
        grandFinalResetContext.set(null);

        try {
          await persistGrandFinalResetContext();
        } catch (err: any) {
          errMsg.set(
            err?.message ??
              "Unable to clear persisted Grand Finals reset state.",
          );
        }
      }

      if (resetContext) {
        grandFinalResetContext.set(resetContext);

        try {
          await persistGrandFinalResetContext();
        } catch (err: any) {
          errMsg.set(
            err?.message ?? "Unable to persist Grand Finals reset state.",
          );
        }

        try {
          forcedGrandFinalResetSet = await findGrandFinalResetSet(affectedSets);
        } catch (err: any) {
          forcedGrandFinalResetSet = null;

          errMsg.set(
            err?.message ?? "Waiting for Grand Finals Reset to populate.",
          );
        }

        remainingSets = prioritizeGrandFinalReset(remainingSets);

        await publishStreamQueue(remainingSets);

        if (forcedGrandFinalResetSet) {
          await advanceScoreboard();
          return;
        }

        await retrieveStreamQueue();
        return;
      }

      await publishStreamQueue(remainingSets);
      await retrieveStreamQueue();
    }, true);
  };

  const swapSides = (e: Event): void => {
    e.preventDefault();

    players.update((currentPlayers) => {
      if (currentPlayers.length < 2) {
        return currentPlayers;
      }

      return [
        {
          ...currentPlayers[1],
          id: 1,
        },
        {
          ...currentPlayers[0],
          id: 2,
        },
      ];
    });

    if ($isTeams) {
      const oldLeftTeammates = [...$leftTeammates];
      const oldRightTeammates = [...$rightTeammates];

      leftTeammates.set(oldRightTeammates);
      rightTeammates.set(oldLeftTeammates);
    }

    debouncedUpdate.clear();
    void updateScoreboard();
  };

  const swapCommentatorSides = (e: Event): void => {
    e.preventDefault();

    commentators.update((currentCommentators) => {
      if (currentCommentators.length < 2) {
        return currentCommentators;
      }

      return [
        {
          ...currentCommentators[1],
          id: 1,
        },
        {
          ...currentCommentators[0],
          id: 2,
        },
      ];
    });

    debouncedUpdate.clear();
    void updateScoreboard();
  };

  const getScoreboard = async (e: Event): Promise<void> => {
    const selectedScoreboardId = (e.currentTarget as HTMLSelectElement).value;

    await runQueueOperation(async () => {
      debouncedUpdate.clear();

      if ($scoreboardId && $players.length >= 2) {
        await updateScoreboard();
      }

      const db = getDatabase(firebase);
      const reference = ref(db, `/scoreboards/${selectedScoreboardId}`);

      const snapshot = await get(reference);
      const data = snapshot.val();

      if (!data) {
        throw new Error("Unable to retrieve the selected scoreboard.");
      }

      scoreboardId.set(selectedScoreboardId);
      tournamentId.set("");
      currentSetId.set("");
      nextMatchHasTBD.set(false);
      awaitingMatchLoad.set(false);

      currentStartGGSet = null;
      forcedGrandFinalResetSet = null;
      lastVisibleStreamSets = [];
      queueOrderOverride = [];
      queueOrderInitialized = false;
      activeTournamentSlug = "";
      lastLoadedGameId = "";

      submittedSetIds.clear();

      players.set(data.players ?? []);
      commentators.set(data.commentators ?? []);

      gameInfo.set(
        data.gameInfo ?? {
          title: "sf6",
          round: "",
        },
      );

      tournamentUrl.set(data.startGGUri ?? "");
      streamChannel.set(data.streamUrl ?? "");
      isTeams.set(Boolean(data.isTeams));

      grandFinalResetContext.set(data.grandFinalResetContext ?? null);

      if ($grandFinalResetContext) {
        submittedSetIds.add($grandFinalResetContext.submittedSetId);
      }
    }, true);
  };

  const openStreamQueue = (e: Event): void => {
    e.preventDefault();

    window.open(`${window.location.origin}/queue/${$streamChannel}`);
  };

  onMount(() => {
    const db = getDatabase(firebase);
    const reference = ref(db, "/scoreboards");

    isLoading.set(true);

    get(reference)
      .then((snapshot) => {
        const data = snapshot.val();

        if (!data) {
          scoreboards.set([]);
          return;
        }

        const scoreboardList: ScoreboardsSimple[] = Object.keys(data).map(
          (key) => ({
            id: key,
            scoreboardName: data[key].scoreboardName,
          }),
        );

        scoreboards.set(scoreboardList);
      })
      .catch((err) => {
        errMsg.set(err.message);
      })
      .finally(() => {
        isLoading.set(false);
      });

    const streamQueueInterval = window.setInterval(() => {
      if (!$tournamentId || $queueBusy) {
        return;
      }

      void runQueueOperation(retrieveStreamQueue);
    }, 30000);

    return () => {
      window.clearInterval(streamQueueInterval);
      debouncedUpdate.clear();
    };
  });
</script>

<div class="update">
  <div class="add-button">
    <Link to="/manager">Add/Edit Scoreboards</Link>
  </div>

  {#if $scoreboards.length >= 1}
    <div class="menu-wrapper">
      <div class="menu">
        <p>Select a scoreboard:</p>

        <select
          name="scoreboards"
          value={$scoreboardId}
          on:change={getScoreboard}
          disabled={$queueBusy}
        >
          <option value="" disabled> Select a scoreboard </option>

          {#each $scoreboards as scoreboard}
            <option value={scoreboard.id}>
              {scoreboard.scoreboardName}
            </option>
          {/each}
        </select>

        {#if $scoreboardId}
          <p>Tournament URL:</p>

          <input
            type="text"
            bind:value={$tournamentUrl}
            placeholder="Tournament URL"
            disabled={$queueBusy}
          />

          <p>Game:</p>

          <select
            bind:value={$gameInfo.title}
            on:change={scheduleScoreboardUpdate}
            disabled={$isTransitioning}
          >
            {#each games as game}
              <option value={game.data}>
                {game.name}
              </option>
            {/each}
          </select>

          <p>Round:</p>

          <input
            type="text"
            bind:value={$gameInfo.round}
            on:input={scheduleScoreboardUpdate}
            disabled={$isTransitioning}
            class="round"
          />
        {/if}
      </div>

      {#if $scoreboardId}
        <div class="menu-controls">
          <button
            type="button"
            on:click={() => void requestStreamQueue()}
            disabled={$queueBusy}
          >
            Retrieve Stream Queue
          </button>

          <button
            type="button"
            on:click={submitResults}
            disabled={$queueBusy || !$currentSetId || $awaitingMatchLoad}
          >
            Submit Match Results
          </button>

          <button
            type="button"
            on:click={() => void rotateStreamQueue()}
            disabled={$queueBusy ||
              !$tournamentId ||
              $grandFinalResetContext !== null}
          >
            Rotate Stream Queue
          </button>

          <button type="button" on:click={openStreamQueue}>
            Launch Stream Queue
          </button>
        </div>
      {/if}
    </div>

    {#if $scoreboardId && $grandFinalResetContext && $awaitingMatchLoad}
      <div class="tbd-notice" role="status">
        Grand Finals has been reset. The scoreboard is waiting for Start.gg to
        populate the reset match. The reset will automatically take priority
        over all other queued matches.
      </div>
    {:else if $scoreboardId && $nextMatchHasTBD}
      <div class="tbd-notice" role="status">
        The next match is still waiting on one or more players to be determined.
        The scoreboard is holding the current match and will advance
        automatically once both players are available.
      </div>
    {:else if $scoreboardId && $awaitingMatchLoad}
      <div class="tbd-notice" role="status">
        Waiting for the next stream match. The stream queue will continue
        updating automatically.
      </div>
    {/if}

    {#if $scoreboardId && $grandFinalResetContext && !$awaitingMatchLoad && $currentSetId}
      <div class="reset-notice" role="status">
        Grand Finals Reset is active. Queue rotation is disabled until the reset
        results have been submitted.
      </div>
    {/if}
  {:else if !$isLoading}
    <p class="error">No scoreboards found. Please create a scoreboard first.</p>
  {/if}

  {#if $errMsg}
    <div class="error-notice" role="alert">
      {$errMsg}
    </div>
  {/if}

  {#if $players.length >= 2 && $commentators.length >= 2 && $gameInfo}
    <div class="wrapper">
      <form
        on:submit={(e) => {
          e.preventDefault();
          debouncedUpdate.clear();
          void updateScoreboard();
        }}
      >
        <fieldset disabled={$isTransitioning}>
          <h3>Players:</h3>

          <div class="players-wrapper">
            <div class="player-one">
              <div class="player-one-wrapper">
                <div class="player-info wrapper">
                  <div class="team">
                    <p>Team:</p>

                    <input
                      type="text"
                      bind:value={$players[0].teamName}
                      on:input={scheduleScoreboardUpdate}
                    />
                  </div>

                  <div class="player-name">
                    <p>Player Name:</p>

                    <input
                      type="text"
                      bind:value={$players[0].playerName}
                      on:input={scheduleScoreboardUpdate}
                    />
                  </div>

                  {#if $isTeams && $players[0].teammates?.length}
                    <div class="teammates">
                      <p>Teammates:</p>

                      {#each $players[0].teammates as teammate}
                        <input
                          type="text"
                          bind:value={teammate.name}
                          on:input={scheduleScoreboardUpdate}
                        />
                      {/each}
                    </div>
                  {/if}

                  {#if !$isTeams}
                    <div class="player-seed">
                      <p>Seed:</p>

                      <input
                        type="number"
                        bind:value={$players[0].seed}
                        on:input={scheduleScoreboardUpdate}
                      />
                    </div>

                    <div class="player-pronouns">
                      <p>Pronouns:</p>

                      <input
                        type="text"
                        bind:value={$players[0].pronouns}
                        on:input={scheduleScoreboardUpdate}
                      />
                    </div>

                    <div class="player-x-handle">
                      <p>Twitter/Bsky (Exclude @):</p>

                      <input
                        type="text"
                        bind:value={$players[0].xHandle}
                        on:input={scheduleScoreboardUpdate}
                      />
                    </div>
                  {/if}

                  <div class="losers-bracket">
                    <p>Losers Bracket:</p>

                    <input
                      type="checkbox"
                      bind:checked={$players[0].isLosersBracket}
                      on:change={scheduleScoreboardUpdate}
                    />
                  </div>
                </div>

                <div class="score">
                  <p>Score:</p>

                  <div class="score-wrapper">
                    <div>
                      <input
                        type="number"
                        min="0"
                        bind:value={$players[0].score}
                        on:input={scheduleScoreboardUpdate}
                      />

                      {#if $isTeams}
                        <button
                          type="button"
                          on:click={() => rotateTeammates("left")}
                        >
                          Rotate
                        </button>

                        <button
                          type="button"
                          on:click={() => eliminatePlayer("left")}
                        >
                          Eliminate
                        </button>
                      {/if}
                    </div>

                    <div class="number-buttons">
                      <button
                        type="button"
                        class="plus"
                        on:click={() => updateScore("left", "+")}
                      >
                        +
                      </button>

                      <button
                        type="button"
                        class="minus"
                        on:click={() => updateScore("left", "-")}
                      >
                        -
                      </button>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="control-buttons">
              <button type="button" on:click={clearScores}>
                Clear Scores
              </button>

              <button type="button" on:click={swapSides}> Swap Sides </button>

              <button type="button" on:click={() => copyScene("scoreboard")}>
                Copy Scene
              </button>
            </div>

            <div class="player-two">
              <div class="player-two-wrapper">
                <div class="player-info wrapper">
                  <div class="team">
                    <p>Team:</p>

                    <input
                      type="text"
                      bind:value={$players[1].teamName}
                      on:input={scheduleScoreboardUpdate}
                    />
                  </div>

                  <div class="player-name">
                    <p>Player Name:</p>

                    <input
                      type="text"
                      bind:value={$players[1].playerName}
                      on:input={scheduleScoreboardUpdate}
                    />
                  </div>

                  {#if $isTeams && $players[1].teammates?.length}
                    <div class="teammates">
                      <p>Teammates:</p>

                      {#each $players[1].teammates as teammate}
                        <input
                          type="text"
                          bind:value={teammate.name}
                          on:input={scheduleScoreboardUpdate}
                        />
                      {/each}
                    </div>
                  {/if}

                  {#if !$isTeams}
                    <div class="player-seed">
                      <p>Seed:</p>

                      <input
                        type="number"
                        bind:value={$players[1].seed}
                        on:input={scheduleScoreboardUpdate}
                      />
                    </div>

                    <div class="player-pronouns">
                      <p>Pronouns:</p>

                      <input
                        type="text"
                        bind:value={$players[1].pronouns}
                        on:input={scheduleScoreboardUpdate}
                      />
                    </div>

                    <div class="player-x-handle">
                      <p>Twitter/Bsky (Exclude @):</p>

                      <input
                        type="text"
                        bind:value={$players[1].xHandle}
                        on:input={scheduleScoreboardUpdate}
                      />
                    </div>
                  {/if}

                  <div class="losers-bracket">
                    <p>Losers Bracket:</p>

                    <input
                      type="checkbox"
                      bind:checked={$players[1].isLosersBracket}
                      on:change={scheduleScoreboardUpdate}
                    />
                  </div>
                </div>

                <div class="score">
                  <p>Score:</p>

                  <div class="score-wrapper">
                    <div>
                      <input
                        type="number"
                        min="0"
                        bind:value={$players[1].score}
                        on:input={scheduleScoreboardUpdate}
                      />

                      {#if $isTeams}
                        <button
                          type="button"
                          on:click={() => rotateTeammates("right")}
                        >
                          Rotate
                        </button>

                        <button
                          type="button"
                          on:click={() => eliminatePlayer("right")}
                        >
                          Eliminate
                        </button>
                      {/if}
                    </div>

                    <div class="number-buttons">
                      <button
                        type="button"
                        class="plus"
                        on:click={() => updateScore("right", "+")}
                      >
                        +
                      </button>

                      <button
                        type="button"
                        class="minus"
                        on:click={() => updateScore("right", "-")}
                      >
                        -
                      </button>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <h3>Commentators:</h3>

          <div class="commentator-info">
            <div class="commentator-one">
              <p>Left Commentator:</p>

              <div class="commentator-one-wrapper">
                <div class="team">
                  <p>Team:</p>

                  <input
                    type="text"
                    bind:value={$commentators[0].teamName}
                    on:input={scheduleScoreboardUpdate}
                  />
                </div>

                <div class="commentator-name">
                  <p>Commentator Name:</p>

                  <input
                    type="text"
                    bind:value={$commentators[0].commentatorName}
                    on:input={scheduleScoreboardUpdate}
                  />
                </div>

                <div class="x-handle">
                  <p>Twitter/Bsky (Exclude @):</p>

                  <input
                    type="text"
                    bind:value={$commentators[0].xHandle}
                    on:input={scheduleScoreboardUpdate}
                  />
                </div>
              </div>
            </div>

            <div class="control-buttons">
              <button type="button" on:click={swapCommentatorSides}>
                Swap Sides
              </button>

              <button type="button" on:click={() => copyScene("commentators")}>
                Copy Scene
              </button>
            </div>

            <div class="commentator-two">
              <p>Right Commentator:</p>

              <div class="commentator-two-wrapper">
                <div class="team">
                  <p>Team:</p>

                  <input
                    type="text"
                    bind:value={$commentators[1].teamName}
                    on:input={scheduleScoreboardUpdate}
                  />
                </div>

                <div class="commentator-name">
                  <p>Commentator Name:</p>

                  <input
                    type="text"
                    bind:value={$commentators[1].commentatorName}
                    on:input={scheduleScoreboardUpdate}
                  />
                </div>

                <div class="x-handle">
                  <p>Twitter/Bsky (Exclude @):</p>

                  <input
                    type="text"
                    bind:value={$commentators[1].xHandle}
                    on:input={scheduleScoreboardUpdate}
                  />
                </div>
              </div>
            </div>
          </div>
        </fieldset>
      </form>
    </div>
  {/if}
</div>

<style>
  .round {
    margin-bottom: 0 !important;
  }

  .update {
    text-align: left;
    max-width: 720px;
    margin: 0 auto;
  }

  fieldset {
    border: 0;
    padding: 0;
    margin: 0;
    min-width: 0;
  }

  .tbd-notice,
  .reset-notice,
  .error-notice {
    margin: 15px 0 20px;
    padding: 12px 15px;
    border-radius: 5px;
    font-weight: bold;
  }

  .tbd-notice {
    background: #ffed97;
    color: #280137;
  }

  .reset-notice {
    background: #c065ff;
    color: #280137;
  }

  .error-notice {
    background: #eb0405;
    color: white;
  }

  button:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  .player-one,
  .commentator-one {
    padding: 10px;
    border-radius: 5px;
    border: 2px solid #ffed97;
  }

  .player-two,
  .commentator-two {
    padding: 10px;
    border-radius: 5px;
    border: 2px solid #235ba8;
  }

  .players-wrapper {
    margin-bottom: 20px;
    display: grid;
    grid-gap: 5px;
    grid-template-columns: 1fr 1fr 1fr;
  }

  p {
    margin: 0;
  }

  .commentator-info {
    display: grid;
    grid-gap: 5px;
    grid-template-columns: 1.7fr 1fr 1.7fr;
  }

  .player-one-wrapper,
  .player-two-wrapper {
    display: grid;
    grid-gap: 5px;
    grid-template-columns: 4fr 1fr;
  }

  .player-one-wrapper .player-info,
  .player-two-wrapper .player-info {
    width: 105px;
    margin-right: 15px;
  }

  .player-one-wrapper .player-info input,
  .player-two-wrapper .player-info input {
    width: 100%;
  }

  input[type="number"] {
    margin-right: 5px;
  }

  .losers-bracket {
    text-align: center;
  }

  .score-wrapper {
    display: grid;
    grid-template-columns: 1fr 1fr;
    margin-top: 20px;
  }

  .score-wrapper input {
    font-size: 2.1rem;
    max-width: 2.7rem;
    padding: 20px 15px;
    -webkit-appearance: none;
    -moz-appearance: textfield;
    appearance: none;
    border: 1px solid red;
    text-align: center;
    border-radius: 5px;
  }

  .score-wrapper input::-moz-outer-spin-button,
  .score-wrapper input::-moz-inner-spin-button {
    display: none;
  }

  .score-wrapper input::-webkit-outer-spin-button,
  .score-wrapper input::-webkit-inner-spin-button {
    display: none;
  }

  .score-wrapper .number-buttons button {
    height: 40px;
    width: 40px;
    font-size: 1.3rem;
    font-weight: bold;
    padding: 0;
    text-align: center;
    color: black;
    margin-bottom: 0;
    margin-top: 0;
  }

  .score-wrapper button {
    width: 100%;
    font-size: 0.9rem;
    background: #c065ff;
    color: #280137;
    margin-bottom: 5px;
    margin-top: 5px;
  }

  .score-wrapper button.minus {
    background: yellow;
  }

  .score-wrapper button.plus {
    background: green;
  }

  .control-buttons {
    margin: 20px 10px;
  }

  .control-buttons button {
    margin-top: 15px;
    background: #c065ff;
    color: #280137;
    width: 100%;
  }

  select {
    margin-bottom: 20px;
  }

  .add-button {
    display: inline-block;
    padding: 15px 10px;
    position: fixed;
    top: 10px;
    left: 10px;
    text-decoration: none;
    background-color: red;
    border-radius: 5px;
    font-weight: bold;
  }

  :global(.add-button a) {
    color: white;
  }

  .menu-wrapper {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    grid-gap: 10px;
  }

  .menu-wrapper select {
    margin-bottom: 5px;
  }

  .menu-wrapper button {
    margin-top: 35px;
    background: #c065ff;
    color: #280137;
    width: 100%;
  }
</style>
