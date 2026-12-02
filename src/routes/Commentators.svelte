<script lang="ts">
  import { onMount } from "svelte";
  import { getDatabase, ref, onValue } from "firebase/database";
  import { firebase } from "../utils/firebase";
  import type { Commentator } from "../utils/types";

  export let id: string;
  let commentators: Commentator[];

  onMount(async () => {
    const database = getDatabase(firebase);
    const reference = ref(database, `/scoreboards/${id}`);
    onValue(reference, (res) => {
      const data = res.val();
      commentators = data.commentators;
    });
  });
</script>

<div class="commentators">
  {#if commentators?.length}
    <div class="wrapper">
      <div class="left-commentator">
        <div class="commentator-name">
          <span class="commentator-info"
            ><span class="team-name">{commentators[0].teamName}</span>
            {commentators[0].commentatorName}</span
          >
        </div>
        <div class="commentator-socials">
          <span class="commentator-info">@{commentators[0].xHandle}</span>
        </div>
      </div>
      <div class="right-commentator">
        <div class="commentator-name">
          <span class="commentator-info"
            ><span class="team-name">{commentators[1].teamName}</span>
            {commentators[1].commentatorName}</span
          >
        </div>
        <div class="commentator-socials">
          <span class="commentator-info">@{commentators[1].xHandle}</span>
        </div>
      </div>
    </div>
  {/if}
</div>

<style>
  @import url("https://fonts.googleapis.com/css2?family=Oxanium:wght@200..800&display=swap");
  .commentators {
    width: 100%;
  }
  .wrapper {
    font-family: "Oxanium", sans-serif;
    font-weight: 700;
    font-style: normal;
    display: grid;
    grid-template-columns: 1fr 1fr;
  }

  .wrapper .left-commentator .commentator-name {
    background: #ffe500;
    transform: skewX(30deg);
    color: #302d59;
    font-size: 30px;
    border-width: 2px 2px 0 2px;
    border-style: solid solid none solid;
    border-color: rgba(189, 197, 241, 0.4) rgba(189, 197, 241, 0.4) transparent
      rgba(189, 197, 241, 0.4);
    box-sizing: border-box;
  }
  .wrapper .left-commentator .commentator-socials {
    background: #302d59;
    transform: skewX(30deg);
    color: white;
    font-size: 25px;
    font-weight: 600;
    margin-left: 25px;
    margin-right: -25px;
    border-width: 0 2px 2px 2px;
    border-style: none solid solid solid;
    border-color: transparent rgba(189, 197, 241, 0.4) rgba(189, 197, 241, 0.4)
      rgba(189, 197, 241, 0.4);
    box-sizing: border-box;
  }
  .wrapper .left-commentator .commentator-info {
    display: block;
    transform: skewX(-30deg);
  }
  .wrapper .left-commentator .commentator-info .team-name {
    color: #522aff;
  }
  .wrapper .left-commentator .commentator-socials .commentator-info {
    transform: skewX(-30deg) translateX(-25px);
  }
  .wrapper .right-commentator .commentator-name {
    background: #522aff;
    transform: skewX(-30deg);
    color: white;
    font-size: 30px;
    border-width: 2px 2px 0 2px;
    border-style: solid solid none solid;
    border-color: rgba(189, 197, 241, 0.4) rgba(189, 197, 241, 0.4) transparent
      rgba(189, 197, 241, 0.4);
    box-sizing: border-box;
  }
  .wrapper .right-commentator .commentator-name .team-name {
    color: #ffe500;
  }
  .wrapper .right-commentator .commentator-info {
    display: block;
    transform: skewX(30deg);
  }
  .wrapper .right-commentator .commentator-socials {
    background: #302d59;
    transform: skewX(-30deg);
    color: white;
    font-weight: 600;
    font-size: 25px;
    margin-left: -25px;
    margin-right: 25px;
    border-width: 0 2px 2px 2px;
    border-style: none solid solid solid;
    border-color: transparent rgba(189, 197, 241, 0.4) rgba(189, 197, 241, 0.4)
      rgba(189, 197, 241, 0.4);
    box-sizing: border-box;
  }
  .wrapper .left-commentator {
    margin-right: 72px;
  }
  .wrapper .right-commentator .commentator-socials .commentator-info {
    transform: skewX(30deg) translateX(25px);
  }
</style>
