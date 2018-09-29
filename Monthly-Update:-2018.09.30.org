#+TITLE:       Monthly Simula Update: 2018-09-30
#+AUTHOR:      George Singer
#+DATE:        [2018-07-31 Tue]
#+EMAIL:       george.w.singer@gmail.com
#+TODO: TODO QWERTY | SATISFICED COMPLETE
#+OPTIONS:     H:10 num:nil toc:t todo:nil

* Zero Active Users

An active user is someone who uses Simula for more than 1hr/day. Last month Simula gained 0 active users (we set up telemetry to verify this). The reasons for this:

1. *Mysterious segfault when launching a browser.* Some people are receiving a [[https://github.com/SimulaVR/Simula/issues/44][segfault]] when launching ~epiphany~ (Wayland based browser). Simula is useless without a browser, so this needs fixed.
2. *SteamVR stopped working on the Vive Pro.* Being tethered to Valve for everything to work is /really/ unnverving.  We might need to consider switching to OpenHMD in the long-term to avoid similar problems (or to make this some sort of backend flag).
3. *Non-compatibility with Arch.* Simula has a dependency on ~weston3~, and some bleeding edge distros (i.e., Arch) don't provide this package stock. Simula either needs to provide ~weston3~ itself, or to figure out a way to distribute Simula as a static binary (which GHC doesn't make easy).
4. *Lack of XWayland support.* Simula lacks compatibility with X apps. We need to reimplement XWayland from our last prototype.
5. *Keystrokes.* Not all keystrokes are working. Not being able to type with every key is obviously a deal breaker. This needs fixed ASAP.

# These and other problems have been placed in a [[https://github.com/SimulaVR/Simula/wiki/Feature-Queue][rank-ordered queue]].

*Our goal for next month is pretty simple:* Fix /all/ of these problems, and get a single active user.

* Feature Roadmap

We've developed a couple of ideas about Simula's immediate feature roadmap:

1. *Simula as a Godot developer tool.* There's interest to make Simula immediately useful as a Godot developer tool. Specifically, a developer could run Simula, launch the Godot graphical editor, and then pop into and out of their game environment (with Simula holding window state across environment changes). This could serve as a stepping stone to a more general protocol which allows multiple 3D applications to run together in a single shared space (part of Simula's long-term product vision).

2. *Simula should provide a way for users to see their mouse and keyboard in VR-Space.* This idea was pulled from our first user test, and for it we might take a cue from [[https://www.youtube.com/watch?v=qh_5nkPa4Uc&t=1m2s][WorkinVR]]. This is theoretically possible to implement with Simula's front camera.

* YC Application

Last month we threw in [[https://github.com/SimulaVR/Simula/wiki/YCW19-Application][another application to YC]]. While this imposed very little cost to us, it's unlikely YC will fund us given that we haven't demonstrated any sort of traction. On the bright side, VR gained a little bit of media steam last month due to the release of Magic Leap and the announcement of Oculus Quest (two impressive standalone VR headsets). This might bump YC's enthusiasm to fund a good VR startups before it's too late. I'll keep everyone posted next month on the result. Until then, the only thing that we're focused on is fixing our problems and getting that single active user.

* Resources & Explanation of the Idea
   - [[https://github.com/SimulaVR/Simula/wiki/YCW19-Application][YCw19 Application.]]
   - [[https://github.com/SimulaVR/Simula][Repo.]]
   - [[https://gitter.im/SimulaVR/Simula][Simula Chat.]]
