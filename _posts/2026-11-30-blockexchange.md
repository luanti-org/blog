---
layout: post
title: "Blockexchange: 3D Viewer, Edit Online and Live Sync"
authors: [BuckarooBanzai]
description: >-
  The blockexchange schematic library gets an in-browser 3D viewer, an "Edit
  Online" mode that runs Luanti right in your browser, and near-realtime
  synchronization of builds between worlds.
image: /static/blog/2026_blockexchange/cover.webp
image_credit: "clock-tower by SaKeL, rendered in the blockexchange 3D viewer"
tags:
  - blog
---

[Blockexchange](https://bx.luanti.ch) is a free schematic library for Luanti.
You save a build on one server and place it on any other with a single chat
command. The last few months brought three big additions: a 3D viewer in the
browser, an "Edit Online" mode that runs a full Luanti client in your browser,
and a rewritten in-game sync that keeps a build up to date across worlds in
near realtime.

<!-- more -->

{% include figure.html src="/static/blog/2026_blockexchange/website.webp" caption="The blockexchange website at bx.luanti.ch" %}

## What is blockexchange?

Blockexchange has two parts: the
[blockexchange mod](https://content.luanti.org/packages/BuckarooBanzay/blockexchange/)
and the [blockexchange server](https://github.com/blockexchange/blockexchange_server).
The mod uploads and downloads builds of nearly any size. The server stores them,
lets you browse and search them, and handles accounts, collections, tags and
licenses. The public instance at [bx.luanti.ch](https://bx.luanti.ch) currently
hosts more than 450 schematics from over 100 builders. You can also self-host
the server.

To get started, install the mod from ContentDB, add it to `secure.http_mods`,
mark an area with `/bx_pos1` and `/bx_pos2`, and save it with `/bx_save`.
Loading a build from the site works the same way, with `/bx_load`.

{% include figure.html src="/static/blog/2026_blockexchange/schematic_detail.webp" caption="A schematic page with dimensions, required mods, tags and license" %}

## A 3D viewer in the browser

Every schematic now has a **3D View** button. It opens an interactive viewer
built on [three.js](https://threejs.org/) with
[luanti-viewer](https://github.com/BuckarooBanzay/luanti-viewer). It renders
the build with its real textures and node shapes, and you move around it like
in the game: <kbd>W</kbd><kbd>A</kbd><kbd>S</kbd><kbd>D</kbd> to move,
<kbd>Space</kbd>/<kbd>Shift</kbd> to go up and down, walk or fly, and noclip
through walls.

{% include figure.html src="/static/blog/2026_blockexchange/3d_whale.webp" caption="whale by notsowow in the 3D viewer" %}

The textures and models come from the media of the mods a schematic uses. The
server pulls this media from uploads and from git repositories, and it keeps
the license of every file. Some extra features:

* **Export glTF**: download the current schematic as a glTF model for Blender
  or other 3D tools.
* **Export PNG**: save the current view as an image.
* **Start view**: owners can set the camera position the viewer opens with.
* **Media licenses**: a table lists the licenses of all textures and models
  used. Another table lists unknown nodes and missing media, which the viewer
  draws as placeholder blocks.

## Edit Online: Luanti in your browser

The biggest addition is **Edit Online**. If you own a schematic, you can open
it in a real Luanti client that runs in your browser tab. You don't need to
install anything or set up a world.

This works thanks to the
[Luanti WebAssembly port](https://github.com/paradust7/luanti-wasm) by
[paradust7](https://github.com/paradust7). Paradust's project compiles the
Luanti engine to WebAssembly, and blockexchange bundles a Luanti 5.17.0 build
of it. A big thank you to paradust7 for making this possible!

Here is what happens when you click Edit Online:

1. The server collects the game and mods your schematic needs. You list them
   as git repositories on the schematic page. The server clones them once and
   caches them.
2. The browser downloads the client, the game and mods, the blockexchange mod
   (with WorldEdit and Unified Inventory), and a generated world config.
3. Luanti starts with a fresh world and places your schematic. The world is
   linked to the schematic on the server, so every change you make is saved
   back automatically.
4. When you return, you start where you left off. Your position, view
   direction, inventory, hotbar slot and WorldEdit markers are saved per
   schematic. A "Start fresh" button resets them.

The in-browser client reaches the internet through a WebSocket proxy on the
blockexchange server. The proxy is not an open relay. It only lets the
blockexchange mod talk to the blockexchange server. Edit Online needs a browser
with `SharedArrayBuffer` support, which all current desktop browsers have.

## Near-realtime sync with conflict resolution

The old area tracking in the mod has been replaced by **synced regions**. A
synced region links a build in your world to a schematic on the server:

* Local changes are tracked and uploaded as deltas, meaning only the changed
  nodes. With autosave on, this happens automatically.
* Remote changes are merged into your local build. If the same node changed on
  both sides, that's a conflict. You decide whether to keep your version
  ("mine") or the remote one ("theirs").
* With **auto-pull**, the mod keeps a waiting request open to the server (long
  polling). It learns about remote changes right away and pulls them in within
  seconds. There are two modes:
  * **safe**: merges remote changes as long as they don't conflict with local
    ones. On a conflict it pauses until you resolve it.
  * **mirror**: always applies remote changes, and the remote version wins.

Everything runs from one command, `/bx_sync`. It opens wizards to upload a
selection or download a schematic as a synced region, and it shows the status
of the region you're standing in: local and remote changes, and the push, pull
and unlink actions. Push, pull, autosave and auto-pull are also available as
subcommands for scripting.

Together with Edit Online, this means you can edit a build in the browser and
watch the changes show up on your server a few seconds later, or the other way
around.

## Other improvements

* Luanti `.mts` schematics can be imported and exported.
* There is a private "Starred schematics" page, plus a bio on public user
  profiles.

## Try it out

* Browse schematics: [bx.luanti.ch](https://bx.luanti.ch)
* Mod: [ContentDB](https://content.luanti.org/packages/BuckarooBanzay/blockexchange/) ·
  [GitHub](https://github.com/blockexchange/blockexchange)
* Server: [GitHub](https://github.com/blockexchange/blockexchange_server)
  (MIT, self-hostable with Docker)
* Chat: [#bx on Libera Chat](https://web.libera.chat/#bx)

Feedback, bug reports and new schematics are always welcome!
