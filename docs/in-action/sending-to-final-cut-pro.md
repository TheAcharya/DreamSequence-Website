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

![](/assets/ds-main.png)
/// caption
Send Sequence
///

1. Install [Final Cut Pro](https://www.apple.com/final-cut-pro/).
2. Open **Dream Sequence** and browse the [main window](/user-guide/main-window).
3. Optionally create or edit a [user sequence](/user-guide/sequence-detail/#new-sequence) if you need a custom frame size or rate.
4. Select one or more sequences. Stay out of [Recently Deleted](/user-guide/sequence-detail/#recently-deleted).

!!! info "Info"
    You can browse and organise sequences without Final Cut Pro. Send needs Final Cut Pro installed.

## Main App to Final Cut Pro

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

1. With your sequences selected, press **Send to Final Cut Pro** in the detail footer, or ++option+cmd+s++.
2. **Dream Sequence** prepares an empty project for each sequence.
3. If Final Cut Pro asks which library to import into, choose one and press **Choose**.
4. Final Cut Pro opens the projects inside a new event named **Dream Sequence - yyMMdd-HHmmss**.
5. If [Allow Notifications](/user-guide/settings/#notifications) is on, a macOS banner appears after a successful Send.

!!! info "Info"
    With several sequences selected, the button reads **Send N to Final Cut Pro**.

!!! info "Info"
    Each project matches the sequence’s width, height, frame rate, and picture shape, with an empty timeline ready for your media. Most arrive as Custom projects; NTSC, PAL, 1080i, HDV, and DVCPRO HD sequences arrive as Final Cut Pro’s own format — see also [Send Sequence › Formats](/user-guide/send-sequence/#formats). Every Send creates a fresh event.

## After Send

1. In Final Cut Pro, open the new project in that **Dream Sequence - yyMMdd-HHmmss** event.
2. For render codec, colour space, or audio settings, select the project and click **Modify** in the Inspector.
3. Add your media and start editing.

!!! info "Info"
    See also [Send Sequence](/user-guide/send-sequence) for requirements and what Send creates.

## Afterthoughts

Send is meant to be a short path from a chosen preset to a blank project. The sequence library holds the formats you care about; Final Cut Pro holds the edit. Once the empty project is open, the rest of the work — media, structure, delivery — stays where it belongs.
