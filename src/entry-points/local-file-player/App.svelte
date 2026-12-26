<!--
Copyright (C) 2020, 2021, 2022, 2023  WofWca <wofwca@protonmail.com>
Copyright (C) 2023  hychanbn1009

This file is part of Jump Cutter Browser Extension.

Jump Cutter Browser Extension is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

Jump Cutter Browser Extension is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with Jump Cutter Browser Extension.  If not, see <https://www.gnu.org/licenses/>.
-->

<script lang="ts">
  import { tick, onMount } from "svelte";
  // TODO get rid of svelte?
  import { getMessage } from "@/helpers";

  const defaultDocumentTitle = "Jump Cutter: local video player"; // TODO translate?
  document.title = defaultDocumentTitle;

  type HTMLInputElementTypeFile = HTMLInputElement & {
    files: NonNullable<HTMLInputElement["files"]>;
  };
  let inputEl: HTMLInputElementTypeFile;
  let videoEl: HTMLVideoElement;
  let objectURL: ReturnType<typeof URL.createObjectURL> | undefined;

  let playerWidth = 0;
  let videoWidth = 0;
  let customWidth: number | undefined;
  let x = 0;
  let y = 0;
  $: maxX = Math.max(0, playerWidth - videoWidth);
  $: offsetX = Math.min(x, maxX);

  onMount(() => {
    const observer = new ResizeObserver(() => {
      videoWidth = videoEl.clientWidth;
    });
    observer.observe(videoEl);
    return () => observer.disconnect();
  });

  function resetLayout() {
    customWidth = undefined;
    x = y = 0;
  }

  let currFileInd: number;
  // Need this because Svelte's reactivity doesn't appear to work properly with `FileList`.
  let files: File[] = [];
  async function onInputChange() {
    const numFiles = inputEl.files.length;
    if (numFiles <= 0) {
      // In case it was un-selected (I think that's the only case when it can happen).
      document.title = defaultDocumentTitle;
      return;
    }

    files = [...files, ...inputEl.files];

    const oldFilesLength = files.length - inputEl.files.length;
    const firstAddedElementInd = oldFilesLength - 1 + 1;

    playFile(firstAddedElementInd);
  }
  async function playFile(ind: number) {
    currFileInd = ind;
    const file = files[ind];
    // TODO handle `!video.canPlayType(file.type)`?
    document.title = file.name + " – Jump Cutter";
    // For better performance. https://developer.mozilla.org/en-US/docs/Web/API/URL/createObjectURL#Memory_management
    // In the future it should be possible to `v.srcObject = file`:
    // https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/srcObject
    objectURL && URL.revokeObjectURL(objectURL);
    objectURL = URL.createObjectURL(file);
    // TODO make the dimensions of the video element not jump when switching between videos.
    videoEl.src = objectURL;
    videoEl.play();
    await tick(); // Because initially it's `display: none;`.
    videoEl.focus();
  }

  async function onDeleteFile(ind: number) {
    const oldLength = files.length;
    files = files.filter((file, fileIndex) => fileIndex !== ind);
    if (currFileInd === ind) {
      if (ind === oldLength - 1) {
        // Removed the last file, play the new last file
        currFileInd = files.length - 1;
      }
      playFile(currFileInd);
    } else {
      // Just update `currFileInd` to match the file that is currently being played.
      if (ind < currFileInd) {
        // Removed the file comes before current file, move forward the index
        currFileInd -= 1;
      } // Otherwise, the removed the file comes after current file, the index remain unchange
    }
  }

  onMount(() => {
    videoEl.addEventListener(
      "ended",
      async () => {
        // TODO `if (loop)` `const nextFileInd = (currFileInd + 1) % inputEl.files.length;`
        const nextFileInd = currFileInd + 1;
        if (nextFileInd < files.length) {
          // TODO `if (autoplay)`
          playFile(nextFileInd);
        }
      },
      { passive: true },
    );
  });
</script>

