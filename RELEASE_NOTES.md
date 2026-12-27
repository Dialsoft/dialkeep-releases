# DIALKEEP release notes

> Dial Keep: notes on a wall of colored cards, for The Major BBS v10
>
> By Marc (Dialsoft) and Claude (Anthropic AI). Made to work like Google
> Keep, but not made by Google and not connected to a Google account.

Newest first. Each `## vX.Y.Z` section is shipped in the package as
DIALKEEP\DIALKEEP.RLN.

## v1.0.1 (2026-12-27) Your notes, on the BBS

> The first version: notes that work like Google Keep, in ANSI

The wall
- Notes are cards in columns, pinned ones on top. Arrow keys, letters or
  the mouse move around, and the menu at the left holds Notes, Reminders,
  your labels, Archive and Trash.
- Search finds words as you type them, and also lists, reminders, links,
  shared notes, a label, a person or a color.
- Select several notes and color, label, pin, archive or delete them in
  one step. Undo takes it back.

Notes
- A note opens in a window and saves itself. Bold, italic, underline,
  strikethrough and headings. Undo and redo.
- Lists with checkboxes: checked items move to the bottom, items can be
  indented and moved.
- 12 colors, 9 backgrounds, up to 50 labels.
- Older versions of a note can be looked at and brought back.
- The Trash keeps deleted notes for 7 days.

Together
- Share a note with others on the BBS. If two people have it open, each
  sees what the other types, as it is typed.

Reminders
- Later today, tomorrow, next week, or a date and time of your own, once
  or repeated. It comes as one line wherever you are on the BBS, or when
  you next log on.

From anywhere on the BBS
- /KEEP call Joe tomorrow makes a note without leaving what you do.

Screens
- 256 colors where the terminal has them, 16 everywhere else. Dark and
  light theme, cards or one wide list.
- Callers without ANSI use the same notes with typed commands.

For the sysop
- 23 settings on two setup pages (Settings in Dial Keep, last lines).
  Changes work at once.
- Nobody can read other people's notes with this module, not even the
  sysop. No activation code, no trial period.

Safety
- Everything read from disk is checked. A DIALKEEP.MSG or DIALKEEP.DAT
  that does not fit turns the module off with an audit trail note
  instead of stopping the BBS.
- Hanging up in the middle of a note keeps what was typed.

What Google Keep has and a terminal can't show
- Pictures, drawings and voice notes, previews of web pages, and copying
  a note to Google Docs.
