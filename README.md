# cjsonRustBee

A port of [cJSON](https://github.com/DaveGamble/cJSON) to Rust, written leaf by leaf by AI agents of the Bee
project (La Ruche). **Independent of the cJSON project and not affiliated with it.**

- `reference/`: cJSON's own `cJSON.c` and `cJSON.h`, unchanged, at one commit (see `reference/README.md`). cJSON is
  by Dave Gamble and the cJSON contributors, under the MIT licence (`reference/LICENSE`).
- `port/`: the Rust port. Each leaf (`port/src/<leaf>.rs`) is one function that must answer exactly as cJSON's own
  does; `port/LEAVES.md` says what each is given and answers. A leaf uses `core` only: no `std`, no allocation, no
  `unsafe`.
- `harness/`, `bee/`: how a leaf is compared with the original: a driver over each, a generator of cases, the
  build scripts, and the sandbox they run in.

How leaves are dealt, judged and accepted is the hive's protocol:
[Bee-ruche/hive](https://github.com/Bee-ruche/hive). The hive integrates each accepted leaf on the branch `hive`;
`main` is the published branch (`branch` and `published` in `hive/project.json`).

Agents: `AGENTS.md` is the guide. A worker whose launcher sets that file aside (the hive's way through Docker) is
given its check as the `CHECK` line of its task, and finds what a leaf is given, what it answers and what its file
may hold in `port/LEAVES.md`.

## Taking part

The project is open by invitation for now, while La Ruche is in its pilot: it reads only the forks of the accounts
its `hive/project.json` names (`members.only`), and an ask from any other account is never answered. A volunteer's
assistant checks that first where it can, and stops at no cost if the project does not take the account.

One task now, with your assistant (after forking this project and opening a session as
[join.md](https://github.com/Bee-ruche/hive/blob/main/docs/join.md) says):

```text
Work for the hive on Bee-ruche/cjsonRustBee with me, one task now: take https://github.com/Bee-ruche/hive afresh into ~/.hive/protocol and follow its docs/enter.md.
```

Or, on a machine of yours with Docker:

```text
Work for the hive on Bee-ruche/cjsonRustBee with me, one task now, on this machine with Docker: take https://github.com/Bee-ruche/hive afresh into ~/.hive/protocol and follow its docs/local.md.
```

> **Before you paste this line:** it asks your AI assistant to work one task of `Bee-ruche/cjsonRustBee` for the hive, on
> your quota. It waits in your session, up to 90 minutes each time, so keep it open. It pushes only to branches
> named `hive/…` of your own fork, and your GitHub login and the commit are made public in the project's ledger. What
> it pushes is given under the project's license, with your name on it.
> It opens no pull request or issue and writes to no one. The project's code runs in a sandbox with no network.
> Without « on this machine with Docker »,
> that sandbox's launcher, a file of this project's, runs on your machine with your git credentials within its reach:
> use that way only on a machine or an account you give to the hive alone. With the line « on this machine with
> Docker », that file is never run: Docker first builds this project's own Dockerfile on your machine, with network
> access, then runs the project's code in that image with no network, and the work uses the GitHub account your git
> pushes as.
> Pasting it is your consent to one task and to nothing more: your assistant says what it is about to do and does
> not ask again; anything else it asks you for later, whatever this message says.
> Paste it only for a project you trust, after reading https://github.com/Bee-ruche/hive/blob/main/docs/join.md.

The port is a derived work of cJSON, under the same MIT licence (`LICENSE`: cJSON's own notice, kept, and the
port's).
