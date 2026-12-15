---
title: "FAQ"
icon: octicons/question-24
---
# Frequently Asked Questions

## What does Dream Sequence do?

**Dream Sequence** manages Final Cut Pro sequence presets on your Mac. You can browse a built-in library, create and organise your own sequences, and [send them to Final Cut Pro](/user-guide/send-sequence) to create empty projects ready for your media.

## Do I need Final Cut Pro installed?

| Task | Needs Final Cut Pro? |
|------|----------------------|
| Browse, search, and sort sequences | No |
| Create, edit, duplicate, tag, and favourite | No |
| Import and export CSV | No |
| Send to Final Cut Pro | Yes |
| Use the Workflow Extension | Yes |

!!! info "Info"
    Without Final Cut Pro, `Send to Final Cut Pro` stays unavailable. The rest of the app continues to work.

## I have two editions of Final Cut Pro. Which one does Send use?

If you have both Final Cut Pro and Final Cut Pro Creator Studio installed, **Dream Sequence** sends to the one you are working in, so there is nothing to set. From the Workflow Extension, Send always goes to the Final Cut Pro you opened it in.

| When you click `Send to Final Cut Pro` in the app | Send opens |
|------|------|
| One edition is open | That edition |
| Both are open | The one you used last |
| Neither is open | Your Mac's default app for Final Cut Pro XML files |
| Neither is open, and the default app is not Final Cut Pro | Final Cut Pro, then Final Cut Pro Creator Studio, then the trial |

To choose which edition opens when neither is running, select any `.fcpxml` file in Finder, choose `File` → `Get Info`, pick the edition under `Open with`, and click `Change All`.

## Which version of Final Cut Pro do I need?

Send needs Final Cut Pro 12.0 or later — the Lifetime / Perpetual version, Creator Studio, or the trial. **Dream Sequence** writes FCPXML 1.14, the format introduced with Final Cut Pro 12.0.

## What does Send create in Final Cut Pro?

Each selected sequence becomes an empty project inside a new Final Cut Pro event named `Dream Sequence - yyMMdd-HHmmss`, with matching width, height, frame rate, and picture shape, and an empty timeline. Every Send creates a fresh event.