<!-- TODO but can we add a way to add captions? -->
<!-- svelte-ignore a11y-media-has-caption -->
<div class="video-and-file-input">
  {#if objectURL}
    <details>
      <summary>{getMessage("video")} ↔ ↕</summary>
      <div class="layout-controls">
        <label>
          {getMessage("chartWidthPx")}
          <input
            type="range"
            min={Math.min(160, playerWidth)}
            max={playerWidth}
            value={Math.min(playerWidth, customWidth ?? videoWidth)}
            on:input={(event) =>
              (customWidth = event.currentTarget.valueAsNumber)}
          />
        </label>
        <label>
          X ↔
          <input
            type="range"
            min="0"
            max={maxX}
            value={offsetX}
            on:input={(event) => (x = event.currentTarget.valueAsNumber)}
          />
        </label>
        <label>
          Y ↕
          <input type="range" min="0" max="50" bind:value={y} />
        </label>
        <button on:click={resetLayout}>{getMessage("resetToDefaults")}</button>
      </div>
    </details>
  {/if}
  <div style="display: flex; flex-wrap: wrap;" bind:clientWidth={playerWidth}>
    <video
      bind:this={videoEl}
      style:width={customWidth ? `${customWidth}px` : null}
      style:margin-left={`${offsetX}px`}
      style:margin-top={`${y}vh`}
      controls
      style={objectURL ? "" : "display: none; "}
    />
    <!-- <label>
      <input
        type="checkbox"
      />
      Autoplay
    </label> -->

    {#if files.length > 1}
      <ol class="playlist">
        <!-- {#each inputEl?.files ?? [] as file, ind} -->
        {#each files as file, ind}
          <li>
            <div class="file-wrapper">
              <button
                on:click={() => playFile(ind)}
                disabled={ind === currFileInd}
              >
                {file.name}
              </button>
              <!-- TODO `aria-label` with actual text? -->
              <button on:click={() => onDeleteFile(ind)}> ❌ </button>
            </div>
          </li>
        {/each}
      </ol>
    {/if}
  </div>
  <div class="video-input-wrapper">
    <input
      bind:this={inputEl}
      on:change={onInputChange}
      id="video-input"
      type="file"
      accept="video/*,audio/*"
      multiple
    />
    <div class="input-box-content">
      <p style="text-align: center; margin: 1rem; white-space: pre-line;">
        {getMessage("fileInputLabel")}
      </p>
    </div>
  </div>
</div>

<style>
  @media (prefers-color-scheme: dark) {
    :global(body) {
      background: #222;
      color: #ddd;
    }
  }

  .video-and-file-input {
    --common-margin: 0.5rem;
    margin: var(--common-margin);
    min-height: calc(100vh - 2 * var(--common-margin));
    display: flex;
    flex-direction: column;
  }

  .layout-controls {
    display: flex;
    flex-wrap: wrap;
    gap: var(--common-margin);
    margin-block: var(--common-margin);
  }

  .layout-controls label {
    display: flex;
    align-items: center;
    gap: var(--common-margin);
  }

  video {
    align-self: flex-start;
    max-height: calc(100vh - 2 * var(--common-margin));
    margin-bottom: var(--common-margin);
    max-width: 100%;
  }

  .playlist {
    padding-left: 1rem;
    margin: var(--common-margin);
    margin-top: 0;
  }
  .playlist > li {
    margin: 0.25rem;
  }

  .video-input-wrapper {
    position: relative;
    flex-grow: 1;
    display: flex;
    flex-direction: column;
  }

  /* The input has `opacity: 0`, so this is to replicate its behavior. */
  .video-input-wrapper:focus-within {
    outline: auto;
  }

  #video-input {
    /* height: 64rem; */
    position: absolute;
    width: 100%;
    height: 100%;
    opacity: 0;
  }

  .input-box-content {
    flex-grow: 1;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 3rem;
    color: #555;
    background: rgba(0, 255, 0, 0.3);
    border: 0.25rem dashed gray;
  }

  .file-wrapper {
    display: flex;
    flex-direction: row;
  }

  @media (prefers-color-scheme: dark) {
    .input-box-content {
      color: #aaa;
      background: rgba(0, 255, 0, 0.2);
      border-color: #111;
    }
  }
</style>
