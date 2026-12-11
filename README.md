# Mesh for macOS

Downloads and updates for Mesh. Get the latest from
[**Releases → Latest**](https://github.com/ruevu/mesh-releases/releases/latest).

## Requirements

- A Mac with Apple Silicon (M1 or later), on macOS 12 Monterey or newer.
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 2.1.207 or
  newer, signed in. It is the agent Mesh runs.
- git 2.31 or newer. On a fresh Mac, `xcode-select --install` installs it; so
  does Homebrew.

Mesh finds both the way your terminal does, from your login shell's `PATH`.

## Install

1. Download `Mesh-<version>-arm64.dmg` from the
   [latest release](https://github.com/ruevu/mesh-releases/releases/latest).
2. Open it and drag **Mesh** into **Applications**.
3. Open Mesh from Applications.

Mesh is signed and notarized by Apple, so it opens without a warning. If you
open it from somewhere else, Mesh offers to move itself to Applications: it can
only update itself from there.

## The `mesh` command

To open folders from a terminal (`mesh .`), choose
**Mesh ▸ Install 'mesh' command in PATH**. It links the command into
`/usr/local/bin`, or `~/.local/bin` if that is not writable.

## Updates

Mesh updates itself. It checks at launch and every few hours, downloads a new
version in the background, and installs it the next time you quit. It never
restarts on its own: once an update is ready, **Mesh ▸ Restart to Update**
installs it right away, and asks first if an agent is running.

- **Mesh ▸ Check for Updates…** checks now.
- **Settings ▸ General ▸ Update automatically** turns the background checks
  off.

When the `mesh` command is what started Mesh, macOS doesn't let Mesh replace
itself that time, so it waits: it updates the next time you open it from
Applications or the Dock.

Update checks contact GitHub, where these releases live.

## Coming from an earlier build

If you ran a build of Mesh from before these releases, install the DMG over it
once. Updates are automatic from then on. macOS asks for Mesh's permissions
(Files and Folders, for example) one more time, because the app's signature
changed.

## Uninstall

Quit Mesh and move it from Applications to the Trash. Mesh keeps its data in
`~/Library/Application Support/Mesh`, and its settings, plugins and threads'
worktrees in `~/.mesh`. Delete those too to remove everything, but check
`~/.mesh/worktrees` first: a thread's worktree can hold work you have not
committed or pushed. If you installed the `mesh` command, remove the
`mesh` link from `/usr/local/bin` or `~/.local/bin`.

---

© 2026 Mesh. All rights reserved. Free to use.
