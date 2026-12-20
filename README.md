# PIXELREPLAY

A Pixel Art Studio with Time-Lapse Reconstruction

**SCRIPT WARS.OS 2026 / Challenge 02 / Version 2026.1**

PixelReplay is a local-first 16 x 16 pixel editor. Its main drawing surface contains 256 real DOM cells, not a canvas. Continuous strokes are transactions, Undo and Redo operate on complete transactions, and time-lapse playback reconstructs the board from a separate chronological mutation log.

## Run It

Open `index.html` in a current browser. For consistent localStorage behavior, serve the folder on a stable HTTP origin:

```sh
python3 -m http.server 8080
```

Visit `http://localhost:8080`. No installation, compilation, API keys, accounts, application server, or build step is required. Browser restrictions on `file://` storage vary, so HTTP is recommended.

The first workspace is deliberately blank. Draw with the brush, choose a starter template, or use the fill bucket. Open the color inspector using the palette icon on narrow screens. Artwork naming is available in Settings on every screen size.

## Features

- Pointer-based brush and eraser with capture, movement interpolation, and transaction deduplication.
- Iterative, four-connected flood fill and an eyedropper tool.
- A 24-color palette, native color picker, editable hex input, and up to 12 custom swatches.
- Complete-stroke Undo and Redo, proper history branching, and undoable Clear Board.
- Independent chronological events for paint, erase, fill, template, undo, redo, and clear.
- Real reconstruction from a blank board, with Play, Pause, Resume, Restart, Stop, and live 1x / 2x / 4x speed selection.
- Current event, event total, elapsed active playback time, progress, and playback status.
- Validated localStorage restoration, debounced saves, explicit failure states, and non-destructive corrupt-save recovery.
- Six editable starter artworks: heart, smiley, space invader, cherry, mushroom, and landscape.
- PNG downloads at 16, 256, 512, or 1024 pixels square, with transparent or solid backgrounds.
- Fit-relative zoom from 50% to 300%, grid-line visibility, and three canvas backgrounds.
- Painted-pixel, unique-color, most-used-color, stroke, event, undo, and redo statistics.
- Responsive inspector, touch drawing, canvas keyboard editing, visible focus states, native dialogs, and reduced-motion support.
- 29 native JavaScript diagnostics using the actual application engine.

## Files And Technology

```text
pixelreplay/
  index.html    Complete application, styles, icons, engine, and native tests
  README.md     Architecture, usage, test coverage, and submission notes
```

The application uses HTML5, hand-authored CSS, Vanilla JavaScript, CSS Grid, DOM APIs, Pointer Events, localStorage, controlled timeouts, requestAnimationFrame, ResizeObserver, and native dialog elements. Canvas is created only by the PNG export pipeline and its export test. There is no canvas-based editor, external drawing library, state-management library, or animation library.

**Hosting constraint:** this environment requires the Tailwind browser CDN script in `index.html`. It is included, but the editor does not use Tailwind utilities or APIs; its styling is ordinary CSS. Consequently, this hosted version does not satisfy a literal requirement that no Tailwind script be present. Google Fonts supplies Inter and IBM Plex Mono; local system-font fallbacks are defined. Remote fonts and the hosting-mandated CSS runtime are not needed by the drawing/state logic.

## Architecture

All application code lives in a strict-mode closure inside `index.html`. Logical modules remain separated by responsibility rather than separate network-loaded files.

