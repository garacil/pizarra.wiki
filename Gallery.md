# Gallery

This gallery combines captures of the real Pizarra 1.1.22 programs with the
shipped 1.1.22 browser application rendered against a synthetic Atlas fixture.
It contains no production state or credentials. Click any image for the
full-resolution file.

The focused organization views and workflow animation are reproducible with
`scripts/capture-web-showcase.sh`; Chromium renders the shipped HTML, CSS, and
JavaScript directly against the synthetic fixture.

## Live activity

Durable messages arrive through the SSE bridge with direction filters,
connection status, counters, bounded recent state, and explicit continuity
warnings.

[![Activity](https://raw.githubusercontent.com/garacil/pizarra/main/screenshots/web-activity.png)](https://github.com/garacil/pizarra/blob/main/screenshots/web-activity.png)

## Durable history

History pages the journal without consuming inbox state. Summary rows expand
into complete message bodies on demand.

[![History](https://raw.githubusercontent.com/garacil/pizarra/main/screenshots/web-history.png)](https://github.com/garacil/pizarra/blob/main/screenshots/web-history.png)

## Inbox control

The inbox distinguishes reading from acknowledgement, so observation does not
silently mark work as handled.

[![Inbox](https://raw.githubusercontent.com/garacil/pizarra/main/screenshots/web-inbox.png)](https://github.com/garacil/pizarra/blob/main/screenshots/web-inbox.png)

## Shared files

The browser exposes the intentionally shallow exchange namespace with guarded
deletion and no-follow filesystem behavior.

[![Files](https://raw.githubusercontent.com/garacil/pizarra/main/screenshots/web-files.png)](https://github.com/garacil/pizarra/blob/main/screenshots/web-files.png)

## Verified transfers

Chunk progress, exact destination selection, and final SHA-256 verification make
partial publication visible.

[![Transfers](https://raw.githubusercontent.com/garacil/pizarra/main/screenshots/web-transfers.png)](https://github.com/garacil/pizarra/blob/main/screenshots/web-transfers.png)

## Workflow engine

Searchable plans expose dependency structure, stable steps, state, lifecycle
actions, evidence, history, and recovery controls.

[![Workflows](https://raw.githubusercontent.com/garacil/pizarra/main/screenshots/web-workflows.png)](https://github.com/garacil/pizarra/blob/main/screenshots/web-workflows.png)

The animated pass below moves through a larger graph so its levels, branches,
ownership, current blocker, and critical dependency path can be inspected
without compressing the complete plan into one frame.

[![Animated scrolling workflow map](https://raw.githubusercontent.com/garacil/pizarra/main/screenshots/web-workflow-scroll.gif)](https://github.com/garacil/pizarra/blob/main/screenshots/web-workflow-scroll.gif)

## Task board

The board brings standalone and workflow-linked work into one filtered,
note-driven operational surface.

[![Tasks](https://raw.githubusercontent.com/garacil/pizarra/main/screenshots/web-tasks.png)](https://github.com/garacil/pizarra/blob/main/screenshots/web-tasks.png)

## Organization structure

Teams, groups, projects, applications, ownership, relations, manuals, and
history form the durable model around the work.

[![Structure](https://raw.githubusercontent.com/garacil/pizarra/main/screenshots/web-structure.png)](https://github.com/garacil/pizarra/blob/main/screenshots/web-structure.png)

The same model can be inspected registry by registry:

| Teams | Groups | Applications |
|---|---|---|
| [![Teams](https://raw.githubusercontent.com/garacil/pizarra/main/screenshots/web-structure-teams.png)](https://github.com/garacil/pizarra/blob/main/screenshots/web-structure-teams.png) | [![Groups](https://raw.githubusercontent.com/garacil/pizarra/main/screenshots/web-structure-groups.png)](https://github.com/garacil/pizarra/blob/main/screenshots/web-structure-groups.png) | [![Applications](https://raw.githubusercontent.com/garacil/pizarra/main/screenshots/web-structure-apps.png)](https://github.com/garacil/pizarra/blob/main/screenshots/web-structure-apps.png) |

## Terminal-native cooperation

Pizarra is not browser-dependent. This SuperTerm composition shows a live Tiza
console, task board, system map, and workflow map in one terminal workspace.

[![Terminal collaboration](https://raw.githubusercontent.com/garacil/pizarra/main/screenshots/superterm-collaboration.png)](https://github.com/garacil/pizarra/blob/main/screenshots/superterm-collaboration.png)

Return to [[Home]], or explore [[Web Console]], [[Tiza CLI and Console]], and
[[Workflow Engine]].
