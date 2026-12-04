---
title: "Sequence Detail"
icon: octicons/note-24
---
# Sequence Detail

![Sequence Detail](/assets/ds-main-02.png)
/// caption
Sequence Detail
///

The detail column shows the sequence you have selected. With nothing selected, or with more than one sequence selected, it shows a short empty state. Select several sequences when you want to [Send Sequence](/user-guide/send-sequence), Duplicate, or Delete. Editing needs a single sequence of your own.

## Viewer

When one sequence is selected, the detail column shows:

- The title, such as `2048 × 1080 @ 24p`
- Width, height, rate, and aspect ratio
- Format, when the sequence is a DV or Anamorphic variant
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

Press **New Sequence** in the footer, or `⌘` `N`.

- Creates a **1920 × 1080** sequence at the [Default Rate](/user-guide/settings/#general) from Settings › General
- Places it at the top of your User list
- Opens the editor straight away

## Edit

Press **Edit** in the footer, or `⌘` `E`, with one of your sequences selected.

You can change:

- Width and height
- Rate
- Notes
- Tags

Save with **Save**, `⌘` `S`, or `⌘` `↩`. Cancel with **Cancel** or `Esc`.

!!! info "Info"
    Available rates are `23.98p`, `24p`, `25p`, `29.97p`, `30p`, `50p`, `59.94p`, `60p`, `90p`, `100p`, and `120p`.

!!! info "Info"
    The smallest Custom frame Final Cut Pro allows is **11 × 1**.

!!! info "Info"
    If you leave an edit with unsaved changes — Cancel, clicking another row, Edit on another row, or Duplicate — **Dream Sequence** asks **Discard Changes?** first.

!!! warning "Warning"
    Save is refused when width or height is empty, or below 11 × 1. An **Invalid Frame Size** alert appears and you stay in edit mode.

## Duplicate

Press `⌘` `D`, or choose Duplicate from the list or Edit menu.

- Copies every selected sequence that can be duplicated
- Each copy is one of your sequences and can be edited

!!! info "Info"
    Some built-in formats cannot be duplicated and are skipped.

## Favourite

Press `⌘` `F`, or use the star / context menu, with one sequence selected.

Built-in and user sequences can both be favourited. Favourites appear under the Favourites row in the sidebar.

## Recently Deleted

Select **Recently Deleted** in the sidebar to review sequences you have deleted.

- **Put Back** restores a sequence to your library
- **Delete Permanently…** and **Empty** ask first — these cannot be undone
- Edit, Duplicate, Favourite, and Send are unavailable here

!!! info "Info"
    Items stay until you put them back, delete them, or empty the list. There is no automatic clean-up.

!!! info "Info"
    Delete (`⌘` `⌫`) moves your sequences here without asking. Press `⌘` `Z` to undo.
