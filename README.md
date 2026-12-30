# WindowServer

**The window server of GalapagOS, and the library that talks to it.**

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

**English** · [한국어](docs/locales/README_ko.md)

> WindowServer is part of GalapagOS, an independent implementation. It is not affiliated with, endorsed
> by or sponsored by Apple Inc. See [Trademarks](#trademarks).

## What it is

The window server knows every window: whose it is, where it is, how large, and what is in front of what. It
takes the finished picture of each window and hands it to
[DSX](https://github.com/thisisthepy/desktop-subsystem-for-everything), which shows one window of the guest as one window of the
computer. Clicks and keys come back the same way.

[GalapagOS](https://github.com/OpenGalapagOS/GalapagOS) is where the parts are put together and the
version of each is pinned.

## Status

Nothing is written yet. It is written together with the drawing and AppKit, after Foundation and Indium, the part that drives the GPU.

## What it holds

| Part | What it does |
|---|---|
| `WindowServer` | the server: the list of windows, their places, their order, and who gets which click and key |
| SkyLight | the library through which the frameworks talk to the server |
| IOSurface | the memory a window's picture is in. The app, the GPU, the server and DSX all look at the same one, so it is not copied |
| The contract with DSX | what is said about a window and its picture on the way out, and about input on the way in |

## What it starts from

| Part | Source |
|---|---|
| All of it | written here. There is no published source of it, and no other project gives the same interface under a licence that fits. Darling's is under the GPL-3.0: it is read only to understand the structure, and no code comes from it |

## Where it ends

- **AppKit is a repository of its own.** It is a fork that keeps taking in its upstream, and this is new code. UIKit and the desktop need the window server too, without AppKit. The two are made to fit each other and are installed together.
- **Everything about windows is behind SkyLight.** AppKit calls it, and so do CoreGraphics's public functions about windows, displays and events. The messages between SkyLight and the server are private to this repository.
- **The server takes pictures, not layers.** An app draws its layers itself, with QuartzCore, and hands over the finished picture.
- **The desktop has a contract of its own:** the windows with their names, icons and order, and to bring forward, close and minimize them.

## Contributing

Work happens on the `develop` branch, and `main` gets it through a pull request. Open a pull request
against `develop`, with one logical change per commit and a test for every behaviour change.

## License

[Apache-2.0](LICENSE) for what is written here.

## Trademarks

Apple and macOS are trademarks of Apple Inc., registered in the U.S. and other countries.
They are used here only to say what WindowServer is compatible with.
