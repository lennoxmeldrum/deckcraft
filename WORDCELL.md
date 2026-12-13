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

## Compat commits

WordCell builds all three apps against one craft-libs and one egui commit, the newest any of them
pins (its `scripts/sync_upstream.py`), because they share one egui context and one craft-ui runtime.
When this app's upstream pins an older one, a few lines need the newer API. Each such fix is a
commit whose subject starts `WordCell compat:`; it is not for upstream, and goes (by itself, see
below) once upstream moves to that commit. With them this branch no longer builds alone: check it
with WordCell's `scripts/check_compat.py --forks <folder of the clones>`.

| # | Change | For |
|---|---|---|
| C1 | Charts take deleted axes and legend entries from the file's own XML, so an unedited chart is saved as it was | craft-libs 476e89ca (WordCraft's, 7 Dec 2026) |
| C2 | The unsaved-changes question is opened as a `HostedUnsavedChangesDialog` | craft-libs 476e89ca (WordCraft's, 7 Dec 2026) |

Upstream's own workflows are disabled in this fork (Actions › each workflow › Disable): they need
storytold's secrets and shared actions. Run `sync-upstream.yml` manually as the first step of WordCell’s monthly update. It mirrors upstream
`main` and merges it into `wordcell`; there is no scheduled run. When the merge conflicts only with a compat commit (below),
upstream has made that change itself: the sync reverts the compat commit and merges again. Any
other conflict fails the run and opens one issue on lennoxmeldrum/wordcell (forks have no issues).
It needs a `WORDCELL_BOT_TOKEN` secret; see that file's header.
