# Brand files in this fork

Upstream keeps its wordmark and logo art here under a separate trademark licence
([LICENSE-brand.txt](LICENSE-brand.txt)): the name, the wordmark and the logos are not part of the
MIT OR Apache-2.0 grant, and the licence says forks have to remove them.

`mrodgersjs-web/craft-anything` therefore deletes `artcraft-logo.svg`, `artcraft-logo-white.svg`,
`artcraft-mark.svg` and `artcraft-mark-black.svg`, and points every README image at the app icon in
`assets/app-icon/`, which does carry an open licence (listed in the root ATTRIBUTION.md).

Text that still names ArtCraft is kept on purpose: the copyright lines in
`packaging/macos/Info.plist.in` and `apps/craft-anything/build.rs` are required attribution, the
comments in `crates/ui-egui/src/theme.rs` and `apps/craft-anything-web/src/viewer.rs` describe where
a colour came from, and `xdg-data/ArtCraft/versions` in the flatpak sandbox manifest is a functional
path belonging to the commercial launcher. The one user-facing sentence that used the mark was
reworded (`crates/ui-egui/src/updates.rs`).
