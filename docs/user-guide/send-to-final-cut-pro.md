---
title: "Send to Final Cut Pro"
icon: octicons/paper-airplane-24
---
# Send to Final Cut Pro

![Send to Final Cut Pro](/assets/ds-main.png)
/// caption
Send to Final Cut Pro
///

**Send to Final Cut Pro** creates empty Custom projects from the selected sequence(s) and opens them in Final Cut Pro.

## Requirements

- Final Cut Pro installed
- One or more sequences selected
- Not currently editing
- Not viewing Recently Deleted

Press **Send to Final Cut Pro** in the detail footer, or `⌥` `⌘` `S` from the File menu.

!!! info "Info"
    With several sequences selected, the button reads **Send N to Final Cut Pro**.

## What you get

Each selected sequence becomes an empty Custom project inside one Final Cut Pro event named **Dream Sequence**.

- Matching width, height, and frame rate
- An empty timeline ready for your media

!!! info "Info"
    Built-in DV, Anamorphic, and interlaced formats keep their Final Cut Pro naming where needed.

!!! info "Info"
    Send is powered by [OpenFCPXMLKit](https://github.com/TheAcharya/OpenFCPXMLKit), the open-source engine behind **Dream Sequence**.

## How Send works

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