| Responsibility | Actual implementation |
| --- | --- |
| Board and transactions | `StudioEngine`, `updateCell()`, `applyTransaction()`, `recordTransaction()` |
| Stroke lifecycle | `startStroke()`, `applyPaint()`, `finalizeStroke()`, `cancelStroke()` |
| History | `undoStack`, `redoStack`, `undo()`, `redo()`, `reverseTransaction()` |
| Chronological mutations | `eventLog`, `appendEvent()` |
| Pointer input | `PointerController`, `getCellFromPointer()`, `lineCells()` |
| DOM rendering | `createGrid()`, `renderBoard()`, `renderCell()`, `renderControls()` |
| Playback | `replayFromStart()`, `scheduleNextEvent()`, `playNextEvent()`, pause/resume/stop/restart methods |
| Persistence | `snapshot()`, `committedBoard()`, `saveState()`, `loadState()`, `validateState()` |
| Colors and controls | `renderPalette()`, `createSwatch()`, `setColor()`, `selectTool()` |
| Templates | `buildTemplates()`, `loadTemplate()`, `applyBoard()` |
| PNG export | `createExportCanvas()`, `exportPNG()`, `downloadBlob()` |
| Diagnostics | `TestClock`, `runTests()`, `window.PixelReplay.testReport` |

`studio.boardState` is the source of truth for the currently displayed board. It is an array of exactly 256 `null` or six-digit hex-color values. `null` means unpainted and exports as transparent unless a solid background is requested. The warm-white, graphite, and checkerboard settings change presentation, not pixel data.

During playback only, `replay.originalBoard` is a temporary recovery copy of the committed artwork. It exists specifically so Stop, Clear, a playback error, or a page lifecycle interruption cannot leave the editor on an incomplete reconstruction. There is no second permanent editable board.

## Grid Generation And Rendering

`createGrid()` generates all 256 cells in JavaScript. Each has `data-cell-index="0"` through `data-cell-index="255"`, a stable ID, and accessible row/column information. Sixteen `role="row"` wrappers use `display: contents` for an accessible structure without changing the CSS Grid layout:

```css
.pixel-grid {
  display: grid;
  grid-template-columns: repeat(16, 1fr);
  grid-template-rows: repeat(16, 1fr);
}
.grid-row { display: contents; }
```

`createGrid()` runs once at initialization. `StudioEngine.updateCell()` changes data and calls the renderer only when a value actually differs. `renderCell()` updates that existing element's color, empty-state class, and accessible label. Ordinary painting, Undo, Redo, and replay never rebuild the main grid. `renderBoard()` is used for initialization and page-cache restoration.

## Event Delegation And Pointer Interaction

`PointerController.bind()` attaches delegated `pointerdown` and `pointermove` handlers to the grid, plus `lostpointercapture` cleanup. Window-level `pointerup`, `pointercancel`, and `blur` handlers finish the active stroke. No listener is attached to any individual pixel.

The controller captures the active pointer. It does not trust `event.target` after capture. `getCellFromPointer()` maps `clientX` and `clientY` against the actual grid bounds, so it remains correct at any zoom level. A captured event targeting the container still resolves to the correct cell.

`lineCells()` uses integer line interpolation between movement samples to avoid holes during fast drags. Coalesced pointer samples are used when available. Moving outside the board clears the last interpolation point, so re-entering does not draw an unintended bridge across the canvas.

Only the first active drawing pointer controls a stroke. Unrelated pointer releases cannot end it. The grid has `touch-action: none` and disables text selection. Release outside the grid, pointer cancellation, lost capture, focus loss, and document hiding all finalize the marks already made. The explicit engine-level `cancelStroke()` instead rolls back an uncommitted stroke and records nothing.

## Painting And Transaction History

The brush captures its tool and color at stroke start. `activeStroke.changes` is a `Map` keyed by pixel index; `activeStroke.visited` is a `Set`. Each original value is recorded once. Repeated visits do not replace it, and cells already holding the requested value are omitted.

`finalizeStroke()` converts the map into a normal changes array, filters no-ops, and calls `recordTransaction()` only when something changed. That method pushes one transaction to `undoStack`, clears `redoStack`, appends one chronological event, updates the interface, and schedules one debounced save.

`undo()` pops a complete original transaction, uses `reverseTransaction()` to generate the actual inverse mutations, applies them, pushes the original transaction to `redoStack`, and appends an `undo` event. `redo()` applies the forward values, pushes that original transaction back to `undoStack`, and appends a `redo` event. The recorded original transactions are not rewritten during reversal.

