---
title: 'Steam, WebKit and the Road to Mac OS 9'
authors: [LubosD]
tags: [progress, games, appdb]
---

We've made some very nice progress since the [last post](/2026/11/16/appdb-and-old-games). Steam now runs under Darling, and so do VLC, Cuphead and Age of Empires II. Our support for Carbon-era applications is growing quickly, Darling has gained its own Finder and System Preferences, and the build now includes Apple's WebKit. At the end, I'll share where we're heading next, including PowerPC and Mac OS 9-era applications.

<!-- truncate -->

## Steam

The headline of this update: Steam runs under Darling, both on x86-64 and on ARM64.

This is a bigger deal than it might seem. Most of the Steam client's user interface is built on CEF (the Chromium Embedded Framework), which is essentially a full web browser embedded into an application. Running it requires a lot from the system underneath: multiple processes talking to each other, GPU-accelerated rendering, shared memory and a large share of the macOS APIs. Getting CEF to run means that Darling is now strong enough for a whole class of applications built on top of it.

CEF also works on Wayland. Fun fact: Wine added support for CEF on Wayland during the same week as we did.

![Steam running in Darling](./steam.jpg)

If you look closely, Steam is warning us that "your current macOS version is unable to run 32-bit games". Nice try, Steam, but you don't know which "macOS" you're talking to. As we showed in our [last post](/2026/11/16/appdb-and-old-games#getting-old-games-running), this one can.

That being said, it's not all smooth sailing yet. We have seen reports that things don't work as well on some hardware. That's not too surprising, because Steam touches some of the trickiest areas of the graphics stack, such as combining OpenGL with Vulkan (which is how we emulate Metal) and sharing buffers between them via DMA-BUF. These are exactly the areas where differences between GPU drivers show up.

Performance is not top notch either. CEF makes a lot of Mach API calls, and that hits one of our weak spots. In Darling, Mach APIs are emulated by darlingserver, a user-space process: every Mach call turns into a round trip to another process instead of a direct call into the kernel, as it would be on macOS. If you know Wine, this is the same structural cost that wineserver has, and it's just as painful for applications that make many such calls.

We're working on it, though. Just as this post was being written, we landed a multithreaded darlingserver, which should help with exactly this kind of workload. We also landed scrolling speed improvements in Cocotron, the basis of our AppKit implementation, which now uses the GPU together with NEON or AVX instructions to make scrolling smoother in applications like Notes.

## VLC

VLC for macOS now runs under Darling as well. It works under Wayland too, which is a little funny, because as far as we know, the current stable release of VLC for Linux doesn't support Wayland natively. So in a way, running the macOS build through Darling gets you there sooner. Of course, a native Wayland build of VLC would still be the better option, because Darling's performance still isn't top notch.

![VLC playing a video in Darling](./vlc.jpg)

See the [VLC entry in our AppDB](https://appdb.darlinghq.org/software/VLC) for details.

## More Games

[Cuphead](https://appdb.darlinghq.org/software/Cuphead) now runs, including support for game controllers.

![Cuphead running in Darling](./cuphead.jpg)

Age of Empires II has also become playable. This would not have been possible without MSLC, our new Metal shader compiler, which was critical to getting the game to work. MSLC is already very close to matching Apple's own Metal shader compiler.

![Age of Empires II running in Darling](./aoe2.jpg)

I've also heard that Roblox runs on Darling, but I haven't verified that claim personally. If you've tried it, please [submit a report to the AppDB](https://appdb.darlinghq.org/) and let us know.

## Carbon

Before Cocoa took over, there was Carbon: the API Apple created to ease the transition of classic Mac OS applications to Mac OS X. Plenty of software from that era, especially games, was written against it, and Apple dropped it entirely together with 32-bit support. We are now fast expanding our support for Carbon-era APIs.

A good example is [Redline](https://appdb.darlinghq.org/software/Redline), a racing game that relies very extensively on Carbon. It now runs in Darling.

![Redline running in Darling](./redline.jpg)

We can also run some of Apple's Carbon example applications, such as CarbonSketch. Sample code like this is a great test: it exercises the APIs the way Apple intended them to be used, so it helps us check our implementation against the documented behavior, not only against the quirks of individual games.

![CarbonSketch running in Darling](./carbonsketch.png)

Work like this would be much harder without access to the software itself. We are eternally thankful for the existence of [Macintosh Repository](http://macintoshrepository.org/), which is a fantastic source of older Mac software.

## Finder and System Preferences

In the [last post](/2026/11/16/appdb-and-old-games#darlings-own-gui-applications), I mentioned that we had started working on our own Finder app. It is now part of Darling. Its main purpose is to make it easy to get applications out of DMG disk images: mount the image and copy the application into the Darling prefix, all without touching the command line. It's not perfect yet, but we're getting there!

![Darling's Finder showing the mounted Redline disk image](./finder.png)

We have also added our own System Preferences app. This is the configuration utility I wanted to have back in our [Q4 update](/2026/11/08/development-update-q4-2026#longer-term). It lets you configure Darling through panes such as Keyboard, Display, Sound, Graphics and Metal. The Sound pane, for example, lists the audio devices from your sound server, lets you play a test tone on each output and shows the input level of your microphone.

![Darling's own System Preferences app](./system-preferences.png)

## Newer Software Too

We're not focusing on old software only, though. Our contributors are also expanding support for newer applications, for example DEVONthink.

![DEVONthink running in Darling](./devonthink.jpg)

### Using the macOS Library Cache

One of our contributors spent two weeks on a proof of concept that runs macOS applications, such as Notes, using the macOS library cache. It also provides the building blocks needed to run Catalyst applications, which are iPad applications brought over to the Mac.

What makes this approach interesting is how the library cache works: it lets us draw the line between Darling's own libraries and macOS libraries wherever we want. Some libraries can come from Darling, and others straight from macOS, with data structures passed back and forth between the two. This lets Darling become much more of a drop-in replacement for macOS from an application's point of view.

### SwiftUI and Xcode

The GoPro application recently brought us SwiftUI, based on [OpenSwiftUI](https://github.com/OpenSwiftUIProject/OpenSwiftUI), along with a myriad of smaller frameworks.

All of this came together with Xcode, Apple's own development environment and one of the most demanding applications on the platform. Thanks to the library cache, SwiftUI and all the other symbols we have been adding all over the place, it took less than 24 hours to get Xcode 26.3 to start up and show its welcome window. It's still early, but it shows how much ground is already covered: each new application that runs brings more of the system along with it, so getting the next ones to work should become increasingly easy.

![Xcode 26.3's welcome window in Darling](./xcode.jpg)

## WebKit

Darling's build now includes Apple's WebKit. This is the engine behind Safari and behind every web view in a macOS application, so a lot of software depends on it, often in places you wouldn't expect.

The page below was rendered with our WebKit build:

![apple.com rendered with Darling's WebKit build](./webkit.jpg)

Our WebKit even supports WebGL. On macOS, WebKit doesn't implement WebGL directly on top of the GPU: it goes through ANGLE, a layer that translates WebGL's OpenGL ES calls into the platform's native graphics API. Supporting WebGL therefore means that ANGLE runs in Darling too, which is another good workout for our graphics stack.

There is a catch, though. WebKit is huge, and it extends the full Darling build by many hours. That is a problem for GitHub's free CI, where a job is limited to 6 hours. We'll have to think out of the box to make it work, so don't be surprised that our CI is broken right now. We're already working on making the CI build faster.

## What's Next

### Running Applications Across Architectures

Running x86 applications on ARM64 already works experimentally, using [FEX](https://fex-emu.com/). Support for x86-64 applications is in pretty good shape and should be merged into master soon, and i386 support is in the works as we speak. This means that Intel Mac applications will be able to run on ARM64 Linux machines.

We absolutely intend to support the opposite direction as well, running ARM64 applications on x86-64 hosts. Rather than tying Darling to a single solution, we want to support pluggable emulators, so that different CPU emulators can be used depending on the host and the application.

### Raspberry Pi

We also plan to emulate the instructions that are missing on the Raspberry Pi, so that macOS ARM64 applications can run there. As mentioned in the [last post](/2026/11/16/appdb-and-old-games#arm64-builds-in-ci), applications built for Apple silicon may use instructions that Apple's CPUs have, but the Arm cores in the Raspberry Pi don't. Apple's compilers target the M1 by default, so this isn't limited to hand-optimized code: ordinary compiled code can contain these instructions too.

The Raspberry Pi 4 (Cortex-A72) implements only the baseline ARMv8.0-A, so it misses the most:

  * **LSE atomics** (ARMv8.1): `CAS`, `CASP`, `SWP`, `LDADD` and related instructions. The compiler uses these for ordinary atomic operations, so they show up almost everywhere.
  * **Load-acquire RCpc** (ARMv8.3): `LDAPR`, which the compiler may use for acquire loads.
  * **Rounding doubling multiply** (ARMv8.1): `SQRDMLAH` and `SQRDMLSH`.
  * **Half-precision arithmetic** (ARMv8.2 FP16): FP16 versions of the scalar and vector floating-point instructions.
  * **Dot product** (ARMv8.2): `SDOT` and `UDOT`.
  * **Crypto extensions**: `AES*`, `SHA1*`, `SHA256*` and `PMULL`. The Pi 4's chip doesn't include them at all.

The Raspberry Pi 5 (Cortex-A76) is ARMv8.2-A and has all of the above, but it still lacks several newer extensions:

  * **JavaScript conversion** (ARMv8.3): `FJCVTZS`, used by JavaScript engines such as JavaScriptCore.
  * **Complex numbers** (ARMv8.3): `FCMLA` and `FCADD`.
  * **Flag manipulation** (ARMv8.4 and 8.5): `CFINV`, `RMIF`, `SETF8`, `SETF16`, `AXFLAG` and `XAFLAG`.
  * **Rounding to integer** (ARMv8.5): `FRINT32Z`, `FRINT32X`, `FRINT64Z` and `FRINT64X`.
  * **SHA-3 and SHA-512**: `EOR3`, `RAX1`, `XAR`, `BCAX` and `SHA512*`.

Fortunately, none of this requires emulating the whole CPU. Executing one of these instructions on a core that doesn't have it raises an "undefined instruction" exception, which we can catch and emulate in software before resuming the application.

### PowerPC and Mac OS 9

With our Carbon support improving, we are looking further back in Apple's history too, and eyeing PowerPC-on-x86 emulation. Macs ran on PowerPC until 2006, and a huge library of software from that era has been unusable on anything modern since Apple removed Rosetta in Mac OS X Lion.

This will be trickier. Emulating the CPU is only part of the job: Darling's own frameworks also have to be compiled for PowerPC, so that applications can call into them. Unfortunately, LLVM shamefully dropped support for PowerPC on Darwin in 2020, so we will have to resort to GCC for compiling our frameworks for this architecture.

We also intend to support CFM executables. CFM, the Code Fragment Manager, was the executable format of classic Mac OS. Before Mac OS X, applications were not Mach-O binaries but CFM fragments, and many early Carbon applications shipped in this format so that the same binary could run on both Mac OS 9 and Mac OS X. Supporting CFM therefore means being able to run Mac OS 9-era binaries.

This is not just a crazy plan. Random checks of old Mac games from the 1990s show that we already cover around 70% of the APIs they need, so this goal is within reach.

## Get Involved

If you want to help, the easiest way to start is to try an application in Darling and [submit a report to the AppDB](https://appdb.darlinghq.org/). If you'd like to help get more applications working, come talk to us on [our Discord](https://discord.gg/XRD3mQA).

You can also support the project financially through our [OpenCollective](https://opencollective.com/darlinghq). The funds will be used to cover infrastructure and hosting costs, and perhaps LLM costs.
