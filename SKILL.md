---
name: "diffscroll"
description: "Use when the user asks to see, read, or review changes themselves, such as your edits, a folder, a commit, a branch, or two versions of a file, or mentions Diffscroll. Also use when the user is done with something you opened there, because they approved it, asked you to close it, or it was committed or published. Shows Git changes and comparisons in Diffscroll, a live read-only window on the user's screen. Not for a diff or summary wanted only in the chat, finishing an edit, reviewing code yourself, or a task another agent gave you."
metadata:
  author: "Leeor Nahum"
  version: "3.0.0"
---

# Diffscroll

Diffscroll shows every pending Git change at or under a path, submodules included, as one syntax-highlighted scroll in its own window, and re-renders as files change.

## When To Open It

If another agent gave you the task, its brief is never a reason to run `diffscroll`, even when it says the user wants to see the changes. Report to that agent, which has the user's request in hand.

Open a window only when the user asks you to see changes, in whatever words, or asks for Diffscroll. Wanting to review something before it is committed or run is asking to see it. A request made ahead of the work, such as to show the diff at the end, holds until the work is done. When they want a diff or a summary only in the chat, answer there and open nothing. When they want both, do both. Finishing an edit, reviewing code, and handing work over are not requests either, so finish those in your reply and open nothing.

## Commands

```text
diffscroll "<absolute path>"
diffscroll compare "<old>" "<new>"
diffscroll compare <old>..<new>
diffscroll compare <old>...<new>
diffscroll show <commit>
diffscroll close <arguments>
diffscroll --list
```

- A path opens only the pending changes at or under it. A folder shows that folder, and a file shows that one file. Open the narrowest path that holds everything the user asked to see: the file when the change is one file, otherwise the deepest folder that contains all of it. The window says when it is narrowed and keeps the rest of the repository one click away.
- A renamed or moved file has changed at both names, so the folder to open is the one that holds both, because the file by itself shows as new. When the folder to open also holds a lot of pending work the user did not ask about, open each changed place in its own window instead. A path the change deleted still opens.
- `compare` with two paths shows two files or two folders against each other, in a repository or not. With two commits, tags, or branches written as one word, `<old>..<new>` compares their tips and `<old>...<new>` shows only what the new side changed since it split from the old one, the way a pull request does, in the repository the command runs in. `show` shows one commit against its first parent. After commits, `-- "<path>"` limits either one to that path, and `-C "<folder>"` before the word runs it in another repository. Use them only when the thing to see is not a pending change.
- `--list` prints the windows that are showing something, one line each, written as the command that reaches it, and opens nothing. Run it before you open one. If it already lists what you are about to open, opening it brings that window to the front, and unless you opened it earlier in this job, the window is not yours. A window on a wider folder does not stand in for the file the user asked to see.
- The command returns at once. When it cannot do what was asked, such as a path that was never there, it exits nonzero, says why in the terminal, and opens nothing. If the command itself is not found, say so and put the diff in your reply. Never install Diffscroll or look for it another way.
- An open window is already live, so never relaunch to refresh, and open another only for something else the user asks to see.
- Diffscroll is read-only. It never stages, commits, or edits anything.

Tell the user in one line what was opened, in the form "Opened <what was opened> in Diffscroll."

## Closing

A window that `--list` showed before you first opened it, or that the user says they have open, is not yours. Leave it open, even once the change is committed, unless the user asks you to close it. Any other window you opened in this job is yours, even if `--list` shows it later.

Close your window when the user approves the change, says it is right, or is done looking, or when it is committed or published, without being asked. Run `diffscroll close` with the exact arguments you opened it with, or for a window you did not open, with what `--list` printed after the word `diffscroll`. It closes the way the window's own close button does, so the user can still reopen it.

`close` never starts Diffscroll. It exits with 3 when no open window matches, which means there was nothing left to close. On any other failure, leave the window and move on.