Every new non-empty edit clears `redoStack`. A no-op does not erase a valid redo branch. Clear Board and template loading both use `applyBoard()` and are one transaction each. Flood fill uses an explicit work stack, a `Uint8Array` for visited cells, and boundary-checked neighbors. It is not recursive.

## Challenge Question 01

**When I drag across five cells in one go, what exact data are pushed to `undoStack`? What prevents a repeated cell visit from overwriting its original color?**

For a brush drag across previously blank indexes 0 through 4 using `#de6779`, `finalizeStroke()` pushes one object with this payload shape. Its actual ID comes from `uid('stroke')` and its timestamp from the stroke's `Date.now()` value:

```js
{
  id: 'stroke-<session-id>-<counter>',
  type: 'paint',
  changes: [
    { index: 0, before: null, after: '#de6779' },
    { index: 1, before: null, after: '#de6779' },
    { index: 2, before: null, after: '#de6779' },
    { index: 3, before: null, after: '#de6779' },
    { index: 4, before: null, after: '#de6779' }
  ],
  timestamp: /* the stroke creation timestamp */ 0
}
```

This is one stack entry, not five board snapshots or five undo operations. The illustrative `0` above is replaced by the real recording timestamp at runtime. IDs contain a session identifier and a monotonic counter.

The relevant implementation in `StudioEngine.applyPaint()` is:

```js
const stroke = this.activeStroke;
if (!stroke || !validIndex(index) || stroke.visited.has(index)) return false;
stroke.visited.add(index);
const before = this.boardState[index];
const after = stroke.color;
if (before === after) return false;
stroke.changes.set(index, { index, before, after });
return this.updateCell(index, after);
```

If pixel 12 starts blue, the first red visit stores `{ index: 12, before: '#0000ff', after: '#ff0000' }`. The next visit exits at `stroke.visited.has(index)` before reading the now-red board value. The Map can therefore never replace the original blue with red. The native suite checks that exact case in test 04.

## Chronological Log And Replay

`eventLog` is independent of both history stacks. Every event contains a unique ID, a type, exact `{ index, before, after }` mutations, a timestamp, and a `transactionId` identifying its source transaction. An Undo event's `after` values are the transaction's original `before` values. A Redo event contains the actual forward mutations. An abandoned redo branch remains correctly represented in the chronological events that already occurred.

`replayFromStart()` finalizes an active stroke, cancels a previous session, snapshots the committed artwork, snapshots the event sequence, clears `boardState` through normal cell rendering, and starts a sequential scheduler. Each event is applied as one atomic recorded operation. There is no random animation and no replay from `undoStack`.

The normal delay is 260 milliseconds per event at 1x, 130 at 2x, and 65 at 4x. Original idle time between drawing actions is intentionally compressed. Playback is transaction-based, not a recording of pointer timing within a stroke.

`replay.index` always points to the next unprocessed event. After applying an event, `playNextEvent()` increments it once. Completion compares the reconstructed board with `replay.originalBoard`. A mismatch cancels playback, restores the committed artwork, unlocks editing, and surfaces an error.

Pause cancels the pending timer and invalidates its callback without changing the current index or board. Resume schedules exactly the next event. Elapsed time uses the injected monotonic clock and excludes paused time. The display clock uses one controlled requestAnimationFrame loop; board mutations use one sequential timeout.

## Challenge Question 02

**Does replay read `undoStack` or a separate log? What happens when I change speed or press Clear Board during playback?**

Replay uses `this.eventLog.slice()` in `replayFromStart()`, never `undoStack`. Its temporary sequence is stored in `replay.events`.

The actual scheduling and cancellation check are:

