---
title: "Send Sequence"
icon: octicons/paper-airplane-24
---
# Send Sequence

![Send Sequence](/assets/ds-main.png)
/// caption
Send Sequence
///

**Send Sequence** creates empty Custom projects from the selected sequence(s) and opens them in Final Cut Pro.

## Requirements

- Final Cut Pro installed
- One or more sequences selected
- Not currently editing
- Not viewing Recently Deleted

Press **Send Sequence** in the detail footer, or ++option+cmd+s++ from the File menu.

!!! info "Info"
    With several sequences selected, the button reads **Send N Sequences**.

## What You Get

Each selected sequence becomes an empty Custom project inside a new Final Cut Pro event named **Dream Sequence - yyMMdd-HHmmss** (your Mac’s local time).

- Matching width, height, and frame rate
- An empty timeline ready for your media

!!! info "Info"
    Every Send creates a fresh event.

!!! info "Info"
    Built-in DV, Anamorphic, and interlaced formats keep their Final Cut Pro naming where needed.

!!! info "Info"
    Send is powered by [OpenFCPXMLKit](https://github.com/TheAcharya/OpenFCPXMLKit), the open-source engine behind **Dream Sequence**.

## How Send Works

1. **Dream Sequence** prepares the projects for your selection.
2. Final Cut Pro opens them.
3. If [Allow Notifications](/user-guide/settings/#notifications) is on, a macOS banner appears after a successful Send.

!!! info "Info"
    The [Workflow Extension](/user-guide/workflow-extension) uses the same Send action, without a notification banner.

## After Send

For render codec, colour space, or audio settings, select the project in Final Cut Pro and click **Modify** in the Inspector.

!!! info "Info"
    The tip under the detail footer in **Dream Sequence** reminds you of this once a sequence is selected.

!!! warning "Warning"
    If Final Cut Pro is not installed, Send cannot finish. Install Final Cut Pro, then try again.