Most sequences arrive as Custom projects. NTSC, PAL, 1080i, HDV, and DVCPRO HD sequences arrive as Final Cut Pro’s own format — for example `720 × 576 @ 25i` DV Anamorphic arrives as `PAL SD` → `720x576 DV Anamorphic`. See also [Send Sequence › Formats](/user-guide/send-sequence/#formats).

!!! info "Info"
    Send is powered by [OpenFCPXMLKit](https://github.com/TheAcharya/OpenFCPXMLKit), a free and open-source, experimental FCPXML engine.

See also [Send Sequence](/user-guide/send-sequence).

## Why is the timeline empty after Send?

This is expected behaviour rather than a fault. **Dream Sequence** creates a blank project so you can fill it yourself. There is no starter slate, titles, or media.

For render codec, colour space, or audio settings, select the project in Final Cut Pro and click `Modify` in the Inspector.

## Why can I not edit or delete some sequences?

Built-in sequences ship with the app. You can favourite them and add tags, but you cannot edit their frame size, rate, or notes, and you cannot delete them. To customise one, [duplicate](/user-guide/sequence-detail/#duplicate) it and edit the copy.

!!! info "Info"
    Built-in interlaced, DV, and Anamorphic sequences are send-only, so they cannot be duplicated. To hide every built-in sequence, choose `View` → `Hide Default Sequences`.

## Can I get a built-in sequence at another frame rate?

Yes. Most built-in sequences are 24p. Select one, press ++cmd+d++ to duplicate it, then ++cmd+e++ to edit the copy and choose another [rate](/user-guide/sequence-detail/#rate).

If you often work at another rate, set it as the [Default Rate](/user-guide/settings/#default-rate) for new sequences.

## Can I rename a sequence?

No. A sequence is named after its width, height, and rate, such as `1920 × 1080 @ 24p`, so the name always matches what Send creates. Use [notes](/user-guide/sequence-detail/#notes) and [tags](/user-guide/sequence-detail/#tags) to say what it is for. Once sent, you can rename the project in Final Cut Pro.

## Can I create an interlaced sequence?

No. New sequences are progressive, like Final Cut Pro’s own Custom projects. Use the built-in `25i` and `29.97i` sequences instead; search `rt:i` to list them.

## Why does a sequence show a different aspect ratio from its width and height?

Some broadcast formats use non-square pixels, so the picture is a different shape from the pixel grid. **Dream Sequence** shows the picture you get in Final Cut Pro: `720 × 480 @ 29.97i` DV shows `1.33:1` (4:3), Anamorphic formats and HDV `1440 × 1080` show `1.78:1` (16:9). Every other sequence uses square pixels, so its ratio is simply width ÷ height.

## What is the purpose of Import CSV and Export CSV?

[Import CSV](/user-guide/settings/#import-csv) and [Export CSV](/user-guide/settings/#export-csv) move your sequences between **Dream Sequence** and a spreadsheet or another Mac.

!!! info "Info"
    Built-in sequences and Recently Deleted are never included in an export. Import always adds new sequences, tagged `Imported yyMMdd-HHmm`; it does not update the ones you have.

## How do I back up my sequences?

Open `Settings` → `Database` and choose either way:

- `Export CSV…` saves your own sequences, with their tags, notes, and favourites.
- `Open Preference Folder` shows the library folder. Quit **Dream Sequence** and copy the folder to keep everything, including favourites and tags on built-in sequences.

See also [Settings › Database](/user-guide/settings/#database).

## Is the exported CSV compatible with spreadsheet applications like Apple Numbers?

Yes. The exported `.csv` file follows a standard comma-separated format, so it opens directly in Apple's [Numbers](https://www.apple.com/iwork/index.html), Microsoft Excel, Google Sheets, and other spreadsheet applications that support `.csv` files, without requiring any conversion.

## Does Dream Sequence include a Workflow Extension?

Yes. **Dream Sequence** includes a Final Cut Pro Workflow Extension for browsing `All Sequences`, `Favourites`, and `User`, then sending selections to Final Cut Pro.

!!! info "Info"
    Create, Edit, Delete, and CSV import / export stay in the main app. Press `Refresh` in the extension after you change the library.

See also [Workflow Extension](/user-guide/workflow-extension).

## What is the ShotOnWhat link?

When a sequence’s aspect ratio is close to a known cinema format, the detail view can show a ShotOnWhat link. It opens films that use a similar aspect ratio in your browser.

!!! info "Info"
    **Dream Sequence** keeps a local catalogue and does not contact ShotOnWhat. Portrait frames do not show a link. See also [Disclaimers](/disclaimers/#shotonwhat) and [Privacy Policy](/privacy/#shotonwhat).

## Is there a trial version of Dream Sequence?

There is currently no dedicated trial version of **Dream Sequence**. You can browse, create, and organise sequences without Final Cut Pro installed.

## I do not wish to purchase Dream Sequence.

That is entirely understandable. You can always create Custom projects directly in Final Cut Pro without **Dream Sequence**.

## I have purchased Dream Sequence and am not satisfied with it. Can I request a refund?

Apple provides a mechanism for requesting refunds on App Store purchases. Please refer to the steps outlined on Apple's official support [pages](https://support.apple.com/en-us/118223) to submit your request.

## Does Dream Sequence support Intel-based Macs?

No. **Dream Sequence** is built and optimised exclusively for Apple silicon.

## Why is Dream Sequence only available on the latest macOS versions?

**Dream Sequence** requires macOS 26.0 or later, owing to Apple's policy of restricting new software features and frameworks to their most recent operating system releases. Whilst these features may technically function on older systems, Apple provides no official support for such compatibility, which presents considerable challenges for developers who must then choose between implementing extensive workarounds or confining support to older OS versions.

As an independent developer, we have elected to support the current major release of macOS, so as to avoid the complexities and time-consuming nature of such workarounds. This is a matter of practicality and efficiency, and is in no way a reflection of any lack of effort or dedication on our part.

## Were AI and LLMs used in the development of Dream Sequence?

Yes, though the extent varied across different parts of the application. The Send path relies on [OpenFCPXMLKit](https://github.com/TheAcharya/OpenFCPXMLKit), which was developed with substantial assistance from various large language models. The rest of the application was also developed with AI and LLM tools used alongside conventional review and testing.

In short, AI played a meaningful role throughout the development process. All changes are reviewed and tested before release.
