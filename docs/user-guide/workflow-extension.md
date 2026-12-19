---
title: "Workflow Extension"
icon: octicons/project-symlink-24
---
# Workflow Extension

![Dream Sequence's Workflow Extension](/assets/ds-workflow-extension.png)
/// caption
Dream Sequence's Workflow Extension
///

**Dream Sequence** includes a Final Cut Pro Workflow Extension. It is a read-only browser of the same library you use in the main app — built-in sequences plus your favourites and user sequences — with its own Send button.

| | Main app | Workflow Extension |
|---|---|---|
| Browse, search, and sort | Yes | Yes |
| Send to Final Cut Pro | Yes | Yes |
| Create, edit, duplicate, delete | Yes | No |
| Favourite and tag | Yes | Shown only |
| Tags, Aspect Ratio, Recently Deleted in a sidebar | Yes | No |
| CSV import and export | Yes | No |
| Notification banner after Send | Yes | No |

## Open the Extension

1. Install **Dream Sequence**.
2. In Final Cut Pro, choose `Window` → `Extensions` → `Dream Sequence`.
3. Choose a tab and browse the list.

```mermaid
flowchart LR
    subgraph App["Dream Sequence"]
        Manage["Create · Edit<br/>Favourites · Tags"]
    end
    Library[("Sequence<br/>library")]
    subgraph Host["Final Cut Pro"]
        Extension["Workflow<br/>Extension"]
    end
    Manage -->|"saves"| Library
    Library -->|"Refresh"| Extension
    Extension -->|"Send"| Event["New event in<br/>this Final Cut Pro"]
    Extension -->|"Open app"| Manage
```

## Tabs

The extension has three tabs across the top of the list.

### All Sequences

Shows every sequence in the shared library — built-in sequences and your own.

### Favourites

![Workflow Extension - Favourites](/assets/ds-workflow-extension-02.png)
/// caption
Workflow Extension - Favourites
///

Shows sequences you have starred in the main app.

!!! info "Info"
    Star sequences in **Dream Sequence**, then press `Refresh` in the extension to update Favourites.

### User

![Workflow Extension - User](/assets/ds-workflow-extension-03.png)
/// caption
Workflow Extension - User
///

Shows sequences you have created, duplicated, or imported.

!!! info "Info"
    Create or import sequences in the main app, then press `Refresh` in the extension to update User.

!!! info "Info"
    To see one tag, as the main app's sidebar does, search for it — for example `tg:Film`. Use `ar:2.39` for an aspect ratio.

## Search

The extension uses the same search field behaviour as the main app. Type freely to match name, size, rate, aspect ratio, tags, and notes — every word you type must match. Short codes such as `nm:`, `wd:`, `ht:`, `tg:`, `ar:`, `nt:`, and `rt:` narrow the search to one field.

Press the `i` (info) button beside the search field for the same [Search Help](/user-guide/main-window/#search-help) popover as the main app. See also [Main Window › Search](/user-guide/main-window/#search) for the full short-code table, examples, and tips (quotes, combining filters, and excluding matches with `-`).

!!! info "Info"
    Search is limited to the active tab (`All Sequences`, `Favourites`, or `User`). Changing tab or search keeps only selections you can still see.

## Sorting

Press the ↑↓ control beside the search field for `Sort By`, `Group By`, and `Order` — the same options as the main app. See also [Main Window › Sorting](/user-guide/main-window/#sorting) for the full list.

!!! info "Info"
    The extension remembers its own Sort / Group / Order settings, separate from the main app. Date Deleted is not available here (Recently Deleted is main-app only).

## Browse and Select

Each row shows the title and aspect ratio, up to five tags, a person icon for your own sequences, and a star for favourites. Hold the pointer over the tags to see them all. The number of sequences shown is under the list.

- Click, ++cmd++-click, and ++shift++-click work as they do in the main app.
- Nothing is selected when the extension opens, so pick the sequences you want before Send.
- The list is mouse-driven; the arrow keys and ++cmd+a++ selection belong to the main app.

## Refresh

Press `Refresh` after you create, edit, favourite, or tag sequences in the main app, so the extension shows the latest library. Your selection is kept.

## Send to Final Cut Pro

Press `Send to Final Cut Pro` (or `Send N to Final Cut Pro`) to create empty projects from your selection, the same way as the main app — including the same [formats](/user-guide/send-sequence/#formats) and a new `Dream Sequence - yyMMdd-HHmmss` event for each Send.

!!! info "Info"
    Send goes to the Final Cut Pro you opened the extension in, even when you have two editions installed.

See also [Send Sequence](/user-guide/send-sequence).

## Open Dream Sequence

Press `Open Dream Sequence` to launch the main app when you need to create, edit, or manage tags.
