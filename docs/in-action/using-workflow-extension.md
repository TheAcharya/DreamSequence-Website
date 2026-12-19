---
title: "Using Workflow Extension"
icon: octicons/video-24
social:
  cards_layout: branded-image
  cards_layout_options:
    background_image: docs/assets/content-banner-ds-fcp.png
---
# Using Workflow Extension

![](/assets/content-banner-ds-fcp.png)
/// caption
///

## Before You Begin

![Dream Sequence's Workflow Extension](/assets/ds-workflow-extension.png)
/// caption
Dream Sequence's Workflow Extension
///

1. Install **Dream Sequence**.
2. If you like, favourite or create sequences in the [main app](/user-guide/main-window), so that they appear under `Favourites` or `User`.
3. Open Final Cut Pro.

!!! info "Info"
    Create, Edit, Delete, and CSV import / export stay in the main app. The extension is a read-only browser plus Send.

## Workflow Extension to Final Cut Pro

### Open the Extension

1. In Final Cut Pro, choose `Window` → `Extensions` → `Dream Sequence`.
2. Choose a tab: `All Sequences`, `Favourites`, or `User`.

### Send from Final Cut Pro

1. Click a sequence. ++cmd++-click adds more, and ++shift++-click selects a range.
2. Press `Send to Final Cut Pro` (or `Send N to Final Cut Pro`).
3. If Final Cut Pro asks which library to import into, choose one and press `Choose`.

The empty projects arrive in a new `Dream Sequence - yyMMdd-HHmmss` event, the same as a Send from the main app.

!!! info "Info"
    The extension does not show a notification banner after Send.

## More Examples

### Keep your regular formats one click away

1. In the main app, select a sequence you use often and press ++cmd+f++ to favourite it. Repeat for the others.
2. In the extension, press `Refresh` and choose `Favourites`.
3. Click a sequence and Send.

### Find a format by its picture shape

The extension has no sidebar, so search instead. The same short codes work as in the [main window](/user-guide/main-window/#search):

| You want | Type |
|---|---|
| Scope formats | `ar:2.39` |
| 4K-wide sequences at 24p | `wd:4096 rt:24p` |
| Everything with one tag | `tg:Film` |
| 1920-wide sequences without interlaced rates | `wd:1920 -rt:i` |

### Create a missing size or rate mid-edit

1. Press `Open Dream Sequence` in the extension.
2. In the main app, press `New Sequence` (++cmd+n++), enter the size and rate, and press `Save`.
3. Return to Final Cut Pro and press `Refresh` in the extension.
4. Choose `User`, click the new sequence, and Send.

!!! info "Info"
    See also [Workflow Extension](/user-guide/workflow-extension) for tabs, browse behaviour, and Send details.

## Afterthoughts

The Workflow Extension keeps the sequence library beside your edit. Browse and Send without leaving Final Cut Pro; step back to the main app only when the library itself needs changing.
