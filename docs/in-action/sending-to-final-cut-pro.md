---
title: "Sending to Final Cut Pro"
icon: octicons/video-24
social:
  cards_layout: branded-image
  cards_layout_options:
    background_image: docs/assets/content-banner-ds-fcp.png
---
# Sending to Final Cut Pro

![](/assets/content-banner-ds-fcp.png)
/// caption
///

## Before You Send

![Send Sequence](/assets/ds-main.png)
/// caption
Send Sequence
///

1. Install [Final Cut Pro](https://www.apple.com/final-cut-pro/).
2. Open **Dream Sequence** and browse the [main window](/user-guide/main-window).
3. If the size or rate you need is not there, create a [new sequence](/user-guide/sequence-detail/#new-sequence).

!!! info "Info"
    You can browse and organise sequences without Final Cut Pro. Only Send needs it.

## Dream Sequence to Final Cut Pro

<video
  class="docs-videojs"
  controls
  playsinline
  preload="auto"
  width="1920"
>
  <source src="/assets/ds-in-action-send-to-fcp.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

<br>

For example, to send a 4K Scope sequence:

1. Select `All Sequences` in the sidebar.
2. In the search field, type `tg:DCI ar:2.39` to list the DCI Scope sequences.
3. Click `4096 × 1716 @ 24p` in the list. The detail column shows its `2.39:1` picture shape and safe areas.
4. Press `Send to Final Cut Pro`, or ++option+cmd+s++.
5. If Final Cut Pro asks which library to import into, choose one and press `Choose`.

Final Cut Pro adds a new event with one empty project:

| In Final Cut Pro | Name |
|---|---|
| Event | `Dream Sequence - 261208-143207` (the date and time of the Send) |
| Project | `4096 x 1716 @ 24p` |

!!! info "Info"
    If [Allow Notifications](/user-guide/settings/#notifications) is on, a macOS banner appears after a successful Send.

## More Examples

### Set up every delivery at once

For a film that needs Scope and Flat versions, plus a vertical trailer for social media:

| Version | Sequence | Aspect ratio |
|---|---|---|
| DCI Scope | `4096 × 1716 @ 24p` | `2.39:1` |
| DCI Flat | `3996 × 2160 @ 24p` | `1.85:1` |
| Vertical | `1080 × 1920 @ 24p` | `0.56:1` |

1. Search `tg:DCI tg:4K` and click `4096 × 1716 @ 24p`.
2. ++cmd++-click `3996 × 2160 @ 24p` to add it.
3. Search `tg:Social` and ++cmd++-click `1080 × 1920 @ 24p`. The first two stay selected, even though the list no longer shows them.
4. Check that the button reads `Send 3 to Final Cut Pro`, then press it.

All three empty projects arrive together in one new event.

### Use a built-in size at another rate

Most built-in sequences are 24p. To work at 25p, for example, make a copy:

1. Select `2048 × 858 @ 24p` (2K Scope) and press ++cmd+d++ to duplicate it. The copy is selected for you.
2. Press `Edit` (++cmd+e++) and set Rate to `25p`.
3. Press `Save` (++cmd+s++). The title changes to `2048 × 858 @ 25p`.
4. Press `Send to Final Cut Pro`.

The copy stays under `User` in the sidebar for next time.

### Send a size of your own

1. Press `New Sequence` (++cmd+n++).
2. Enter the width and height, such as `3840` and `1080` for a wide LED screen, and choose a rate.
3. Press `Add tag` and add the client or show, so that you can find it again.
4. Press `Save` (++cmd+s++), then `Send to Final Cut Pro`.

### Keep a set for each show

1. Press `+` beside Tags in the sidebar and name the tag after the show.
2. Drag each sequence the show uses onto the tag.
3. When a new episode starts, select the tag, click a sequence, press ++cmd+a++, and Send.

## After Send

1. In Final Cut Pro, open the new project in the `Dream Sequence - yyMMdd-HHmmss` event.
2. For render codec, colour space, or audio settings, select the project and click `Modify` in the Inspector.
3. Add your media and start editing.

!!! info "Info"
    Every Send creates a fresh event, so it never touches a project you have started. You can rename the event and projects in Final Cut Pro, or move the projects to another event.

!!! info "Info"
    Most projects arrive as Custom. NTSC, PAL, 1080i, HDV, and DVCPRO HD sequences arrive as Final Cut Pro’s own format — see also [Send Sequence › Formats](/user-guide/send-sequence/#formats).

## Afterthoughts

Send is meant to be a short path from a chosen preset to a blank project. The sequence library holds the formats you care about; Final Cut Pro holds the edit. Once the empty project is open, the rest of the work — media, structure, delivery — stays where it belongs.
