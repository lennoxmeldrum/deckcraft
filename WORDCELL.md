# WordCell patches

This fork's `wordcell` branch is [storytold/deckcraft](https://github.com/storytold/deckcraft)
`main` plus the small "host mode" changes [WordCell](https://github.com/lennoxmeldrum/wordcell)
needs to show DeckCraft as one of its tabs. `main` mirrors upstream unchanged. Each change is its
own commit and is meant to be offered upstream; when upstream has it, drop it here.

| # | Change | Commit subject | Upstream PR |
|---|---|---|---|
| D1 | `SlideApp::reinstall_context(ctx)`: install DeckCraft's interface fonts again after another app drew (theme, mode and scale come in each frame's input) | WordCell host: SlideApp::reinstall_context | not yet opened |
| D2 | `Session::document_mut(uid)`: a host marks any open presentation saved | WordCell host: Session::document_mut by uid | not yet opened |
| D3 | `SlideApp::new` takes a craft runtime a host installed already (it installs only its fonts over it) | WordCell host: SlideApp::new over a host's runtime | not yet opened |
| D4 | `SlideApp::background_work`: `logic` without the root window's close path, for a host that runs its own | WordCell host: SlideApp::background_work | not yet opened |

DeckCraft needs nothing else to be hosted: the rest of its `Session` API is public, and `SlideApp`
draws one window (plus Presenter View and View › New Window, which open windows of their own).

Upstream's own workflows are disabled in this fork (Actions › each workflow › Disable): they need
storytold's secrets and shared actions. Only `sync-upstream.yml` runs: daily, it mirrors upstream
`main` and merges it into `wordcell`. When the merge conflicts only with a compat commit (below),
upstream has made that change itself: the sync reverts the compat commit and merges again. Any
other conflict fails the run and opens one issue on lennoxmeldrum/wordcell (forks have no issues).
It needs a `WORDCELL_BOT_TOKEN` secret; see that file's header.
