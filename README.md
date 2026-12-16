# Sandcastle

Sandcastle is a desktop app for running coding agents in separate Git worktrees, each with its own terminals.

![Two worktrees in Sandcastle: Claude runs on feat/search while tests run on fix/keyboard-shortcuts.](docs/images/worktrees.png)

- Work on several branches at once without stashing changes.
- Split a terminal into panes to keep an agent, a shell, and test output side by side.
- Run a setup script whenever you create a worktree, for example to install dependencies.
- See each branch’s pull request status in the sidebar with the [GitHub CLI](https://cli.github.com/).

**Status:** Development has been on hold since June 2026.

## Run from source

Install Git, Node.js 22 or newer, [pnpm](https://pnpm.io/installation) 10.33.0, and [Bun](https://bun.sh/). On macOS and Linux, you’ll also need `make` and a C compiler for the terminal helper.

```sh
git clone https://github.com/andresmarpz/sandcastle.git
cd sandcastle
pnpm install --frozen-lockfile
apps/desktop/scripts/build-abduco.sh  # macOS and Linux only
pnpm dev
```

`pnpm dev` starts the Electron app and the local Bun server. Add a Git repository, create a workspace, then run your usual agent command in the terminal.

[Desktop downloads](https://github.com/andresmarpz/sandcastle/releases/latest) are also available. The installers only include the client. To run the server separately, check out the matching release tag, install dependencies, and run `pnpm --filter @sandcastle/server start`.
