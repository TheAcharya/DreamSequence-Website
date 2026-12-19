---
title: "Settings"
icon: octicons/gear-24
---
# Settings

![General Settings](/assets/ds-general-settings.png)
/// caption
General Settings
///

Open `Dream Sequence` → `Settings…` (++cmd+comma++). **Dream Sequence** Settings has three tabs, each with a `?` help button:

| Tab | What it holds |
|---|---|
| [General](#general) | The rate a new sequence starts with |
| [Database](#database) | CSV import and export, and the library folder |
| [Notifications](#notifications) | The banner after Send |

## General

### Default Rate

Select the rate used when you create a [New Sequence](/user-guide/sequence-detail/#new-sequence).

- `23.98p`
- `24p` <span class="md-badge">Default</span>
- `25p`
- `29.97p`
- `30p`
- `50p`
- `59.94p`
- `60p`
- `90p`
- `100p`
- `120p`

New sequences always start at `1920 × 1080`.

!!! info "Info"
    This list matches Final Cut Pro’s progressive Custom rates. Interlaced rates appear only on certain built-in sequences. Changing the Default Rate does not affect sequences you already have.

## Database

![Database Settings](/assets/ds-database-settings.png)
/// caption
Database Settings
///

Your sequences live in the Dream Sequence library folder, which is also used by the [Workflow Extension](/user-guide/workflow-extension). Built-in sequences ship with the app. The folder holds your own sequences, favourites, tags, and Recently Deleted.

### Import CSV

Press `Import CSV…` to add sequences from a CSV file.

- Columns: `Width`, `Height`, `Rate`, `Tags`, `Notes`, `Favourite` — the first row must name them, in any order
- Width, Height, and Rate are required; the other columns may be left out or empty
- Each valid row becomes a new sequence of yours
- Press ++cmd+z++ once to undo the whole import (see also [Keyboard Shortcuts](/user-guide/keyboard-shortcuts) for what else Undo covers)

For example, this file imports three sequences — one tagged twice and marked as a favourite:

```text title="my-sequences.csv"
Width,Height,Rate,Tags,Notes,Favourite
3840,2160,24p,Client; UHD,Hero plates,Yes
1080,1920,29.97p,Social,,No
2048,858,23.98p,,DCI Scope,
```

| Column | Accepts |
|---|---|
| `Width`, `Height` | Whole numbers, at least `11 × 1` |
| `Rate` | One of the [Default Rate](#default-rate) values — written `24p`, `24`, or `24 fps`; `23.976` is read as `23.98p` |
| `Tags` | Several tags separated by `;` |
| `Favourite` | `Yes` / `No`, `True` / `False`, `Y` / `N`, `1` / `0`, or empty (No) |

!!! info "Info"
    Header names ignore capital letters and accept `Favorite`, `Tag`, `Note`, `FPS`, and `Frame Rate`. Files saved with semicolons or tabs instead of commas (as some European spreadsheets do) are read too, and quoted cells may contain commas or line breaks.

!!! info "Info"
    Import always adds new sequences; it never updates the ones you have. If you import a file you exported from the same library, you get a second copy of each sequence.

!!! info "Info"
    Imports are tagged `Imported yyMMdd-HHmm`. Imports in the same minute share that tag.

!!! info "Info"
    Only the rates listed under Default Rate are accepted — interlaced rates such as `29.97i` are refused. Rows that cannot be read are skipped and listed in the result by their spreadsheet row number (the header is row 1).

!!! info "Info"
    If the file itself cannot be read — for example a missing header or a file larger than 5 MB — nothing is imported.

### Export CSV

Press `Export CSV…` to save your own sequences to a CSV file, in the same columns that Import CSV reads. Built-in sequences and Recently Deleted are left out. Oldest sequences are listed first.

!!! info "Info"
    `Export CSV…` is unavailable until you have at least one sequence of your own.

!!! info "Info"
    The suggested file name follows `Dream Sequence User Sequences Exported-yyyyMMdd-HHmmss.csv` — for example `Dream Sequence User Sequences Exported-20261208-143207.csv`.

### Move sequences to another Mac

1. On the first Mac, press `Export CSV…` and save the file.
2. Copy the file to the other Mac.
3. On the other Mac, press `Import CSV…` and choose it.

Your sequences arrive with their tags, notes, and favourites, plus the `Imported` tag. Favourites and tags you gave to built-in sequences are not part of the CSV.

### Open Preference Folder

Opens the Dream Sequence library folder in Finder, where your library file and logs are kept.

!!! info "Info"
    To keep a full backup, including favourites and tags on built-in sequences, quit **Dream Sequence** and copy this folder somewhere safe.

## Notifications

![Notifications Settings](/assets/ds-notifications-settings.png)
/// caption
Notifications Settings
///

### Allow Notifications

By <span class="md-badge">Default</span>, notifications are on.

When enabled, a macOS banner appears after a successful [Send to Final Cut Pro](/user-guide/send-sequence) from the main app. The [Workflow Extension](/user-guide/workflow-extension) never shows one.

### Open macOS Notification Settings

![macOS Notification Settings](/assets/ds-general-settings-notifications_macOS.png)
/// caption
macOS Notification Settings
///

Select the `Open macOS Notification Settings` button to open macOS Notification Settings. Navigate to **Dream Sequence** to manage notification settings.

!!! info "Info"
    If macOS has blocked notifications, turn them on for **Dream Sequence** in System Settings. **Dream Sequence** appears there after you allow notifications the first time.
