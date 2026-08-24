Known Overlay Issue
-------------------

Update
======

On Wine/XWayland the Untapped.gg Companion overlay can render solid-black because Electron's GPU-accelerated compositor doesn't produce alpha-correct output that Wine can hand to the X server with alpha intact. Appending `--disable-gpu --disable-gpu-compositing` to the launch command falls back to Chromium's CPU compositor, which fixes overlay transparency. Confirmed working on Hyprland compositor with Proton Experimental:

```
PROTON_REMOTE_DEBUG_CMD="<...>/Untapped.gg\ Companion.exe --disable-gpu --disable-gpu-compositing" %command%
```

If the overlay still doesn't work for you (or you'd rather not pay the CPU-compositor cost), you can disable the overlay in the companion settings and use pop-out (Player Deck / Opponent Deck) windows instead — those are regular floating windows and don't need the flags.

Hyprland users: see [`examples/hyprland-windows.conf`](../block/main/examples/hyprland-windows.conf) for starter window rules.

Other Information
=================

There may be yet misunderstood aspects of why the normal overlay doesn't work. Pop-out windows do work, and the behavior demonstrated by the client shows that it is having issues with some form of maintaining window focus, staying on top of the applications, or passing through mouse events correctly. 

There may be a combination of window registry settings, driver settings, or software stack tweaking to resolve this issue. For posterity, perhaps the following winetricks should be investigated:

* usetakefocus
* windowmanagerdecorated
* windowmanagermanaged
* vd
* videomemorysize
* etc..
