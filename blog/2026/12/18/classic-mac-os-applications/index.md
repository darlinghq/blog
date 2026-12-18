---
title: 'Classic Mac OS Applications in Darling'
authors: [LubosD, cristim]
tags: [progress, games]
---

TODO: Intro.

<!-- truncate -->

## Classic Mac OS Compatibility

In the [last post](/2026/12/03/steam-webkit-and-the-road-to-mac-os-9#powerpc-and-mac-os-9), we said we were eyeing PowerPC and Mac OS 9-era applications. You might reasonably ask why a project that aims to run macOS software on Linux would bother with applications for System 1 through Mac OS 9 at all.

The short answer is that we were already most of the way there. To run 32-bit Intel applications, we have implemented many areas of Carbon. Carbon was Apple's bridge from classic Mac OS to Mac OS X: it kept much of the classic Mac Toolbox, the API that Mac applications had been written against since 1984, so that existing code could be brought over with modest changes. Every Carbon API we implement for an i386 game is, more often than not, also an API that a Mac OS 9 application calls. With that work done, running CFM executables, the native format of classic Mac OS applications on PowerPC, felt within reach.

So we added a PowerPC JIT to Darling, based on the [Dolphin emulator](https://dolphin-emu.org/). It covers both kinds of PowerPC software: Mac OS X applications built for PowerPC, as well as classic CFM applications.

Once we had PowerPC CFM executables running, adding support for 68k executables felt very easy. 68k and PowerPC applications call the same Toolbox APIs, so most of the work was already behind us. Darling now supports:

- 68k executables,
- mixed PowerPC and 68k executables, where code for both architectures lives in the same application, and
- pre-CFM executables, the format used by Mac applications before PowerPC came along.

This also works the other way around. The overlap between the classic Mac OS APIs and the Carbon-era APIs on Mac OS X is significant, so every classic application we get running exercises code that Carbon applications rely on too. Even very old applications help us find and fix bugs, which improves compatibility for Mac OS X software as well.

Here is MacPaint 1.0 from 1984 running under Darling:

![MacPaint 1.0 from 1984 running in Darling](./macpaint.png)

And of course, games. Here are a few classic Mac games running under Darling.

[Firefall Arcade](https://appdb.darlinghq.org/software/FirefallArcadeDemo) (demo):

![Firefall Arcade demo running in Darling](./firefall.jpg)

[Star Wars: Dark Forces](https://appdb.darlinghq.org/software/StarWarsDarkForces) (demo):

![Star Wars: Dark Forces demo running in Darling](./dark-forces.jpg)

[Oh No! More Lemmings](https://appdb.darlinghq.org/software/OhNoMoreLemmings) (demo):

![Oh No! More Lemmings demo running in Darling](./lemmings.jpg)

[Souls in the System](https://appdb.darlinghq.org/software/SoulsintheSystem) (demo):

![Souls in the System demo running in Darling](./souls-in-the-system.jpg)

[WaterRace](https://appdb.darlinghq.org/software/WaterRace) (demo):

![WaterRace demo running in Darling](./water-race.jpg)

To be clear, we're not changing direction. Classic Mac OS support is something we were able to add because of work we had already done, not a replacement for our main goal. We're continuing to make progress in the forward direction too, implementing new macOS APIs so that current applications run as well.

## Chess

Darling now bundles Chess.app, the original chess game from Apple. Apple released its source code as open source, so we can ship it as part of Darling.

![Apple's Chess.app running in Darling](./chess.png)

## ARM64 Applications on x86-64

In the [last post](/2026/12/03/steam-webkit-and-the-road-to-mac-os-9#running-applications-across-architectures), we said we wanted to support running ARM64 applications on x86-64 hosts too. We've now integrated a version of Dynarmic into Darling, so ARM64 executables can run on x86-64 Linux. It hasn't been tested extensively yet, so expect rough edges.

This completes the picture: i386, x86-64, ARM64, PowerPC and 68k code can now all run on both x86-64 and ARM64 Linux.

## Nightly Builds

We now publish [nightly builds of Darling](https://downloads.darlinghq.org/#/nightly/).

This matters more than it might seem, because building the full version of Darling now takes an extremely long time. Most of the code is compiled for four architectures: i386, x86-64, ARM64 and PowerPC. That's a lot to ask of anyone who just wants to try Darling out.

The nightlies are split to keep downloads manageable. There is one large archive with the parts shared by all architectures, which relies on fat Mach-O binaries containing code for every architecture at once. Then there are much smaller, host-dependent archives for x86-64 and ARM64 host systems.

### ARMv8.0 and the Raspberry Pi

Darling for ARM64 now supports ARMv8.0 and later, which means the Raspberry Pi 3 and newer. As described in the [last post](/2026/12/03/steam-webkit-and-the-road-to-mac-os-9#raspberry-pi), applications built for Apple silicon may use instructions that older Arm cores don't have. Darling now emulates these missing instructions on the fly, patching them where possible.

### No More 32-bit x86 Dependencies

Darling no longer needs 32-bit x86 dependencies on the host. We have added support for hosting 32-bit executables in 64-bit processes, so running i386 applications no longer requires installing 32-bit libraries on your Linux system. This change may introduce some regressions, but we're fixing them as we go. If you notice one, please let us know.

## Xcode

Xcode is one of the hardest applications we could aim for, and getting it to work is tracked in [darling#1733](https://github.com/darlinghq/darling/issues/1733). It's a huge application built on top of private frameworks, Swift, AppKit and SwiftUI, and it exercises more of macOS than almost anything else. That is exactly why it's a useful target: every bug we fix for Xcode helps other applications too.

Xcode 26.3 now starts under Darling on ARM64 and draws its source editor:

![Xcode 26.3 showing a Swift source file under Darling](./xcode-editor.png)

You can see the navigator, the jump bar, the toolbar and the first lines of a Swift file with syntax colouring. Darling's AppKit and SwiftUI now render Xcode's windows, and what remains are relatively minor glitches, like the garbled placeholder in the navigator's filter field at the bottom left. To be fair, this screenshot comes from a build that includes fixes which are not all merged yet, but they are on their way and we keep making progress.

There is also a change you can't see. Until recently, Xcode only ran with a large set of libraries imported from a macOS dyld shared cache. Darling has its own version of 471 of those libraries, and none of them are imported anymore: in the run above, Xcode uses Darling's own copy of every one of them. Private frameworks that Darling doesn't have yet still come from the dyld cache, and our libraries still miss some symbols and stubs that the cached frameworks expect. We're filling those in and adding more private frameworks as we go. As with the rest of Darling, this work is based on public SDK headers, documentation and black-box observation of behavior.

Xcode can also build macOS programs from its GUI now. Choosing Product > Build compiles, links and signs a Swift command-line tool, and the resulting binary runs under Darling. Getting there took fixes in several places, for example in UniformTypeIdentifiers ([darling#4053](https://github.com/darlinghq/darling/pull/4053)) and in Foundation's hash tables ([darling-foundation#350](https://github.com/darlinghq/darling-foundation/pull/350)).

Startup was also painfully slow. Measured from launching Xcode until the editor window is up (median of at least five runs, with nothing imported from the cache), it took 52.4 seconds from a cold start. With the performance fixes we have kept, that is down to 17.6 seconds, and to 13.8 seconds in a local build that also compiles the core libraries with optimizations enabled. For comparison, native Xcode on an M1 Pro Mac needs about 5.6 seconds to show a project window. That's a different machine and a slightly different endpoint, so take it as a rough reference. We're not there yet.

Most of the gain came from many small fixes. In the dynamic linker, we replaced a linear scan in `free()` ([#79](https://github.com/darlinghq/darling-dyld/pull/79)), indexed loaded images by path ([#80](https://github.com/darlinghq/darling-dyld/pull/80)), built it with optimizations ([#81](https://github.com/darlinghq/darling-dyld/pull/81)) and cached directory listings while searching for libraries ([#85](https://github.com/darlinghq/darling-dyld/pull/85)). In AppKit, the layout solver now updates incrementally ([#1876](https://github.com/darlinghq/darling-cocotron/pull/1876), [#1877](https://github.com/darlinghq/darling-cocotron/pull/1877)), and drawing large surfaces got cheaper ([#1882](https://github.com/darlinghq/darling-cocotron/pull/1882), [#1886](https://github.com/darlinghq/darling-cocotron/pull/1886)). Process startup also got faster ([#4110](https://github.com/darlinghq/darling/pull/4110), [#4232](https://github.com/darlinghq/darling/pull/4232)). All of these are merged. A few more are still proposed, and the 13.8 second figure includes some of them.

The biggest remaining costs we have measured are Swift protocol conformance lookups and waiting on locks in the system layer, so those are next.

## Sponsorship

We have received an LLM sponsorship from [Total Hardware Domination](https://totalhardwaredomination.uk/). It is helping us accelerate compatibility in areas relevant to iOS development. Thank you!

We're making significant progress in this area, both in building iOS applications and in running them in the iOS Simulator. It's still too early to show any cool screenshots, though, so stay tuned.

If you'd like to help us move faster, providing LLM accounts (seats) to the project is currently the most helpful thing you can do to accelerate our progress.
