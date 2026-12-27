# Changelog fragments

One small file per pull request, instead of everyone editing the top of
`CHANGELOG-DEV.md` (which conflicted whenever two PRs were open, and kept the
second one out of the devbuild branch). The H-60 and H-1 repos work the same way.

**Add a file** `changelog/<pr-number>-<short-slug>.md` containing one `- ` bullet per
change, written for players, in the same voice as `CHANGELOG-DEV.md`, ending with
the PR number:

```
- Fixed: the mouse cursor now goes away when "Mouse Cursor (Hold)" is bound to a mouse button and released (#84)
- Added: a "Redraw Interactions" keybind (#77)
```

Rules: bullets only (no headers, no version numbers - those are written at
release time), `.md` extension, the PR number first so the lines keep their
order. CI fails a PR that changes anything under `addons/` without a fragment,
unless the PR carries the `Release Notes: Ignore` label.

The framework is a dependency of other mods. If a change alters what a config
key means or what a callback receives, say so in the bullet - mod makers read
this list too.

**What happens to it:** Dev builds list the pending fragments in `DEVBUILD.md`
and in their Workshop note (`push_dev.py --note-from-fragments`). The release PR
runs `python tools/changelog.py assemble --version X.Y.Z --delete`, which writes
the bullets under `**X.Y.Z**` in `CHANGELOG-DEV.md` and removes the files.
Nothing else edits `CHANGELOG-DEV.md` on main.

`python tools/changelog.py --help` for the lint / check / render / assemble commands.
