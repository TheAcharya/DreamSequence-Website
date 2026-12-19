---
title: "Send Sequence"
icon: octicons/paper-airplane-24
---
# Send Sequence

![Send Sequence](/assets/ds-main.png)
/// caption
Send Sequence
///

Send creates an empty project for each selected sequence and opens them in Final Cut Pro, ready for your media.

## Requirements

- Final Cut Pro installed
- One or more sequences selected
- Not currently editing
- Not viewing Recently Deleted

Press `Send to Final Cut Pro` in the detail footer, or choose `File` → `Send to Final Cut Pro` (++option+cmd+s++).

!!! info "Info"
    With several sequences selected, the button reads `Send N to Final Cut Pro` — for example `Send 3 to Final Cut Pro`. The projects are created in the order the list shows.

## What You Get

Each selected sequence becomes an empty project inside a new Final Cut Pro event named `Dream Sequence - yyMMdd-HHmmss` (your Mac’s local time) — for example `Dream Sequence - 261208-143207` for a Send at 14:32:07 on 8 December 2026.

```mermaid
flowchart LR
    Pick["Two selected<br/>sequences"] -->|"Send"| Event["New event<br/>Dream Sequence -<br/>261208-143207"]
    Event --> First["Empty project<br/>1920 x 1080 @ 24p"]
    Event --> Second["Empty project<br/>3840 x 2160 @ 25p"]
```

Each project has:

- Matching width, height, and frame rate
- The same picture shape that **Dream Sequence** shows
- An empty timeline ready for your media

!!! info "Info"
    Every Send creates a fresh event, so a later Send never lands on a project you have started editing. Projects are named after the sequence, such as `1920 x 1080 @ 24p`; if the same sequence is sent twice in one go, the second becomes `1920 x 1080 @ 24p (2)`.

### Formats

Most sequences arrive as a Final Cut Pro `Custom` project with square pixels. Sequences that match one of Final Cut Pro’s own broadcast formats arrive as that format, so Final Cut Pro shows them exactly as **Dream Sequence** does:

| Sequence | Arrives in Final Cut Pro as |
|---|---|
| `720 × 480 @ 29.97i` DV, `720 × 486 @ 29.97i` | `NTSC SD`, 4:3, Rec. 601 (NTSC) |
| `720 × 576 @ 25i`, DV or not | `PAL SD`, 4:3, Rec. 601 (PAL) |
| The Anamorphic versions of the above | The same format, 16:9 Anamorphic |
| `1920 × 1080 @ 25i` / `29.97i` | `1080i HD` |
| `1440 × 1080` (HDV) and `1280 × 1080` (DVCPRO HD) | `1080p HD` / `1080i HD` at that resolution, shown 16:9 |
| Everything else | `Custom`, Rec. 709, square pixels |

!!! info "Info"
    The aspect ratio **Dream Sequence** shows is the picture you get in Final Cut Pro — for example `1.33:1` for `720 × 480 @ 29.97i` DV and `1.78:1` for `1440 × 1080`, even though their pixel grids are 1.5:1 and 1.33:1.

!!! info "Info"
    Send is powered by [OpenFCPXMLKit](https://github.com/TheAcharya/OpenFCPXMLKit), the open-source engine behind **Dream Sequence**.

## How Send Works

1. **Dream Sequence** prepares the projects for your selection.
2. Final Cut Pro comes to the front, and opens first if it is not running. It may ask `Which library do you want to import … into?` — choose a library and press `Choose`.
3. If [Allow Notifications](/user-guide/settings/#notifications) is on, a macOS banner appears after a successful Send.

!!! info "Info"
    The [Workflow Extension](/user-guide/workflow-extension) uses the same Send action, without a notification banner.

!!! info "Info"
    If you have both Final Cut Pro and Final Cut Pro Creator Studio installed, Send uses the one you are working in. See also [FAQ › Two editions of Final Cut Pro](/faq/#i-have-two-editions-of-final-cut-pro-which-one-does-send-use).

## After Send

For render codec, colour space, or audio settings, select the project in Final Cut Pro and click `Modify` in the Inspector.

!!! info "Info"
    The tip under the detail footer in **Dream Sequence** reminds you of this once a sequence is selected.

!!! info "Info"
    If Send is unavailable, or a project is not the shape you expected, see [Troubleshooting](/troubleshooting/#send-to-final-cut-pro-is-disabled-or-greyed-out).
