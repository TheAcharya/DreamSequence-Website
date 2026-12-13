---
title: "Sequence Detail"
icon: octicons/note-24
---
# Sequence Detail

![](/assets/ds-main-detail.png)
/// caption
Sequence Detail
///

The detail column shows the sequence you have selected. With nothing selected, or with more than one sequence selected, it shows a short empty state. Select several sequences when you want to [Send Sequence](/user-guide/send-sequence), Duplicate, or Delete. Editing needs a single sequence of your own.

## Viewer

When one sequence is selected, the detail column shows:

- The title, such as `2048 × 1080 @ 24p`
- Width, height, rate, and aspect ratio
- Format, when the sequence is a DV or Anamorphic variant — for example `DV Anamorphic`
- Notes and tags, when present
- An aspect-ratio diagram with Action Safe and Title Safe guides
- A ShotOnWhat link when a matching film aspect ratio is available
- The last edited date

!!! info "Info"
    The diagram fills the space below the fields. Action Safe is drawn at 90% and Title Safe at 80% of the frame.

!!! info "Info"
    The ShotOnWhat link opens films that use a similar aspect ratio in your browser. It appears when the ratio is close to a known cinema format. Portrait frames do not show a link.

!!! info "Info"
    Some built-in formats (interlaced, DV, or Anamorphic) are send-only — Edit and Duplicate stay unavailable.

## New Sequence

Press `New Sequence` in the footer, or ++cmd+n++.

- Starts a `1920 × 1080` draft at the [Default Rate](/user-guide/settings/#general) from `Settings` → `General`
- Opens the editor straight away
- Stays unsaved until you press `Save` (or ++cmd+s++ / ++cmd+enter++)

!!! info "Info"
    Until you Save, the new sequence is not in your library or on disk. Cancel, click away, or switch to another sequence without saving abandons the draft. It does not appear in Recently Deleted, and there is nothing to undo.

## Edit

Press `Edit` in the footer, or ++cmd+e++, with one of your sequences selected.

Save with `Save`, ++cmd+s++, or ++cmd+enter++. Cancel with `Cancel` or ++esc++.

!!! info "Info"
    If you leave an edit with unsaved changes — Cancel, clicking another row, Edit on another row, or Duplicate — **Dream Sequence** asks `Discard Changes?` first.

### Width and Height

Set the frame size for the Custom project.

!!! info "Info"
    The smallest Custom frame Final Cut Pro allows is `11 × 1`.

!!! warning "Warning"
    Save is refused when width or height is empty, or below 11 × 1. An `Invalid Frame Size` alert appears and you stay in edit mode.

### Rate

Choose the progressive rate for the sequence.

!!! info "Info"
    Available rates are `23.98p`, `24p`, `25p`, `29.97p`, `30p`, `50p`, `59.94p`, `60p`, `90p`, `100p`, and `120p`.

### Notes

Add optional notes for the sequence. Notes appear in the detail viewer and can be matched in [Search](/user-guide/main-window/#search).

### Tags

![](/assets/ds-main-detail-02.png)
/// caption
Tags
///

Tags group sequences in the [sidebar](/user-guide/main-window/#sidebar) and appear in the detail viewer when a sequence has any.

While editing one of your sequences:

1. Press `Add tag` under Tags to open the tag picker.
2. Choose an existing tag, or type a name and choose `Create “…”` — or `New Tag…` — to make a new one.
3. Remove a tag by pressing the `×` on its chip.
4. Press `Save` to keep the changes.

!!! info "Info"
    Tag names can be up to 28 characters. New tags created here also appear under Tags in the sidebar. If you type the name of a tag that already exists, in any capitals — `client` when `Client` exists — Dream Sequence tells you and offers to use the existing tag instead.

You can also drag a sequence onto a tag in the sidebar to apply it. Press `+` beside Tags to create a tag without opening Edit. Right-click a tag to `Rename…` or `Delete…`.

!!! info "Info"
    Built-in sequences can be tagged from the sidebar. Their frame size, rate, and notes still cannot be edited — use Edit only on sequences of your own.

## Duplicate

Press ++cmd+d++, or choose Duplicate from the list or Edit menu.

- Copies every selected sequence that can be duplicated
- Each copy is one of your sequences and can be edited

!!! info "Info"
    Some built-in formats cannot be duplicated and are skipped.

## Favourite

Press ++cmd+f++ (`Edit` → `Add to Favourites`), or right-click the row and choose `Add to Favourites`, with one sequence selected. Choose `Remove from Favourites` the same way to take the star off. A star appears beside favourite sequences in the list.

Built-in and user sequences can both be favourited. Favourites appear under the Favourites row in the sidebar.

## Recently Deleted

Select `Recently Deleted` in the sidebar to review sequences you have deleted.

- `Put Back` restores a sequence to your library
- `Delete Permanently…` and `Empty` ask first; those sequences cannot be restored
- Edit, Duplicate, Favourite, and Send are unavailable here

!!! info "Info"
    Items stay until you put them back, delete them, or empty the list. There is no automatic clean-up.

!!! info "Info"
    Delete (++cmd+backspace++) moves your sequences here without asking. Press ++cmd+z++ to undo. `Delete Permanently…` and `Empty` also clear the undo history for library changes.

!!! info "Info"
    An unsaved New Sequence draft never lands here. Only sequences that were saved to your library can be deleted.
