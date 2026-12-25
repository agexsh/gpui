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
- `Font::size_adjust` (`src/text_system.rs`): a run of text can be smaller or
  bigger than the text it's in, on the same baseline. gpui draws a whole line
  at one size, which makes `inline code` look bigger than the prose around it.
  The size goes with each run through `FontRun` and `ShapedRun`
  (`src/text_system/`) and every platform's `layout_line`.
- `Cargo.toml`: no examples or tests, and lints off.

## Moving to a newer gpui

Check whether it still makes those textures up front
(`update_path_intermediate_textures`), and whether runs of one line can have
their own sizes. If neither change is needed, Agex can drop its
`[patch.crates-io]` entry. If one is, commit the new source here, make the
changes again, and move the `rev` in Agex's `Cargo.toml`.

To try a change before pushing it, point that entry at a local copy:
`gpui = { path = "../gpui" }`.
