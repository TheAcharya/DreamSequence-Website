---
title: "Main Window"
icon: octicons/browser-24
---
# Main Window

![Main Window](/assets/ds-main.png)
/// caption
Main Window
///

**Dream Sequence** opens as a single dark window in three columns:

| Column | What it is for |
|---|---|
| [Sidebar](#sidebar) | Choose which sequences to show — all, favourites, your own, a tag, or an aspect ratio |
| [List](#list) | Search, sort, and select sequences |
| [Detail](/user-guide/sequence-detail) | View or edit the selected sequence |

The [footer](#footer) under the detail column holds New Sequence, Edit, and Send. The window remembers its size and position between launches.

## Sidebar

The sidebar pins four rows at the top:

| Row | Shows |
|---|---|
| `All Sequences` | Every visible sequence |
| `Favourites` | Sequences you have starred |
| `User` | Your own sequences only |
| `Recently Deleted` | Sequences you have deleted, with a count — see [Recently Deleted](/user-guide/sequence-detail/#recently-deleted) |

Below that sit `Tags` and `Aspect Ratio`.

### Tags

`Tags` are labels you create and apply to sequences. Selecting a tag in the sidebar shows every sequence that carries it.

![Creating a New Tag](/assets/ds-main-02.png)
/// caption
Creating a New Tag
///

- Press `+` beside Tags to create a tag.
- Drag a sequence onto a tag to apply it.
- Right-click a tag to `Rename…` or `Delete…`.
- You can also add or remove tags while [editing a sequence](/user-guide/sequence-detail/#tags).

| Rule | Detail |
|---|---|
| Length | Up to 28 characters |
| One name, one tag | `Client`, `CLIENT`, and `client` are the same tag. If a name is already in use, **Dream Sequence** tells you and lets you choose another |
| Rename | Updates the tag everywhere it appears. To change only its capitals, rename `client` to `Client` |
| Delete | Asks first, then removes the label. The sequences themselves stay in the library |

!!! info "Info"
    Built-in sequences can be favourited and tagged. Their frame size, rate, and notes cannot be edited, and they cannot be deleted.

!!! info "Info"
    The tags that come with **Dream Sequence** can be renamed or deleted too. To bring a deleted one back, press ++cmd+z++ straight away, or create a tag with the same name: it returns on every built-in sequence that had it.

### Aspect Ratio

![Aspect Ratio](/assets/ds-main-03.png)
/// caption
Aspect Ratio
///

`Aspect Ratio` groups are built automatically from the sequences currently visible in your library. Each sequence is grouped by the picture it makes in Final Cut Pro — for example `1.78:1` or `2.39:1` — and the ratios are listed under `Aspect Ratio` in the sidebar.

For most sequences that is simply width ÷ height. Formats with non-square pixels use the shape Final Cut Pro shows: Anamorphic, HDV `1440 × 1080`, and DVCPRO HD `1280 × 1080` sequences appear under `1.78:1`, and NTSC / PAL 4:3 sequences such as `720 × 480 @ 29.97i` DV appear under `1.33:1`.

- Select a ratio to show only sequences that match it.
- Groups appear and disappear as sequences enter or leave the library — there is nothing to create, rename, or delete.

!!! info "Info"
    Aspect Ratio groups update from the live library. They are separate from [Tags](#tags), which you manage yourself.

## List

The middle column shows the sequences for the current sidebar selection. Each row shows:

| Part | Meaning |
|---|---|
| Title | Frame size and rate, such as `1920 × 1080 @ 24p` |
| Subtitle | The aspect ratio, after the format for DV and Anamorphic sequences, such as `DV Anamorphic · 1.78:1` |
| Person icon | A sequence of your own |
| Star | A favourite |

### Select

| Action | Result |
|---|---|
| Click | Selects one sequence |
| ++cmd++-click | Adds or removes a sequence |
| ++shift++-click | Selects a range |
| ++up++ / ++down++ | Moves the selection |
| ++shift+up++ / ++shift+down++ | Extends the selection |
| ++cmd+a++ | Selects every sequence in the current list |

Click a row first, so that the keys act on the list rather than the search field.

!!! warning "Warning"
    Your selection stays when you change the sidebar, search, or sort, even if the new list does not show it. Edit and Send act on that selection, so check the detail column, or the number in `Send N to Final Cut Pro`, before you Send.

### Right-click menu

| Where | Commands |
|---|---|
| Any live list | `Edit`, `Duplicate`, `Add to Favourites`, `Delete` |
| Recently Deleted | `Put Back`, `Delete Permanently` |

With several sequences selected, `Duplicate`, `Delete`, `Put Back`, and `Delete Permanently` act on all of them, for example `Duplicate 3 Sequences` or `Delete 3 Sequences Permanently`. `Edit` and `Add to Favourites` act only on the row you right-clicked.

!!! info "Info"
    Delete moves your sequences to Recently Deleted without asking. Press ++cmd+z++ to put them back. Delete Permanently and Empty always ask first, and they clear undo history.

### Empty States

When the list has nothing to show, **Dream Sequence** explains why — for example `No Favourites`, `No User Sequences`, or `No Results` when a search finds nothing.

## Search

Use the search field at the top of the list. Type freely to match name, size, rate, aspect ratio, tags, and notes. Every word you type must match.

!!! info "Info"
    Search looks only inside the current sidebar selection. Choose `All Sequences` to search the whole library.

Short codes narrow the search to one field:

| Code | Matches | Example |
|---|---|---|
| `nm:` | Name | `nm:1920` |
| `wd:` | Width | `wd:4096` |
| `ht:` | Height | `ht:1080` |
| `tg:` | Tag | `tg:Full HD` |
| `ar:` | Aspect ratio | `ar:1.78` |
| `nt:` | Notes | `nt:hero` |
| `rt:` | Rate | `rt:24p` |

### Free Text or Short Code

Free text looks in every field. A short code looks in one field only, so it leaves out matches from the others:

| Query | What you get |
|---|---|
| `720` | Sequences with `720` in the width, the height, or a tag |
| `ht:720` | Only sequences with `720` in the height |
| `tg:720` | Only sequences with `720` in a tag, such as `720p` |
| `70` | Tags such as `70mm`, and also sizes that contain `70` |
| `tg:70` | Only tags such as `70mm` and `Ultra Panavision 70` |

!!! info "Info"
    Sometimes both give the same result. In the built-in library `DCI` appears only in tags, so `dci` and `tg:dci` find the same sequences. If you write `DCI` in the notes of one of your own sequences, `dci` finds it too, but `tg:dci` does not.

### Examples

| Query | What you get |
|---|---|
| `1920 24p` | Sequences that mention both `1920` and `24p` |
| `wd:1920` | Sequences whose width contains `1920` |
| `ht:1080 rt:24p` | Height `1080` and rate `24p` |
| `tg:Film` | Sequences with a tag that includes `Film` |
| `tg:Full HD` | Tag search across more than one word |
| `tg:"Full HD"` | The same tag search, written in quotes |
| `ar:1.78` | Sequences shown as `1.78:1` (16:9) |
| `ar:2.39` | Scope-shaped sequences shown as `2.39:1` |
| `rt:24p` | Sequences at 24p |
| `rt:i` | Interlaced rates — `25i` and `29.97i` |
| `nt:plate` | Sequences whose notes mention `plate` |
| `tg:Anamorphic rt:25i` | PAL Anamorphic sequences |
| `tg:IMAX ar:1.78 rt:24p` | Must match all three |
| `-tg:IMAX` | Hide sequences tagged with `IMAX` |
| `1920 -60p` | Keep `1920`, leave out `60p` |
| `"Hero plate"` | Match that exact phrase |

!!! info "Info"
    You can combine short codes in one search. Use quotes when a value has spaces. Search ignores capital letters. `ar:` matches the ratio text shown in the app (`1.78:1`), not `16:9`, so search `tg:16:9` for the tag.

### Search Help

![Search Help](/assets/ds-main-04.png)
/// caption
Search Help
///

Press the `i` (info) button beside the search field to open the search help popover. It stays open while you browse and covers:

- Free text matching
- The short-code table
- How width, height, aspect ratio, and rate values are read
- Tips for multi-word values, combining filters, and excluding matches with `-`

!!! info "Info"
    The popover is a quick in-app reminder of the same codes and tips documented on this page.

## Sorting

![Sorting](/assets/ds-main-05.png)
/// caption
Sorting
///

Press the ↑↓ control above the list to open the sort popover. It stays open while you choose.

| Control | Options |
|---|---|
| `Sort By` | Name <span class="md-badge">Default</span>, Width, Height, Resolution, Rate, Aspect Ratio, Last Edited, Date Created |
| `Group By` | None, Width <span class="md-badge">Default</span>, Aspect Ratio, Rate, Orientation, Type |
| `Order` | Ascending <span class="md-badge">Default</span> or Descending |

- Resolution sorts by the total number of pixels.
- Rate sorts by real frames per second, with progressive rates before interlaced.
- Aspect Ratio uses the ratio shown in the app.
- Orientation groups sequences as Landscape, Square, and Portrait. Type groups them as Built-in and User.

!!! info "Info"
    Recently Deleted keeps its own settings and can also sort by `Date Deleted` <span class="md-badge">Default</span>, latest first, with no groups.

## Hide Default Sequences

Off <span class="md-badge">Default</span>. Choose `View` → `Hide Default Sequences` (++cmd+shift+h++) to hide the built-in library from the list. Your own sequences and Recently Deleted stay available. Choose it again to bring the built-in library back.

## Footer

The footer sits under the detail column.

| Control | Shortcut | What it does |
|---|---|---|
| `New Sequence` | ++cmd+n++ | Opens the editor on a [new sequence](/user-guide/sequence-detail/#new-sequence) |
| `Edit` | ++cmd+e++ | [Edits](/user-guide/sequence-detail/#edit) the selected sequence, when it is one of your own |
| `Send to Final Cut Pro` | ++option+cmd+s++ | [Sends](/user-guide/send-sequence) every selected sequence to Final Cut Pro |
| `?` | | Opens the help page for Send |

!!! info "Info"
    When a button is unavailable, hold the pointer over it to see why — for example `Duplicate a built-in sequence to customise it.`
