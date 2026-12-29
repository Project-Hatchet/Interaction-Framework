# Development branch changelog

Nobody edits this file by hand on `main`. Each PR that changes anything under
`addons/` adds a small fragment file, `changelog/<pr-number>-<slug>.md` (see
`changelog/README.md`), and the release PR folds the pending fragments in here
with `python tools/changelog.py assemble --version X.Y.Z --delete`. Until then
the pending entries are listed in the devbuild branch's `DEVBUILD.md` and in
Dev build Workshop notes (`tools/push_dev.py --note-from-fragments`). The H-60
and H-1 repos work the same way.

Write entries in player language - what changed for the player, not how - and
end each one with its PR number.

**0.3.5**

- Changed: "Redraw Interactions" is now a keybind under Controls > Hatchet Interaction Framework (unbound by default) instead of a scroll-wheel action (#77)
- Changed: button, switch and knob activity is only written to the game log while "Enable debug messages" is on, and dragging a knob no longer writes a line every frame (#80)
- Fixed: door-type animations now report their real position to scripts that ask the framework for it (#81)
- Fixed: hidden script errors when dying in a framework vehicle or when it is destroyed (#82)
- Fixed: the check that stops two knobs moving at once now compares the right names, so it works for every knob and not only those named after their animation (#83)
- Fixed: with "Mouse Cursor (Hold)" bound to a mouse button, releasing the button now hides the cursor (#84)
- Fixed: setting the cursor colour's alpha to 0 in Addon Options now hides the cursor dot (#85)
- Fixed: the coordinate finder tool no longer errors when a sight line is added above the horizon; add sight lines with the new `hct_util_fnc_addModelSpacePoint` (#86)
- Added: `animSpeedCode`, an optional lever setting that decides the speed of each move as it starts; it receives [vehicle, animation, target label, target state, current phase] and returns the speed (0 snaps). Levers without it move at `animSpeed` as before (#87)

**0.3.3.2**

- Fixed: severe display-loop error introduced in 0.3.3.1 that could spam errors or freeze the game when entering framework vehicles (caught before wide testing - if you downloaded 0.3.3.1, please update)

**0.3.3.1**

- Fixed: knobs now respond to their keybinds on the first use in a session (#63)
- Fixed: the "Enable debug messages" option in Addon Options now works (#60)
- Fixed: hidden repeating background errors while sitting in framework vehicles (#61)
- Fixed: hidden errors when pressing the countermeasure or zoom keys on foot or in normal vehicles (#62)
- Fixed: turning a vehicle module on from a script now works (#59)
- Fixed: switches and knobs no longer move while their conditions disable them (#56)
- Fixed: a held button now always releases cleanly, even if its condition changed mid-hold (#56)
- Fixed: holding the previous/next setting keybind no longer re-triggers a knob every frame (#56)
- Fixed: the interaction display now heals itself if it breaks after network hiccups (#58)
- Added: a "Redraw Interactions" scroll-wheel action to manually rebuild a stuck interaction display (#58)
- Fixed: repeated background errors on the Steam profiling branch when entering vehicles with knobs (#58)
