---
title: 'Classic Mac OS Applications, ARM64 on x86-64 and Xcode Progress'
authors: [LubosD, cristim, bobbyshop-vui]
tags: [progress, games, xcode, appkit, arm64, appdb]
---

It's been a busy two weeks. Darling can now run classic Mac OS applications, from System 1 through Mac OS 9, thanks to a new PowerPC JIT and support for 68k executables. We also ship Apple's Chess.app, run ARM64 applications on x86-64 hosts, publish nightly builds, support the Raspberry Pi 3 and newer, and no longer need 32-bit x86 libraries on the host. On the Xcode front, Xcode 26.3 now opens projects, draws its source editor, builds a simple program and starts about three times faster than it did. Meanwhile, the AppDB keeps growing thanks to your reports. Read on for the details, screenshots included.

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

## Xcode Progress

Xcode is one of the hardest applications we could aim for. It uses a huge part of macOS, so getting it to work is a long and slow process, but every bug we fix along the way helps other applications too.

A contributor (bobbyshop-vui) spent about two months working on Xcode support in a fork. The result was far too large for us to merge as it was, but it showed us a lot, and we have been bringing the good parts of that work in as small, incremental improvements that we can review and test one at a time. We welcome contributions, but please keep them small: a focused change is much easier for us to review, test and merge than a large one.

In our [last post](/2026/12/03/steam-webkit-and-the-road-to-mac-os-9), Xcode 26.3 had just started up and shown its welcome window, and it was still relying on native Apple libraries from the library cache for many libraries that Darling has, but that weren't yet good enough to run it. Two weeks later, it opens a project and draws its source editor:

![Xcode 26.3 showing a Swift source file under Darling](./xcode-editor.png)

Darling's AppKit and SwiftUI now render Xcode's windows, and what remains are relatively minor glitches, like the garbled placeholder in the navigator's filter field at the bottom left. To be fair, this screenshot comes from a build that includes fixes which are not all merged yet, but they are on their way and we keep making progress.

There is also a change you can't see. Until recently, Xcode only ran with a large set of libraries imported from a macOS dyld shared cache. Darling has its own version of 471 of those libraries, and none of them are imported anymore: in the run above, Xcode uses Darling's own copy of every one of them. Private frameworks that Darling doesn't have yet still come from the dyld cache, and our libraries still miss some symbols and stubs that the cached frameworks expect. We're filling those in and adding more private frameworks as we go.

Xcode can also build programs now. Choosing Product > Build in the GUI compiles, links and signs a small Swift command-line tool, and the result runs under Darling.

Startup was also painfully slow. From a cold start, Xcode took 52.4 seconds to show its editor window. We've done a lot of performance work since, across the dynamic linker, AppKit and the system libraries, and that is down to 17.6 seconds with the fixes we have kept so far, or 13.8 seconds in a local build that also compiles the core libraries with optimizations. For comparison, Xcode on an M1 Pro Mac shows a project window in about 5.6 seconds. That's a different machine, so take it as a rough reference, but it shows we're not there yet. More fixes are on the way.

Very little of this work is specific to Xcode. Most of the fixes for UI correctness and performance went into AppKit, the SwiftUI support and the core system libraries, so they should help many other applications too.

### Toward Running Without the dyld Cache

Our goal is for Xcode to run entirely on Darling's own frameworks, so that nothing has to be imported from a macOS dyld shared cache anymore. Since the run shown above, we have kept working through what still stands in the way.

The work follows a simple loop. Xcode 26 binaries use chained fixups, so every non-weak symbol they import must resolve when they are loaded. If one is missing, the plug-in that needs it fails to load, and dyld names the first missing symbol. We run Xcode, read which plug-in failed and why, implement the missing API in the Darling framework where it belongs, and run it again.

Most of what turns up is documented API, which we implement from Apple's public documentation and headers. Some of it isn't: Xcode and the frameworks it uses also call functions that are exported but undocumented. For those, we write small black-box test programs that call the function on a real Mac, both natively on Apple silicon and under Rosetta, and record what comes back. That tells us what the function does without looking at Apple's code, and the observations become the tests for our implementation.

Recent pieces include:

- **Metal:** the exported helpers that Xcode's GPU tools use to name and describe data types and pixel formats, check whether the validation layer is enabled and locate the shader cache. Pixel format capabilities are derived from what the Vulkan driver actually supports, through [Indium](https://github.com/darlinghq/indium), rather than copied from a particular Apple GPU.
- **Accelerate, libm and simd:** vDSP single/double precision conversion, `__sinpi`, `__cospi` and `__tanpi`, and the vector `round` functions behind `<simd/math.h>`.
- **Constants** that Xcode's plug-ins import from AVFoundation, Core Media, Core Animation, Core Image and Model I/O.

Some of these parts may still be waiting in pull requests, for example [Metal](https://github.com/darlinghq/darling-metal/pulls), [vDSP](https://github.com/darlinghq/darling/pull/4934) and [libm](https://github.com/darlinghq/darling/pull/4935).

### What's Still Missing

- **SceneKit** is the next blocker. It needs half-precision vector encoding in vImage, several Core Graphics color conversion functions, a display color space lookup and an OpenGL context sharing query. These are undocumented, so we are collecting black-box observations for them first.
- **SwiftUI:** Xcode's plug-ins still import about 580 SwiftUI symbols that Darling's SwiftUI support doesn't provide yet, from `AppStorage` initializers to `DatePicker`, `HSplitView` and `VSplitView`.
- **Stability:** with these plug-ins failing to load, Xcode currently crashes a few seconds into startup. That is the next thing we'll debug once SceneKit loads.
- **Private frameworks** that Darling doesn't implement yet have to be written before the cache can go away entirely.

## AppDB

The [AppDB](https://appdb.darlinghq.org/) keeps growing, and most of that growth now comes from you. Since our last post, [darlinghq/darling-appdb-database](https://github.com/darlinghq/darling-appdb-database) has merged more than 130 additions and updates, over 100 of them from ten community contributors. Every report tells us what works and what to fix next, so thank you all, and keep them coming!

## Sponsorship

We have received an LLM sponsorship from [Total Hardware Domination](https://totalhardwaredomination.uk/). It is helping us accelerate compatibility in areas relevant to iOS development. Thank you!

We're making significant progress in this area, both in building iOS applications and in running them in the iOS Simulator. It's still too early to show any cool screenshots, though, so stay tuned.

If you'd like to help us move faster, providing LLM accounts (seats) to the project is currently the most helpful thing you can do to accelerate our progress.

If seats aren't an option for you, you can also support the project financially through our [OpenCollective](https://opencollective.com/darlinghq). The funds will be used to cover infrastructure and hosting costs, and perhaps LLM costs.
