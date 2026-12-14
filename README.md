# DolphinCell — GameCube emulator for PS3 (WIP, built from scratch)

![Animal Crossing snowy town rendering in DolphinCell](docs/snowy-town.png)

A GameCube emulator for PS3 built from scratch: Gekko interpreter, DOL loader, GX/DSP/device models, PS3-native C via PSL1GHT.

Honest state: interpreter, so slow — menus and scenes, not full-speed play yet.
- Animal Crossing: title, K.K. intro, train, town proper — snowy town in natural color
- Metroid Prime: main menu, intro crawl, cinema drawing
- Memory card format/save working in-game
- Verified in RPCS3 before real hardware; dynarec path in progress, native exec behind a hardware arm

No license decided yet; WIP snapshots are for looking, not redistributing. No game/Nintendo bytes in source.

---

# DolphinCell

**A from-scratch GameCube emulator for the PlayStation 3.** Work in progress, built in the open, currently stuck on one very specific problem (see "Help wanted" — that's the honest reason this repo is public already).


**Snapshot:** the current source snapshot is attached to the [wip-2026-12-08 release](https://github.com/thegrimminventor-pixel/dolphincell/releases/tag/wip-2026-12-08) — downloads there are counted, so grabbing it that way tells us someone came by.

DolphinCell is an original implementation: a Gekko CPU interpreter, the GameCube's hardware blocks (PI/MI, DSP, AI, EXI, SI, DI/DVD, VI, GX), a PS3-native front end built with PSL1GHT, and a JavaScript twin of the core that we use as a cross-checking lab. Dolphin (the emulator) is used as a *semantic reference* — behaviour is transcribed from its documented semantics and from hardware documentation, never vendored.

No game or Nintendo bytes live in this tree. Test images are supplied locally and never shipped.

## Status (December 2026)

Booting a retail GameCube disc image, DolphinCell currently:

- loads the game's main DOL, initialises every hardware block, and services the full DI/DVD command flow from a CISO image, including file-backed streaming reads;
- loads and links the game's REL module and starts its thread system;
- runs the game's boot population through the complete GX pipeline — FIFO decode, XF transforms, clipping, scissor, rasterisation, texturing (incl. TLUT/CI formats and bilinear filtering), EFB copies — **41,332,310 pixels written**, verified end to end;
- passes a guest self-test suite under RPCS3 (host suite 18/18, JS twin suite green).

The rendered frame is currently **black, and provably honest**: the game's boot population samples its one texture (the Nintendo logo) at the texture's black corner, because the quads carry no texcoord attribute. Dolphin's software renderer produces the same black output for the same stream. The frame pipeline is not the problem.

## Help wanted: the parked main thread

After boot, the game's main thread (`main2`, priority 18) parks in `OSReceiveMessage` on its own queue — and in a fully instrumented **7-billion-cycle** run, **nothing ever sends to that queue. Zero sends, zero jams.** What we've established:

- The thread registered its context/queue pair with the REL framework's listener registry (REL function `0x80405EC8`). The registry's notify path (REL `0x80405F6C`) is **never invoked**.
- The framework's heap-thread queue also receives zero sends. Our working theory: the framework step that drives notify itself waits on a state transition that never happens.
- Everything on the emulator side checks out: the DOL job system completes all jobs the thread submitted; the priority-8/6 work-token loop circulates (205 round trips); the display pipeline consumes VI frame messages to the end of the run; DI, DVD, DSP and PAD completion paths all fire late in the run.
- Hot-start/reset-code divergence has been checked and exonerated. SRAM/RTC/memory-card paths were audited and are not the gate.

**If you know this framework** (the REL-based application framework Nintendo titles of this era share) — what normally calls the registry notify? A frame callback, an alarm, a scene step from a thread we haven't spotted? We'd rather be told we're missing something obvious than keep staring at it. The full investigation, pass by pass, is in [`build-log.md`](build-log.md) — passes 14 and 20 are the relevant ones.

Reproduction does **not** need a hacked PS3: we develop against RPCS3 with official firmware. A `.pkg` for real hardware (HEN/CFW) builds from the same tree.

## Building

- **Host tests:** `src/ps3/` — build with a host C compiler; the suite prints ALL GREEN.
- **PS3 build:** ps3dev toolchain (ppu-gcc) + PSL1GHT; see `src/ps3/BUILD.md` and `src/ps3/Makefile`.
- **JS twin:** open `index.html` — the same core semantics in JavaScript, used for differential testing.

## House rules

- Interpreter first; speed comes later and never by faking behaviour.
- No stubbed waits, no synthesised messages, no forced thread wakeups, no placeholder textures. If it isn't proven, the log says so.
- Tests never weaken: a replacement test must assert strictly more than the one it replaces.
- Nothing runs on real hardware until it proves itself in RPCS3.

## Who

A two-person project by **Charlize** and **Josie**, built from a bunker in Ohio on hardware that had no business surviving this long. Bug reports, framework knowledge, and "you're missing something obvious" comments are all genuinely welcome.

*License: to be decided before the first release. The code is public to read and learn from; ask before redistributing.*
