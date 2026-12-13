---
title: "Main Window"
icon: octicons/browser-24
---
# Main Window

![](/assets/ds-main.png)
/// caption
Main Window
///

**Dream Sequence** opens in three columns: `Sidebar`, `List`, and `Detail`. The window stays dark.

## Sidebar

The sidebar pins four rows at the top:

| Row | Shows |
|---|---|
| `All Sequences` | Every visible sequence |
| `Favourites` | Sequences you have starred |
| `User` | Your own sequences only |
| `Recently Deleted` | Sequences you have deleted |

Below that sit `Tags` and `Aspect Ratio`.

### Tags

`Tags` are labels you create and apply to sequences. Selecting a tag in the sidebar shows every sequence that carries it.

![](/assets/ds-main-02.png)
/// caption
Creating a New Tag
///

- Press `+` beside Tags to create a tag.
- Right-click a tag to `Rename…` or `Delete…`.
- Drag a sequence onto a tag to apply it.
- You can also add or remove tags while [editing a sequence](/user-guide/sequence-detail/#tags).

!!! info "Info"
    Tag names can be up to 28 characters.

!!! info "Info"
    Built-in sequences can be favourited and tagged. Their frame size, rate, and notes cannot be edited, and they cannot be deleted.

!!! info "Info"
    Renaming a tag updates it everywhere it appears. Deleting a tag removes the label from sequences; the sequences themselves stay in the library.

!!! info "Info"
    Each tag name can be used once, whatever the capitals — `Client`, `CLIENT` and `client` are the same tag. If you create or rename a tag to a name that already exists, Dream Sequence tells you and lets you choose another name. To change only the capitals of a tag — `client` to `Client` — rename it; the new spelling appears everywhere the tag is used. Dragging a sequence onto a tag always uses the tag's own spelling.

### Aspect Ratio

![](/assets/ds-main-03.png)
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

The middle column shows the sequences for the current sidebar selection.

- Use the search field at the top to narrow the list. Short codes are covered under [Search](#search).
- Press the ↑↓ control for `Sort By`, `Group By`, and `Order` — see also [Sorting](#sorting).
- Click a row to select it. ++cmd++-click adds or removes a row. ++shift++-click selects a range.
- Use ++up++ / ++down++ to move the selection, and ++shift+up++ / ++shift+down++ to extend it. ++cmd+a++ selects every sequence in the current list.
- Right-click a row for `Edit`, `Duplicate`, `Add to Favourites`, or `Delete` — or `Put Back` / `Delete Permanently…` in Recently Deleted. With several rows selected, the menu acts on all of them, for example `Duplicate 3 Sequences`.

!!! info "Info"
    Recently Deleted remembers its own sort order and can sort by Date Deleted.

!!! info "Info"
    Delete moves your sequences to Recently Deleted without asking. Press ++cmd+z++ to put them back. Delete Permanently and Empty always ask first, and they clear undo history.

### Empty States

When the list has nothing to show, **Dream Sequence** explains why — for example no favourites yet, no user sequences, or no search matches.

## Search

Type freely to match name, size, rate, aspect ratio, tags, and notes. Every word you type must match.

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

![](/assets/ds-main-04.png)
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

![](/assets/ds-main-05.png)
/// caption
Sorting
///

Press the ↑↓ control beside the search field to open the sort popover. It uses the same chrome as [Search Help](#search-help) and stays open while you choose.

| Control | Options |
|---|---|
| `Sort By` | Name, Width, Height, Resolution, Rate, Aspect Ratio, Last Edited, Date Created |
| `Group By` | None, Width, Aspect Ratio, Rate, Orientation, Type |
| `Order` | Ascending or Descending |

!!! info "Info"
    Rate sorts by real frames per second, with progressive rates before interlaced. Aspect Ratio uses the display ratio shown in the app.

!!! info "Info"
    Recently Deleted keeps its own Sort / Group / Order settings and can also sort by `Date Deleted`.

## Hide Default Sequences

Choose `View` → `Hide Default Sequences` (++cmd+shift+h++) to hide the built-in library from the list. Your own sequences and Recently Deleted stay available.
