---
name: "diffscroll"
description: "Use when an edit is finished and not being committed, when the user asks to see or review changes, when handing work over for review, or when work shown in Diffscroll is approved or published. Opens pending Git changes in Diffscroll, a live read-only diff viewer, so the user reads a change on screen instead of in a terminal, and closes that window once the change is approved or published."
metadata:
  author: "Leeor Nahum"
  version: "2.1.0"
---

# Diffscroll

Diffscroll shows every pending Git change at or under a path, submodules included, as one syntax-highlighted scroll in its own window, and re-renders as files change. Open it once when a change is ready for a human, then keep working.

The `diffscroll` command is on PATH wherever Diffscroll is installed. That is the whole test: if the command resolves, use it. If it does not, finish the task as if this skill had not loaded, and say nothing about Diffscroll. Never install it, suggest installing it, or look for the application any other way.

```text
diffscroll "<absolute path>"
diffscroll compare "<old>" "<new>"
diffscroll compare <old>..<new>
diffscroll compare <old>...<new>
diffscroll show <commit>
diffscroll close <arguments>
diffscroll --list
```

- A path opens only the pending changes at or under it. A folder shows that folder, and a file shows that one file. Open the narrowest path that holds everything under review: the file when the change is one file, otherwise the deepest folder that contains all of it. The window says when it is narrowed and keeps the rest of the repository one click away.
- A renamed or moved file is under review at both names, so the folder to open is the one that holds both, because the file by itself shows as new. When the folder to open also holds a lot of pending work that is not under review, open each changed place in its own window instead. A path the change deleted still opens.
- `compare` with two paths shows two files or two folders against each other, in a repository or not. With two commits, tags, or branches written as one word, `<old>..<new>` compares their tips and `<old>...<new>` shows only what the new side changed since it split from the old one, the way a pull request does, in the repository the command runs in. `show` shows one commit against its first parent. After commits, `-- "<path>"` limits either one to that path, and `-C "<folder>"` before the word runs it in another repository. Use them only when the thing to review is not a pending change.
- `--list` prints the windows that are showing something, one line each, written as the command that reaches it, and opens nothing. Run it before opening when you do not know what is already open and the answer would change what you open. A window on the same path is already live, and a window on a wider folder does not stand in for the file under review.
- The command returns at once. When it cannot do what was asked, such as a path that was never there, it exits nonzero, says why in the terminal, and opens nothing.
- Once the user approves the change, or the work is committed or published, close the window you opened for it with `diffscroll close` and the exact arguments you opened it with. A line `--list` printed works without its first word. It closes the way the window's own close button does, so the user can still reopen it. Close only windows you opened, never one the user or another session opened. It never starts Diffscroll, and it exits with 3 when no open window matches, which means there was nothing left to close. On any other failure, leave the window and move on.
- An open window is already live, so never relaunch to refresh, and open another only for something else to review. A launch for something that already has a window brings that window to the front instead of opening a second.
- Only the session that hands work to the user opens it. A subagent or worker reports its changes to its caller instead, because the caller decides what the user reviews.
- Diffscroll is read-only. It never stages, commits, or edits anything.

Tell the user in one line what was opened, in the form "Opened <what was opened> in Diffscroll."
