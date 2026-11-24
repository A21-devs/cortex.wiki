# Using Cortex

## The figure

Open Cortex from the ribbon icon. The stage shows your record as a standing figure:

- **Brain:** your notes and the agents' notes, each in its area's territory and colour.
- **Spinal cord:** time, oldest at the brainstem and newest at the bottom tip. Undated entries sit just below it.
- **Fronds:** each conversation is a nerve that leaves the cord where it started. Long conversations grow long fronds, and each branch is one part of the conversation.

| Do this | To |
|---|---|
| Hover a point | See what it is |
| Click a point | Select it and open it in the sheet on the right |
| Double-click a frond | Select the whole conversation and the notes made from it |
| Drag | Turn the figure |
| Right-drag or Shift + drag | Pan |
| Wheel | Zoom toward the cursor |
| Double-click empty space | Home view |
| Right-click a point | Open, trace its sources, trace everything like it, pin, copy a link |

Vault notes open in Obsidian's own editor. Messages, documents and the agents' notes open in Cortex's readers, which show your original words first.

## The parts around the stage

- **Key bar** (top left): what the colours mean. Click a row to pick out that group.
- **Compass** (bottom left): a ring of the brain's areas. Click a segment to turn the figure toward that area and limit every view to it. Click the centre to go back to all areas. `[` and `]` step through areas.
- **Time strip** (bottom): how much you wrote and when. Drag across it to set the period every view follows.
- **Tool column** (right): Display (dot size, glow, motion), Chart, Names, Lines, Spin, Home and Immersive mode.
- **Sheet** (right): every page and reader opens here, with Back and a crumb line showing how you got there.

## Groups and charts

The **shape bar** at the top right has a slider from **Body** to **Groups** or **Chart**. The same particles move between the figure and the new arrangement. Nothing in your record changes.

- **Groups** pulls points into labelled clouds by any dimension: area, folder, source, month, label and so on.
- **Chart** (key C) draws one of 20 charts with the particles themselves, in four families:
  - Compare: ranked bars, matrix, treemap, icicle, bubble pack, nested bubbles
  - Over time: stream graph, bands, ridgeline, calendar heatmap, timeline lanes, arc diagram, diverging area, two sides, beeswarm
  - Rhythm: radial clock, radial heatmap
  - Connections: alluvial, chord, 3D clusters

On the Chart page you pick what goes on each axis and the colour. Each chart also marks up to three readings (the busiest cell, the peak hour, the longest run), and each reading has a Trace button. **Ask about this chart** opens Ask with the chart attached. **Show as table** opens the same numbers as a table you can copy as CSV or Markdown.

## Pages

The left rail (or the page picker on narrow windows) opens:

| Page | What it's for |
|---|---|
| Brain | The stage on its own |
| Read | Everything by date, folder or source, with a filter |
| Write | A new entry in your own words. It joins the record as yours and is never rewritten |
| Today | What you wrote and imported today, and a link to today's daily note |
| Add sources | Bring in more notes, exports and folders |
| Time | Your spine laid flat: your words against the assistant's, decisions, questions, plans and abandoned ideas over time, and a weekday by hour grid |
| Data | The Time page as a table |
| Yours | How much of the record is in your voice, and what is still open for you |
| Checks | The agents' decisions waiting for you |
| Agents | What the agents did, what it cost, and the access log |
| Files | Imported documents and attachments |
| Guide | Five short cards on the parts only Cortex has, and the shortcuts |
| Ask | Jumps to Ask in the command line |

## Find and Ask

The command line floats at the bottom of the stage.

- **Find:** press Ctrl K (or `/`) and type. Matching points light up as you type.
- **Ask:** press Tab in the command line (or Ctrl Shift K) and ask a question about your record. Answers only use your record and cite it. Every quote is checked against the original text before it is shown.
- **Actions:** type `/` at the start of Ask for `/trace`, `/chart`, `/arrange`, `/period`, `/correct`, `/merge`, `/leave-out` and `/refresh`. Cortex carries out the action itself, never the model, and every change gets an Undo.

Everything that picks out points (a search, an area, a week, a chart band, an Ask result) shows as a removable token in the command line.

## Undo

Corrections, merges and things you leave out show up as a change card with **Undo change**, and all of them are listed in Change history. Ctrl Z and Ctrl Shift Z undo and redo the last Cortex change. Nothing is ever deleted.

## Keyboard

| Key | Action |
|---|---|
| Ctrl K or / | Find |
| Ctrl Shift K | Ask |
| Tab (in the command line) | Switch between Find and Ask |
| Esc | Close the top menu, sheet or console, then clear the input, tokens and selection |
| Space | Spin on or off |
| H | Home view |
| F | Frame the selection |
| O | Display |
| C | Chart page |
| G | Next shape: Body, Groups, Chart |
| L | Names on hover or always |
| K | Lines for the selection or for everything |
| I | Immersive mode |
| ? | Guide |
| [ and ] | Previous / next area |
| Alt 1 to Alt 5 | Brain, Read, Time, Agents, Sources |
| Alt ← / Alt → | Sheet back / forward |
| Ctrl Z / Ctrl Shift Z | Undo / redo |

These keys only work while focus is inside Cortex, so they never override Obsidian's own hotkeys. Every action is also an Obsidian command starting with "Cortex:", so you can bind it in Settings › Hotkeys.

## Try it without your own notes

Choose **Explore the sample record** on the empty Cortex tab, or **Sample record** in the header's More menu. It shows a made-up record and changes nothing. Leave it from the same menu.
