## 0.3.5
 - Added: `animSpeedCode`, an optional lever setting for mod makers that decides the speed of each move as it starts; levers without it move at `animSpeed` as before
 - Changed: "Redraw Interactions" is now a keybind under Controls > Hatchet Interaction Framework (unbound by default) instead of a scroll-wheel action
 - Changed: button, switch and knob activity is only written to the game log while "Enable debug messages" is on
 - Fixed: with "Mouse Cursor (Hold)" bound to a mouse button, releasing the button now hides the cursor
 - Fixed: setting the cursor colour's alpha to 0 in Addon Options now hides the cursor dot
 - Fixed: hidden script errors when dying in a framework vehicle or when it is destroyed
 - Fixed: the check that stops two knobs moving at once now works for every knob
 - Fixed: door-type animations now report their real position to scripts
 - Fixed: the coordinate finder tool no longer errors when a sight line is added above the horizon

## 0.3.4
 - Fixed: knobs now respond to their keybinds on the first use in a session
 - Fixed: the "Enable debug messages" option in Addon Options now works
 - Fixed: hidden repeating background errors while sitting in framework vehicles
 - Fixed: hidden errors when pressing the countermeasure or zoom keys on foot or in normal vehicles
 - Fixed: turning a vehicle module on from a script now works
 - Fixed: switches and knobs no longer move while their conditions disable them
 - Fixed: a held button now always releases cleanly, even if its condition changed mid-hold
 - Fixed: holding the previous/next setting keybind no longer re-triggers a knob every frame
 - Fixed: the interaction display now heals itself if it breaks after network hiccups
 - Added: a "Redraw Interactions" scroll-wheel action to manually rebuild a stuck interaction display
 - Fixed: repeated background errors on the Steam profiling branch when entering vehicles with knobs

## 0.3.1
 - Fixed: Addon settings doesn't show in MP

## 0.3.0
 - Added: Settings for cursor shape and color
 - Added: Dragging horizontally on knob control
 - Added: Allow interactions while remote controlling
 - Changed: Removed ACE Dependency
 - Changed: Keybinds moved from CBA Keybinds to Arma Modded Keybinds
 - Added: Keybind to toggle mouse cursor
 - Added: Option to invert Y-Axis on interaction cursor

