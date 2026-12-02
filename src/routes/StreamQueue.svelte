<script lang="ts">
  import { onMount } from "svelte";
  import { getDatabase, onValue, ref } from "firebase/database";
  import type { QueuedMatch, QueuedPlayer } from "../utils/types";
  import { firebase } from "../utils/firebase";

  let queue: QueuedMatch[] = [];

  export let stream: string;

  const isPlayerResolved = (player: QueuedPlayer): boolean => {
    return player.isResolved !== false;
  };

  const getPlayerName = (player: QueuedPlayer): string => {
    return isPlayerResolved(player) ? player.name : "TBD";
  };

  onMount(() => {
    const db = getDatabase(firebase);
    const queueRef = ref(db, `/streamQueue/${stream}`);

    const unsubscribe = onValue(queueRef, (snapshot) => {
      const value = snapshot.val();

      if (!value) {
        queue = [];
        return;
      }

      queue = (
        Array.isArray(value) ? value : Object.values(value)
      ) as QueuedMatch[];
    });

    return unsubscribe;
  });
</script>

<div class="stream-queue">
  <div class="wrapper">
    <h1>Stream Queue:</h1>
    <h3>Twitch Channel: <span>{stream}</span></h3>

    <div class="queue-wrapper">
      <div class="queue-header">
        <div>Position</div>
        <div>Left Player</div>
        <div>Right Player</div>
        <div>Game</div>
      </div>

      {#each queue as match, i}
        <div class="queue-item {i === 0 && 'playing'} {i === 1 && 'on-deck'}">
          <div>
            {#if i === 0}
              Playing
            {:else if i === 1}
              On Deck
            {:else}
              #{i + 1}
            {/if}
          </div>

          <div>
            {#if isPlayerResolved(match.players[0])}
              <span>{match.players[0].teamName}</span>
            {/if}

            {getPlayerName(match.players[0])}
          </div>

          <div>
            {#if isPlayerResolved(match.players[1])}
              <span>{match.players[1].teamName}</span>
            {/if}

            {getPlayerName(match.players[1])}
          </div>

          <div>{match.game}</div>
        </div>
      {/each}
    </div>
  </div>
</div>

<style>
  @import url("https://fonts.googleapis.com/css2?family=Oxanium:wght@200..800&display=swap");
  .stream-queue {
    text-align: left;
    font-family: "Oxanium", sans-serif;
    font-weight: 900;
    background:
      linear-gradient(
        180deg,
        rgba(48, 45, 89, 0.65) 0%,
        rgba(48, 45, 89, 0.25) 40%,
        rgba(48, 45, 89, 0.05) 100%
      ),
      url("../assets/queue-wallpaper.gif") no-repeat;
    background-size: cover;
    background-size: cover;
    height: 1097px;
  }

  .wrapper {
    max-width: 1800px;
    margin: 0 auto;
  }

  .wrapper .queue-wrapper {
    display: grid;
    grid-auto-rows: 1fr;
    grid-gap: 10px;
  }

  .queue-wrapper .queue-header,
  .queue-wrapper .queue-item {
    display: grid;
    grid-template-columns: 1fr 3fr 3fr 3fr;
    padding: 5px 25px;
    border: 2px solid rgba(189, 197, 241, 0.4);
    box-sizing: border-box;
  }

  .queue-wrapper .queue-item div {
    transform: skewX(-30deg);
  }

  .queue-wrapper .queue-header div {
    transform: skewX(30deg);
  }

  .queue-wrapper .queue-header {
    background: #522aff;
    color: #fff;
    transform: skewX(-30deg);
  }

  h1 {
    color: white;
    font-size: 6rem;
    margin: 0;
    padding-top: 20px;
  }

  h3 {
    color: white;
    font-size: 2.5rem;
    margin-top: 0;
  }

  h3 span {
    color: #ffe500;
  }

  .queue-wrapper .queue-item.playing {
    background: #0b6648;
    color: #fff;
  }

  .queue-wrapper .queue-item.playing span {
    color: #ffed97;
  }

  .queue-wrapper .queue-item.on-deck {
    background: #ffe500;
  }

  .queue-wrapper .queue-item.on-deck span {
    color: #302d59;
  }

  .queue-wrapper {
    font-size: 1.6rem;
  }

  .queue-wrapper .queue-item {
    background: #302d59;
    color: #fff;
    transform: skewX(30deg);
  }

  .queue-wrapper .queue-item span {
    color: #fff;
  }
</style>

