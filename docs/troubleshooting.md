---
title: "Troubleshooting"
icon: octicons/tools-24
---
# Troubleshooting

Below, you will find a comprehensive list of common issues users may encounter, accompanied by solutions to resolve them.

If you are still stuck after following these steps, open the logs (`Help` → `Open Logs`) and retain the log files from the Logs folder when seeking further help.

## How to access the logs in Dream Sequence?

To access the logs for **Dream Sequence**, navigate to the `Help` menu and select `Open Logs`.

This opens the Logs folder in Finder. Application activity is written to `dreamsequence_log.txt`. When Send prepares projects for Final Cut Pro, **Dream Sequence** may also write `openfcpxmlkit_log.txt` in the same folder.

!!! info "Info"
    Both files live in the Dream Sequence library folder. Share them only if you are comfortable doing so when requesting support — they may include sequence names from your machine.

See also [Open Preference Folder](/user-guide/settings/#open-preference-folder).

## Send Failed — Final Cut Pro is not installed

**Send Sequence** needs Final Cut Pro on this Mac. If it is missing, **Dream Sequence** shows **Send Failed** with the message `Final Cut Pro is not installed.`

Install Final Cut Pro (Lifetime / Perpetual, Creator Studio, or Trial), launch it once if prompted, then try Send again.

!!! info "Info"
    You can still browse, create, and edit sequences without Final Cut Pro. Only Send stays unavailable.

See also [Send Sequence](/user-guide/send-sequence).

## Send Sequence is disabled or greyed out

Send stays disabled when:

- Final Cut Pro is not installed
- Nothing is selected
- You are editing a sequence
- You are viewing **Recently Deleted**

Select one or more sequences in a live list, finish or cancel any edit, and confirm Final Cut Pro is installed. Then press **Send Sequence** or ++option+cmd+s++.

!!! info "Info"
    With several sequences selected, the button reads **Send N Sequences**.

## Invalid Frame Size when saving

Save is refused when width or height is empty, or below Final Cut Pro’s smallest Custom frame of **11 × 1**. An **Invalid Frame Size** alert appears and you stay in edit mode.

Enter a valid width and height, then press **Save**, ++cmd+s++, or ++cmd+enter++.

!!! info "Info"
    Clearing a dimension field leaves it empty. Empty fields cannot be saved.

See also [Edit](/user-guide/sequence-detail/#edit).

## Discard Changes? appears when I leave an edit

If you leave an edit with unsaved changes — Cancel, clicking another row, Edit on another row, or Duplicate — **Dream Sequence** asks **Discard Changes?**

- **Discard** cancels the edit and continues with the action you started
- **Keep Editing** returns you to the draft

!!! info "Info"
    Clicking the row you are already editing does not ask to discard.

## I cannot edit or delete a built-in sequence

Built-in sequences ship with the app. You can favourite them and add tags, but you cannot edit their frame size, rate, or notes, and you cannot delete them.

To customise a frame size, [Duplicate](/user-guide/sequence-detail/#duplicate) a sequence that allows it, then edit the copy — or press **New Sequence**.

!!! info "Info"
    Some built-in formats (interlaced, DV, or Anamorphic) are send-only. Duplicate is unavailable for those rows.

## Duplicate skips some sequences

When several sequences are selected, Duplicate copies only those that allow it. Locked built-in formats are skipped.

Select a progressive Custom-style sequence, or create a new one with **New Sequence**.

## Couldn’t Import CSV / rows were skipped

Settings › Database › **Import CSV** reports the outcome in an alert.

- File problems (missing header, unreadable text, file larger than 5 MB, and similar) import nothing
- Individual rows that fail validation are skipped and listed in the result
- The first few skipped rows appear in the alert; the full list is written to the log

Check that Width, Height, and Rate are present, that sizes are at least **11 × 1**, and that Rate is one of the rates listed under [Default Rate](/user-guide/settings/#general).

!!! info "Info"
    Valid rows become new sequences tagged `Imported yyMMdd-HHmm`. Press ++cmd+z++ once to undo the whole import.

See also [Import CSV](/user-guide/settings/#import-csv).

## Couldn’t Export CSV / Export is disabled

**Export CSV** is disabled when you have no live user sequences to export. Built-in sequences and Recently Deleted are never included.

Create or import at least one sequence of your own, then try again.

!!! info "Info"
    If export fails after you choose a location, read the alert message and open the logs (`Help` → `Open Logs`) if you need more detail.

See also [Export CSV](/user-guide/settings/#export-csv).

## An Error alert appears when the library loads or saves

If the library cannot be read or written, **Dream Sequence** shows an **Error** alert with the message from the failure.

1. Press **OK** on the alert.
2. Open [Settings › Database](/user-guide/settings/#database) → **Open Preference Folder** and confirm the library folder is reachable.
3. Open the logs (`Help` → `Open Logs`) and keep `dreamsequence_log.txt` if you contact support.

!!! info "Info"
    Built-in sequences still load from the app. Your own sequences live in the Dream Sequence library folder shared with the Workflow Extension.

## The Workflow Extension list is empty or out of date

The extension is a read-only browser of the same library as the main app.

1. Create, edit, or favourite sequences in **Dream Sequence**.
2. In the extension, press **Refresh**.
3. Check the tab — **All Sequences**, **Favourites**, or **User**.

!!! info "Info"
    Favourites and User only show sequences that already exist in the shared library. Star or create them in the main app first.

See also [Workflow Extension](/user-guide/workflow-extension).

## Dream Sequence does not appear in Final Cut Pro Workflow Extensions

1. Confirm **Dream Sequence** is installed in `/Applications`.
2. Quit and reopen Final Cut Pro.
3. Open Workflow Extensions again and look for **Dream Sequence**.

!!! info "Info"
    The Workflow Extension is embedded inside the app. Reinstalling **Dream Sequence** from the Mac App Store refreshes it.

## Notifications do not appear after Send

1. Open Settings › [Notifications](/user-guide/settings/#notifications) and confirm **Allow Notifications** is on.
2. Press **Open macOS Notification Settings** and allow banners for **Dream Sequence**.
3. Send again from the main app.

!!! info "Info"
    The [Workflow Extension](/user-guide/workflow-extension) never shows a notification banner after Send. That is expected.

!!! info "Info"
    **Dream Sequence** only appears in macOS Notification Settings after the first authorisation prompt.

## Search returns no results

Every word in the search field must match. Short codes only search one field.

- Clear the field and try a simpler query, such as `1920` or `24p`
- Check the sidebar selection — Favourites, User, or a tag may hide what you expect
- Review the short-code examples under [Search](/user-guide/main-window/#search)

!!! info "Info"
    Prefix a word or code with `-` to exclude matches. An exclude-only query can leave the list empty.

## Favourites is empty

Favourites only lists sequences you have starred. Select a sequence and press ++cmd+f++, or use the star in the list / detail.

!!! info "Info"
    Built-in and user sequences can both be favourited.

## I cannot find built-in sequences

If **View › Hide Default Sequences** (++cmd+shift+h++) is on, built-in sequences are hidden from live lists.

Turn **Hide Default Sequences** off, or switch the sidebar to **All Sequences**.

## Recently Deleted does not show a sequence I deleted

Delete moves only **your** sequences to Recently Deleted. Built-in sequences cannot be deleted.

If you emptied Recently Deleted or used **Delete Permanently…**, those sequences cannot be restored.

!!! info "Info"
    In a live list, Delete (++cmd+backspace++) asks for no confirmation. Press ++cmd+z++ immediately to put the sequences back.

See also [Recently Deleted](/user-guide/sequence-detail/#recently-deleted).

## ++cmd+z++ does not undo what I expected

++cmd+z++ undoes the last library change. That includes New Sequence (after Save), Edit, Duplicate, Favourite, Delete, Put Back, tag changes, and Import CSV. ++cmd+shift+z++ redoes.

- After Delete, Undo puts the sequences back
- After Import CSV, Undo removes that import
- Abandoning an unsaved [New Sequence](/user-guide/sequence-detail/#new-sequence) draft leaves nothing to undo
- **Delete Permanently…** and **Empty** clear undo history

Discarding unsaved edits with Cancel / **Discard Changes?** does not use ++cmd+z++. That only throws away the in-progress edit.

!!! info "Info"
    ++cmd+backspace++ is disabled while the search field is focused, so the keystroke keeps its text meaning in the field.

## I saw a Library Couldn’t Be Read / Some Sequences Couldn’t Be Read alert

**Dream Sequence** keeps a copy of your library file in the preference folder when it cannot fully read the file (for example after data from a newer version).

1. Read the alert message.
2. Open [Settings › Database](/user-guide/settings/#database) and press **Open Preference Folder** to find the `database-backup-…` copy.
3. If the library stayed empty or some sequences are missing, restore from that backup only if you know you need it, or contact [support](https://tech.theacharya.co).

!!! info "Info"
    The same alert is shown once for a given set of unreadable data. A successful backup is never overwritten; later backups get `-2`, `-3`, and so on in the same second.

## My selection disappeared after changing sidebar or search

Changing sidebar, search, or Hide Default Sequences keeps selections that are still in the library. Rows hidden by the current filter are dropped from the selection.

Select the sequences again in the list you are viewing.

!!! info "Info"
    Send and Edit use the current selection. If the detail pane looks empty, check that at least one visible row is selected.