```js
// scheduleNextEvent()
if (replay.status !== 'playing' || replay.timer !== null) return;
const generation = replay.generation;
replay.timer = this.schedule(
  () => this.playNextEvent(generation),
  this.eventDelay / replay.speed
);

// First check in playNextEvent()
if (generation !== replay.generation || replay.status !== 'playing') return;
```

`changePlaybackSpeed(speed)` accepts only 1, 2, or 4, assigns `this.replay.speed`, and emits a preference change. It does not change `replay.index`, restart playback, or schedule an additional loop. A currently scheduled event keeps its original delay; the following event uses the new speed. Test 12 checks the exact order and subsequent 25 ms delay using a 100 ms test base delay at 4x.

Clear Board calls this actual method:

```js
clearBoard() {
  this.finalizeStroke();
  // Restore the committed artwork before recording a clear, never the partial replay frame.
  if (this.isReplaying()) this.cancelPlayback({ restore: true, notify: false });
  const transaction = this.applyBoard(blankBoard(), 'clear');
  if (!transaction) this.onChange('replay');
  return transaction;
}
```

`cancelPlayback()` increments `replay.generation`, clears `replay.timer`, restores every differing pixel from `replay.originalBoard`, releases temporary playback data, and returns the status to idle. `clearBoard()` then computes one real clear transaction against that restored artwork and records it normally. Undo Clear consequently restores the full artwork, not the frame that happened to be visible halfway through replay.

Even if an old callback has already been queued and cannot be removed by `clearTimeout`, its captured generation no longer matches. It returns without touching any pixel or starting another timer. Test 14 deliberately retains an old callback, clears during replay, invokes that stale callback directly, advances the clock, and checks that the board stays blank.

Stop uses the same cancellation mechanism and restores the committed artwork without creating a user event. Restart cancels the old generation and begins from blank again. Neither playback nor cancellation changes `undoStack`, `redoStack`, or `eventLog`.

## Persistence And Recovery

The storage key is `pixelreplay.workspace.v1`. `snapshot()` supplies this schema:

```js
{
  version: 1,
  board: [/* exactly 256 null or #rrggbb values */],
  undoStack: [/* original transactions */],
  redoStack: [/* original transactions */],
  eventLog: [/* chronological mutations */],
  selectedColor: '#b9ef82',
  selectedTool: 'brush',
  customColors: [],
  gridVisible: true,
  zoom: 1,
  artworkName: 'Untitled artwork',
  canvasBackground: 'paper',
  exportTransparent: true,
  playbackSpeed: 1,
  updatedAt: '2026-01-01T00:00:00.000Z'
}
```

The timestamp shown is illustrative. Real saves use a new ISO timestamp.

Completed edits and preference changes trigger `scheduleSave()`. It owns one 240 ms debounce timer, displays Saving, then delegates to `saveState()` through `flushSave()`. Pointer movement is not independently persisted. An in-progress stroke is excluded from `committedBoard()` until it commits. During replay, `committedBoard()` returns the recovery copy, so changing speed or another preference cannot save an incomplete playback frame.

`validateState()` checks the version, board dimensions and colors, transaction and event fields, unique IDs and indexes, non-empty mutations, tool and display preferences, and save timestamp. It then reconstructs the entire event log from blank, checks every event's `before` values, compares the result with the saved board, reverses the undo stack back to blank, and validates the available redo path. Incomplete or inconsistent data is rejected rather than partially loaded.

Malformed JSON, unsupported versions, and corrupt state leave the original storage value untouched. Editing can continue in memory, but automatic overwriting is blocked until the user explicitly chooses **Reset local save**. The recovery banner can download the untouched raw stored value first. Reset keeps the open canvas and its history, replacing only the local storage entry after confirmation.

Unavailable storage and quota errors display a failure, never Saved. The artwork remains usable in the current tab and can be exported. Genuine history is not silently pruned to fit storage; a sufficiently long session can exceed the browser's quota. There is no cloud synchronization or cross-tab conflict resolution.

