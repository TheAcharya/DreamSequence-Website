---
title: "Settings"
icon: octicons/gear-24
---
# Settings

![General Settings](/assets/ds-general-settings.png)
/// caption
General Settings
///

**Dream Sequence** Settings has three tabs: **General**, **Database**, and **Notifications**. Each tab includes a `?` help button.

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

New sequences always start at **1920 × 1080**.

!!! info "Info"
    This list matches Final Cut Pro’s progressive Custom rates. Interlaced rates appear only on certain built-in formats.

!!! info "Info"
    Some built-in formats (including interlaced, DV, and Anamorphic) are send-only — they cannot be edited or duplicated.

## Database

![Database Settings](/assets/ds-database-settings.png)
/// caption
Database Settings
///

Your sequences live in the Dream Sequence library folder, which is also used by the [Workflow Extension](/user-guide/workflow-extension). Built-in sequences ship with the app. The folder holds your own sequences, favourites, tags, and Recently Deleted.

### Import CSV…

Import your own sequences from a CSV file.

- Columns: `Width`, `Height`, `Rate`, `Tags`, `Notes`, `Favourite`
- Width, Height, and Rate are required
- Each valid row becomes a new sequence of yours
- Press `⌘` `Z` once to undo the whole import

!!! info "Info"
    Imports are tagged `Imported yyMMdd-HHmm`. Imports in the same minute share that tag.

!!! info "Info"
    Only the rates listed under Default Rate are accepted. Rows that cannot be read are skipped and listed in the result.

!!! info "Info"
    If the file itself cannot be read — for example a missing header or a file larger than 5 MB — nothing is imported.

### Export CSV…

Export every live sequence of yours to a CSV file. Built-in sequences and Recently Deleted are left out. Oldest sequences are listed first.

!!! info "Info"
    The suggested file name follows `Dream Sequence User Sequences Exported-yyyyMMdd-HHmmss.csv`.

### Open Preference Folder

Opens the Dream Sequence library folder in Finder, where your library file and logs are kept.

## Notifications

![Notifications Settings](/assets/ds-notifications-settings.png)
/// caption
Notifications Settings
///

### Allow Notifications

By <span class="md-badge">Default</span>, notifications are on.

When enabled, a macOS banner appears after a successful [Send to Final Cut Pro](/user-guide/send-to-final-cut-pro).

![Notification Settings](/assets/ds-general-settings-notifications.png)
/// caption
Notification Settings
///

### Open macOS Notification Settings

![](/assets/ds-general-settings-notifications_macOS.png)
/// caption
macOS Notification Settings
///

Select **Open macOS Notification Settings** to manage banners for **Dream Sequence** in System Settings.

!!! info "Info"
    If macOS has blocked notifications, turn them on for **Dream Sequence** in System Settings. **Dream Sequence** appears there after you allow notifications the first time.
