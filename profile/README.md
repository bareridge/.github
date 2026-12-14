<p align="center"><img src="assets/banner.png" alt="Bareridge: home of Grove" width="100%"></p>

**Grove** runs many coding agents at once without the mess. Each change gets its own git worktree, branch and agent session. Every agent, ticket and pull request shows on one board, at your terminal or on your phone.

### What Grove does

- 🌱 **One change, one worktree.** Start a ticket (GitHub Issues or Jira) or a quick change. Grove cuts the branch, installs dependencies and opens an agent in its own tab. When the PR merges, it cleans up.
- 🪵 **One board.** Every worktree with its agent's state, its ticket and its PR, live in a terminal UI.
- 🧭 **Epics.** Big work becomes steps that merge into one integration branch, each step with its own agent.
- 🔗 **Linked machines.** A desktop and a small always-on box share one board. New work goes to the machine with room.
- 📱 **Grove Mobile.** An Android app to watch agents, answer them and approve requests from anywhere on your tailnet.
- 🔐 **Secrets, safely.** Type a secret on your phone and it goes sealed straight to the process that asked. Agents never see it in a transcript.

### The pieces

| | |
|---|---|
| **Grove** | The engine: worktrees, tickets, agents, the board and the terminal UI. Linux, macOS and Windows. |
| **Grove Bridge** | A small daemon on each machine. It links machines and serves the phone over your own tailnet. |
| **Grove Mobile** | The Android app, with stable and edge release channels. |

Grove's repositories are private while it is in early development.
