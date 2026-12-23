# gpui 0.2.2, changed for Agex

This is gpui 0.2.2 as published on crates.io (Apache-2.0, `LICENSE-APACHE`),
without its examples, tests and docs. The first commit is the published crate,
the ones after it are ours. Agex puts it in place of the published one with
`[patch.crates-io]` in its `Cargo.toml`, pinned to a commit.

## What's changed

Every change is marked `Agex:` in the source.

- `src/platform/mac/metal_renderer.rs`: the two window-sized textures that
  paths (curves, the Git graph's lines) are drawn through are made when a
  frame first has paths in it, and dropped after 240 frames without any. gpui
  makes them for every window up front. On Apple's GPUs the multisampled one
  is also memoryless, since nothing reads it back after the pass.
- `Cargo.toml`: no examples or tests, and lints off.

## Moving to a newer gpui

Check whether it still makes those textures up front
(`update_path_intermediate_textures`). If it doesn't, Agex can drop its
`[patch.crates-io]` entry. If it does, commit the new source here, make the
changes again, and move the `rev` in Agex's `Cargo.toml`.

To try a change before pushing it, point that entry at a local copy:
`gpui = { path = "../gpui" }`.
