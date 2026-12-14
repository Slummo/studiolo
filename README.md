# Studiolo

An Obsidian plugin that turns each daily note into a work page: a timer, a To do / Doing / Done
board split by category, and notes. Whatever you left unfinished on earlier days shows up on today's
page until you deal with it. Everything is plain Markdown inside the note.

Install it from Settings > Community plugins > Browse, searching for "Studiolo". Today's page opens
in a `Journal` folder. You don't need the core Daily notes plugin; if it opens a daily note on
startup, turn that off.

## What to know

- **Catch up** lists the notes you left under "Notes for next days" on earlier pages, then the tasks
  still open there, oldest first. Tick several to move, finish, archive or dismiss them together.
  Click the title to fold it into a line of counts; it stays folded across restarts.
- **Moved tasks keep their date**, written as `(since 2026-10-14)`, so the age badge keeps counting.
  A task lands in the category of the same name on today's board, if there is one.
- **Subtasks**: "Add subtask..." in a card's menu, or indent a checkbox under a task by hand.
- **Pasting several lines** into any "Add" box creates one task per line, in that lane. List markers
  and checkboxes are dropped; indented lines become subtasks.
- **Copying**: the copy icon on a card copies its text; the category menu copies all its tasks as a
  checklist.
- **Long lanes fold** after 5 cards (change it in settings, 0 turns it off).
- **Note sections** (brainstorm, notes for today, end of day, notes for next days, or your own) are
  added from the page only when you want them. Settings can hide the buttons you never use, as well
  as the timer, the day navigation and either catch up list.
- **Timer**: one for the whole vault, it survives switching pages and restarts. Bind "Start / pause
  timer" to a hotkey.
- On a phone, every drag and drop move is also in the card's menu.

## Storage

A page is a file like `Journal/2026-10-19.md`. The board is the content of a code block:

````markdown
```studiolo-board
## Work
- [ ] Fix login bug
  - [x] Reproduce it
- [/] Write report
- [x] Standup
- [-] Something archived

## Study
- [ ] Chapter 3 (since 2026-10-16)
```
````

`[ ]` to do, `[/]` doing, `[x]` done, `[-]` archived, `[>]` moved to a later day. You can edit the
block by hand, and any script or bot can append `- [ ] task` under a heading. Other lines in the
block are kept. Note sections are callouts such as `> [!studiolo-next] Notes for next days`; a plain
`## Notes for next days` heading works too.

For a custom template, set its path in settings, use `{{date}}` and `{{title}}`, and keep the code
blocks `studiolo-nav`, `studiolo-timer`, `studiolo-catchup`, `studiolo-board` and `studiolo-notes`.
A freshly created page is a good starting point.

## Sync

If two devices create today's page before syncing, you get a conflict copy. Turn off "Create the
page automatically every day" on all devices but one. With git, ignore `.obsidian/workspace*.json`.

## Development

`npm test` builds `main.js` and `styles.css` from `src/` and runs the tests.
`node test/make-vault.js <folder>` builds a test vault with a few earlier days filled in.
Pushing a tag such as `1.1.0` (no `v`, matching `manifest.json`, `package.json` and
`versions.json`) runs the tests and publishes the release.
