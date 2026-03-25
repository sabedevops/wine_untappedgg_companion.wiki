Known Overlay Issue:
====================

There may be yet misunderstood aspects of why the normal overlay doesn't work. Pop-out windows do work, and the behavior demonstrated by the client shows that it is having issues with some form of maintaining window focus, staying on top of the applications, or passing through mouse events correctly. 

There may be a combination of window registry settings, driver settings, or software stack tweaking to resolve this issue. For posterity, perhaps the following winetricks should be investigated:

* usetakefocus
* windowmanagerdecorated
* windowmanagermanaged
* vd
* videomemorysize
* etc..

If you succeed in identifying the cause or necessary tweaks, please consider submitting a PR to this repo with the improvements.