Visibility loss finalizes a stroke, pauses playback, and flushes pending saves. `pagehide` invalidates playback, restores the artwork, flushes storage, and cancels display timers. A back-forward-cache return re-renders and restores normal editing controls.

## PNG Export

`createExportCanvas()` first builds the correct 16 x 16 source on an off-screen canvas. It paints only non-null pixels unless a solid background was selected. A second export-only canvas scales it to the requested integer multiple with `imageSmoothingEnabled = false`.

`exportPNG()` encodes the output with `toBlob('image/png')`, downloads it using an object URL and a sanitized artwork filename, and releases the URL. The DOM grid remains the editor throughout. Neither the drawn grid lines nor the workspace background appear in a transparent export.

## Accessibility And Shortcuts

Tool controls are buttons with names, native tooltips, disabled states, and `aria-pressed` selection. The palette has roving tab stops and Arrow, Home, and End navigation. Selecting a color also returns to the brush. The main canvas is one keyboard focus stop with an active descendant; Arrow keys move through pixels and Enter or Space applies the current tool.

The responsive inspector is made inert while hidden so keyboard focus cannot disappear into an off-screen panel. Native dialogs provide modal focus management and Escape dismissal. Save and replay status are announced, and the timeline exposes progress values. Motion is disabled by `prefers-reduced-motion`.

| Shortcut | Action |
| --- | --- |
| B / E / G / I | Brush / Eraser / Fill / Eyedropper |
| Ctrl+Z or Cmd+Z | Undo when available |
| Ctrl+Y or Ctrl/Cmd+Shift+Z | Redo when available |
| - / + | Zoom out / in |
| 0 | Fit-relative 100% |
| Space outside canvas and buttons | Play / Pause / Resume |
| Arrows on canvas | Navigate pixels |
| Enter or Space on canvas | Apply active tool |
| ? | Open shortcut reference |

Global shortcuts ignore input, textarea, select, and editable text targets, and do not run through modal dialogs. Browser defaults are prevented only for an action the application actually handles.

## Native Test Suite

Tests run automatically after the first layout, without modifying the open artwork. View or rerun them through **Settings > Run tests**, open `index.html?tests=1`, or use:

```js
const report = window.PixelReplay.runTests({ show: true });
console.table(report.results);
console.log(report.passed, report.total, report.duration);
```

`window.PixelReplay.engine` exposes the live engine for independent inspection. `validateState()` and `createExportCanvas()` are also exposed. This is a testing/debugging interface, not a protected security boundary.

Tests instantiate the same `StudioEngine` and `PointerController` classes used by the interface. `TestClock` replaces only scheduling and monotonic time. It allows explicit event sequencing, cancellation, pending-timer counting, and deliberate invocation of stale callbacks. Storage tests use a small in-memory implementation of the actual Storage interface with the real `saveState()` and `loadState()` functions. PNG tests inspect actual canvas RGBA output and PNG encoding.

| Test | Included check |
| --- | --- |
| 01 | 256 DOM cells, 16 CSS Grid columns, complete unique indexes |
| 02 | One pixel, one transaction, one chronological event |
| 03 | Five-cell continuous stroke as one transaction |
| 04 | Repeated visits preserve a blue original while painting red |
| 05 | No-op paint and eraser operations produce no history |
| 06 | Whole-stroke Undo and exact inverse event |
| 07 | Whole-stroke Redo and forward event |
| 08 | A/B/C, Undo C, D branches correctly |
| 09 | Single clear transaction, Undo Clear, Redo Clear, empty clear |
| 10 | Chronological reconstruction through branching, undo, redo, clear |
| 11 | Blank start, exact event order, final artwork, unchanged history |
| 12 | Live 1x/2x/4x speed changes without skips or duplicates |
| 13 | Pause freezes board/index; Resume uses the next event |
| 14 | Clear during replay rejects a retained stale callback |
| 15 | Actual pointer controller's release-outside cleanup path |
| 16 | Storage round-trip restores board, stacks, log, and preferences |
| 17 | Malformed JSON and unsupported versions preserve original data |
| 18 | Iterative connected fill, boundaries, no-op fill, one transaction |
| 19 | PNG dimensions, exact colors/alpha, crisp scaling, PNG encoding |
| 20 | Repeated play/stop/restart has one pending timer at most |
| 21 | Unrelated-pointer rejection and cancellation/focus-loss cleanup |
| 22 | Explicit uncommitted stroke rollback |
| 23 | Coordinate-based captured-pointer mapping and line interpolation |
| 24 | Quota and storage-access failures never return success |
| 25 | Duplicate changes, broken events, incomplete history are rejected |
| 26 | Saving preferences during replay persists the committed artwork |
| 27 | Affected-only rendering and no-op preservation of redo |
| 28 | All six templates are editable transactions and reconstruct correctly |
| 29 | An injected replay interruption restores artwork and unlocks editing |

