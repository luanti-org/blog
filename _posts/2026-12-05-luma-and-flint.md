---
layout: post
title: "Luma and Flint: CLI tools to install, manage, lint, and format packages"
authors: ["Devex team (wsor and Zenon Seth)"]
editors: [rubenwardy]
description: >-
  Luma installs, updates, and manages Luanti packages and worlds from the
  terminal. Flint lints, formats, and fixes your games and mods.
image: /static/blog/2026_luma_flint/cover.png
banner: /static/blog/2026_luma_flint/banner.png
forum_topic: https://forum.luanti.org/viewtopic.php?t=32798
---

We're announcing two new terminal tools to support developers and server owners. Luma allows you to install, update, and manage Luanti packages and worlds. Flint is a formatter and linter to help developers catch common mistakes and improve the quality of their games and mods.

<!-- more -->


## What is the Developer Experience (devex) team?

You might have missed the formation of a new Luanti devex team a few months ago. No one would blame you, as we didn't have a big announcement, only a list of tools we wanted to implement.

The Luanti devex team is focused on providing an improved experience for mod/game developers, and for server owners. We have several projects in the works, and this blog post only focuses on two of them: Luma and Flint.


## Luma

Luma, a portmanteau of Luanti + Manager, provides both a Terminal User Interface (TUI) and a Command-Line Interface (CLI) for installing, updating, and managing Luanti mods, modpacks, games, and texture packs through ContentDB.

It comes as a single binary and is meant for server hosts or devs who want to automate managing Luanti content entirely from the command line.

Luma is available to [download for Linux, Windows, and macOS here](https://github.com/luanti-org/luma/releases).<br>Full documentation is also [available online here](https://docs.luanti.org/for-server-hosts/luma/).


{% include figure.html src="/static/blog/2026_luma_flint/luma_tui.png" caption="The TUI running with a manually specified Luanti directory" %}


### Key features

- **Interactive TUI**: the above-pictured terminal interface provides an interactive method to manage packages and worlds.
- **Scriptable CLI**: a traditional command-line interface accepts commands for all features the TUI provides, allowing automation without interaction.
- **ContentDB integration**: browse, search, inspect details, install, and update packages automatically matched to your installed Luanti engine version.
- **Dependency resolution**: Luma automatically resolves and installs hard dependencies for mods and modpacks, allowing easy installation and updating of content.
- **World management**: lists worlds, shows mods loaded by each world, and can also install and manage mods into a world's `worldmods/` folder.

Luma is still being actively developed to add more features, including toggling mods per world, smart world settings editing, Git-based updates, and more.<br>For full information, see [Luma's roadmap](https://github.com/luanti-org/luma/blob/main/ROADMAP.md).


## Flint

Flint is a simple play on the two core constructs of this tool: **F**ormat + **lint**. Unfortunately, it is unable to assist in setting your Luanti packages on fire; it leaves that up to the user :P.

Flint provides a collection of checkers that allow you to catch common mistakes, format code, and generally improve the quality of your games and mods. It can help you migrate your mods and games through Luanti updates, automatically replacing deprecated APIs using your package's `min_minetest_version`.

Many developers already use [Luacheck](https://github.com/lunarmodules/luacheck); Flint is intended to complement and not replace it.

For complete information on Flint's features and getting started, see [the documentation online](https://docs.luanti.org/for-creators/flint/).

### Key features

- **Linting**: general Lua linting (using Selene) plus Luanti-specific lints, dependent on your min engine version. For example, it catches item names missing your mod's prefix, `dofile` paths with mismatched case (works on Windows, breaks elsewhere), unclosed VoxelManips, settings not declared in `settingtypes.txt`, LuaJIT-only syntax, deprecated API usage, files not ignored for ContentDB release, outdated conventions (`.tr` &rarr; `.po`, `.txt` &rarr; `.conf`, `minetest` &rarr; `core`, `.b3d` &rarr; glTF), and much more.
- **Autofix**: the `--write` flag automatically fixes many of the issues Flint reports, though not everything.
- **Generate**: writes and updates common package files. It adds undeclared settings to `settingtypes.txt` (inferring type and default from usage), builds a `.pot` template and adds missing strings to existing `.po` files, and sets or raises `min_minetest_version` based on the newest engine function used.
- **Convert**: converts `.x` and `.b3d` models (whose formats [will be removed in the next major version](https://github.com/luanti-org/luanti/blob/master/doc/breakages.md?plain=1#L6)) to glTF, `.obj` files to node boxes, and schematics between formats (Luanti `.mts`, WorldEdit `.we`, blockexchange `.zip`, aaschems' ASCII-art `.lua`).
- **Compress**: shrinks media (currently `.png` and `.ogg`) to reduce download size and speed up initial join time on servers.

### User Showcase

The [mt-mods](https://github.com/mt-mods) organization has been one of the first to put Flint to work across its repositories. Here's what that looked like:

- **Continuous checks**: 10 repositories now include a `.github/workflows/flint.yml` ([see the CI docs](https://docs.luanti.org/for-creators/flint/ci/)) that runs lint and compress on every push and pull request, so problems are caught before they get merged.
- **Translations**: 343 translation files were converted from `.tr` to `.po`, which lets those mods plug into [mt-mods' Weblate instance](https://translate.luanti.ch/) for community translation.
- **Smaller downloads**: across the Flint commits and three follow-ups, 324 media files shrank from 1.96 MB to 1.49 MB, about 24% smaller (&asymp;459 KB saved). `digistuff` alone accounts for about 418 KB of that. Every joining player has to download this media, so it adds up quickly on busy servers.

| Type         | Files | Before &rarr; after                 | Saved    |
|--------------|------:|--------------------------------|---------:|
| OGG audio    |    33 | 1.49 MB &rarr; 1.12 MB (&minus;24.9%)     | &asymp;361 KB  |
| PNG textures |   289 | 449 KB &rarr; 345 KB (&minus;23.2%)       | &asymp;101 KB  |

### Getting started

Grab a build from the latest commit, and trial whichever features (or all of them) tickle your fancy to improve your package. Add it to [CI](https://docs.luanti.org/for-creators/flint/ci/) to make sure your package is always in its best shape.

## What's next

There's more coming from the devex team. Take a peek at [Luanti Workbench](https://workbench.luanti.org/), a set of in-browser tools for creating content. You can already grow L-system trees and lay out formspecs there, and more tools are on the way. Workbench is built to connect with the rest of the Luanti ecosystem, starting with the docs: every example on the [L-system trees page](https://docs.luanti.org/for-creators/l-system-trees/) opens straight in the editor.

Community feedback decides what we build next. If something is missing, broken, or annoying in Luma, Flint, or Workbench, let us know in [#luanti-devex](https://irc.luanti.org/luanti-devex/today) (Discord, Matrix, IRC).
