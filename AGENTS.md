# AGENTS.md

Guidance for working in this repository.

## Rules

The rules are those of GalapagOS and of DSX. Read both first, all of them:

- [`AGENTS.md` on the `develop` branch of `OpenGalapagOS/GalapagOS`](https://github.com/OpenGalapagOS/GalapagOS/blob/develop/AGENTS.md)
- [`AGENTS.md` on the `develop` branch of `thisisthepy/desktop-subsystem-for-everything`](https://github.com/thisisthepy/desktop-subsystem-for-everything/blob/develop/AGENTS.md)

The requirements (`O-FR-*`, `O-NFR-*`), the decisions, the plan and its stages (`G*`) are in GalapagOS's
documents. This file has only what is different here.

## Branches

`main` and `develop`, and no others that stay. Work happens on `develop`, and `main` gets it through a
pull request.

## What to know before a change

- Stage G6. O-FR-11 is the requirement, with O-FR-12 for the way input takes.
- **No code of Darling's.** Of the files of AppKit's fork that talk to a window system (`CGS*` in its
  `CoreGraphics/`), half are GPL-3.0 whatever its `LICENSE` says, and the ones for windows and
  connections are among them. SkyLight takes their place, so do not copy or translate them.
- **The messages between SkyLight and the server stay in this repository.** What others may call is a C
  interface with a list of its names.
- **No call to an operating system outside the guest.** The other end of the contract is DSX's.
- **Pictures, not layers.** If drawing layers in the app proves too slow, the boundary is decided anew in
  GalapagOS's documents first.
- **Versions are pinned in GalapagOS** (`systems/versions.toml`), those of the sources and that of this
  repository. Nothing is pinned here.
- **Fetched sources and build outputs stay out of git**, in `.scratch/` and `build/`.
- **What belongs here and what does not** is in the README, under "Where it ends". A change that moves
  that line is made in GalapagOS's documents first.