### Verification Status

The implementation and test source have been statically inspected during development. **A browser/JavaScript execution tool was not available in the implementation environment, so no runtime pass count is claimed in this submission.** The live diagnostics report is computed by actual assertions when the page opens, not hardcoded to a successful result.

The native pointer-controller tests exercise real controller methods with synthetic event data, not physical mouse/touch hardware. The storage test covers a real serialization/restoration round-trip, not an actual browser refresh. Native tests do not replace the following browser checks.

### Manual Browser Acceptance

1. Open the page, inspect Settings > Run tests, and record the actual results and browser version.
2. Drag over five cells and back across the same cells. Verify one Undo removes the whole stroke and Redo restores it.
3. Begin a drag, move outside the canvas, and release. Start another drag to confirm clean pointer state.
4. Test touch painting and page scrolling on a real mobile device. Open the color inspector, rename through Settings, and verify Undo/Redo remain accessible.
5. Paint A/B/C, Undo C, paint D, and verify C cannot be redone.
6. Replay at 1x, change to 2x and 4x, pause and resume, and verify the final board matches the artwork.
7. Start playback, then Clear Board halfway through. Wait several seconds and verify no pixels reappear. Undo should restore the full pre-replay artwork.
8. Create artwork with available redo history, change color/tool, wait for Saved, refresh, and verify the artwork, preferences, Undo, Redo, and replay.
9. Test denied/quota-limited storage in browser tools, and corrupt a disposable local save. Confirm visible failures and recovery without overwriting the corrupt value.
10. Download PNGs with both background options, inspect dimensions and transparency in an image viewer, and confirm sharp edges.
11. Repeat start/stop/restart, hide and return to the tab, and check the browser console for errors.
12. Check keyboard-only editing, modal focus, screen-reader announcements, reduced motion, and desktop/tablet/mobile layouts.

## Screenshots And Recording

No screenshot or screen recording is included. A real browser capture was not available in the implementation environment; visual evidence has not been fabricated. This required submission item remains outstanding until browser testing is performed.

After completing the browser checks, capture the desktop workspace with an edited template, a mobile workspace with the inspector open, and the actual diagnostics report. A short recording should show a continuous stroke, Undo/Redo, a speed change, and Clear during replay. Do not substitute a generated mockup or a PNG artwork export for a screenshot of the running application.

## Deployment

Publish this folder to any static host, including GitHub Pages, Netlify, Cloudflare Pages, or a conventional static web server. Serve `index.html` as the root document; there are no routes to rewrite or build outputs to generate. `README.md` is documentation only.

Use HTTPS for a public deployment and keep the origin stable: localStorage belongs to that browser and origin. Moving domains, changing ports, clearing browser data, or using another browser does not carry the saved workspace with it. Keep an exported copy of important artwork. A private browsing session may discard storage when closed.

For restricted networks, the editor has local font fallbacks. The core drawing and state code is contained in the HTML, although the hosting-mandated CDN script and web fonts still make external requests when available. No artwork or event history is uploaded by the application.