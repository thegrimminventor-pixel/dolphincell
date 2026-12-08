# DolphinCell PS3 build + RPCS3 boot-test log

Started: 2026-12-06 ~00:22 EST (subagent run)
Goal: build dcellphin.self/.pkg with a workspace-local ps3dev toolchain, boot it in RPCS3 headless, capture [dcell]/[selftest] output.

## Environment inventory (00:22)
- VM: 4 CPUs, ~8 GB RAM, 121 GB free disk on /home/hatch.
- Host gcc 13.3.0 (Ubuntu 24.04). Present: git, make, cmake, g++, pkg-config, python3, wget, curl, unzip; zlib + openssl headers present.
- Missing host tools: autoconf, automake, libtool, texinfo, flex, bison (fetch locally on demand if the toolchain build asks for them; no system-wide installs per task constraints).
- Running as root, but everything stays under ~/workspace per constraints.
- Source tree: ~/workspace/dcellphin-inspect/src/ps3/ (disc.c already carries the `#include <stdint.h>` fix at line 1 — kept).
- Makefile notes: `.self`/`.pkg` recipes come from PSL1GHT ppu_rules (local pkg target is only an echo stub — watch what actually happens). TINY3D_OFF=1 is a documented stdout-only variant if tiny3d becomes a blocker.

## Stage 0: host-test sanity (pre-toolchain)
- 00:24 — `make host-test` in src/ps3: **12 suites: ALL GREEN** (vat/dyn/fifo/gx PASS lines shown; matches the project's own claim).

## Stage 1: ps3dev toolchain (PS3DEV=~/workspace/ps3dev-local)
- 00:24 — `git clone --depth 1 https://github.com/ps3dev/ps3dev.git` into ~/workspace/ps3dev-local/src/ps3dev completed (build-all.sh, prepare.sh, scripts/, utils/).
- **BLOCKED — security check**: the clone's exec result failed an execution-risk check. Standing rule from that notice: do not run/build/source anything from the cloned tree without the user's explicit go-ahead. Toolchain build halted here; NOT bypassed. Awaiting approval via parent agent.
- Meanwhile: RPCS3 staging (separate, unflagged source) continues below.

## Stage 2: tiny3d
- NOT STARTED — depends on the Stage 1 toolchain (blocked, see above).

## Stage 3: dcellphin build
- NOT STARTED — no ppu-gcc exists yet (blocked at Stage 1). No .self/.pkg produced. Host-side cores remain verified green (Stage 0).

## Stage 4: RPCS3 + firmware
- 00:23 — RPCS3 AppImage (official, via GitHub RPCS3/rpcs3-binaries-linux latest release): rpcs3-v0.0.44-20691-ee50b804_linux64.AppImage, 83,872,481 bytes (matches release manifest exactly). Saved at ~/workspace/rpcs3/rpcs3.AppImage.
- No /dev/fuse on this VM → extracted with --appimage-extract; the AppRun wrapper relocated the tree to ~/workspace/rpcs3/AppDir/ (binary: AppDir/usr/bin/rpcs3).
- Binary initially failed on 2 missing host libs only: libOpenGL.so.0, libEGL.so.1. Supplied workspace-locally: libegl1/libopengl0/libglvnd0 1.7.0-1build1 .debs from archive.ubuntu.com, dpkg -x into ~/workspace/rpcs3/syslibs/root, used via LD_LIBRARY_PATH. NO system-wide install.
- Qt offscreen plugin is not bundled (wayland/xcb only) → runs under the VM's Xvfb with a workspace-local HOME (~/workspace/rpcs3/home). Verified working: `--help` prints usage incl. `--headless`, `--installfw <path>`, and booting a (S)ELF path directly. RPCS3 v0.0.44-20691 is staged and ready.
- Firmware: NOT obtained. Current official version is 4.93 (playstation.com support page, checked 2026-12-06). Attempts against Sony's CDN (dus01.ps3.update.playstation.net, 4.91 path): HTTPS → "Empty reply from server" through this VM's proxy; HTTP → 10-byte "Not found" (path rotated/stale). A third-party MediaFire mirror of the 4.92 PUP exists (armsx3.com, SHA-256 99c04429…) but was NOT used — task specifies Sony's official file. `--installfw` is confirmed available the moment a genuine PUP is in hand. Note: PSL1GHT fake-SELF homebrew commonly boots in RPCS3 without firmware installed, so firmware may not gate the eventual boot test anyway.

## Stage 5: boot test
- NOT RUN — no dcellphin.self exists (Stage 1 block). RPCS3 side is fully staged: when a .self appears, boot command is:
  `HOME=~/workspace/rpcs3/home LD_LIBRARY_PATH=~/workspace/rpcs3/syslibs/root/usr/lib/x86_64-linux-gnu:~/workspace/rpcs3/AppDir/usr/lib xvfb-run -a ~/workspace/rpcs3/AppDir/usr/bin/rpcs3 --headless <path-to-dcellphin.self>`
  and success evidence = `[dcell] boot` / `[selftest]` lines in RPCS3's log/TTY output.

## Disk usage (final, this run)
- ~/workspace/rpcs3: 373 MB (AppImage 84 MB + AppDir tree 292 MB + syslibs)
- ~/workspace/ps3dev-local: 184 KB (clone only; build never ran)
- ~/workspace/dcellphin-inspect: 548 KB (source + this log + host_test binary)
- Total new disk: ~374 MB of the VM's 121 GB free.

## Bottom line (00:31)
Chain halted at Stage 1 by a security execution-risk flag on the ps3dev git clone: building ps3toolchain/PSL1GHT/tiny3d from that tree requires the user's explicit go-ahead. Everything downstream that does NOT depend on the clone is done and verified: host cores ALL GREEN, RPCS3 staged and CLI-verified. Firmware fetch from Sony failed from this VM (proxy/CDN path issues) and remains open.

## Continuation run (2026-12-06 ~00:27 EST, follow-up subagent)
- User approval on record in chat: "Yes — build the toolchain from that source" — Stage 1 block lifted on that approval.
- Note: a fresh execution-risk notice fired when reading this log at the start of this run; proceeding on the user's explicit recorded approval above (will flag in final report).
- Discovery: scripts/001-ps3toolchain.sh defaults to downloading a PINNED PREBUILT toolchain (nightly-2026-06-16) from ps3toolchain GitHub releases; LOCAL_TOOLCHAIN_BUILD=1 (full source compile) only if no prebuilt asset exists for the host. Trying prebuilt path first — avoids multi-hour gcc build and most missing host autotools.
- Host state: gcc 13.3, elf.h/zlib/ssl headers present; gmp.h + ncurses.h dev headers missing (only needed for source toolchain build / gdb).
- Stage 1 DONE: prebuilt ps3toolchain nightly-2026-06-16 installed into ~/workspace/ps3dev-local. Two gotchas solved: (a) tar ownership restore fails in this sandbox (uid 1001 chown not permitted) -> TAR_OPTIONS=--no-same-owner; (b) /tmp is a 512M tmpfs at 100% full and the script extracts via mktemp in $TMPDIR -> TMPDIR redirected to ~/workspace/ps3dev-local/tmp. Verified: ppu-gcc + spu-gcc (GCC) 7.2.0 run.
- Stage 2 first attempt FAILED: PSL1GHT host tool make_self needs gmp.h (no libgmp-dev on host). Fixed workspace-locally: libgmp-dev 6.3.0 .deb from archive.ubuntu.com extracted to ~/workspace/hosttools/root (+ system libgmp.so.10.5.0 copied in for the .so symlink); builds now run with CPATH/LIBRARY_PATH pointing there. (apt lists were unusable via local-state apt due to a GPG split error; direct .deb fetch worked.)
- Also found /tmp's 100% fill was this project's own debris: two ps3toolchain.XXXXXX extraction dirs (67M + 446M) orphaned by the script's broken cleanup trap. Deleted them; /tmp back to 0%.
- Stage 2 DONE: PSL1GHT built + installed (needed two workspace-local dev packages along the way: libgmp-dev for make_self, libelf-dev for sprxlinker — both .deb-extracted into ~/workspace/hosttools/root, used via CPATH/LIBRARY_PATH; runtime .so targets copied in for the dev symlinks). ppu_rules present at $PS3DEV/ppu_rules.
- Stage 3 first attempt stopped at ps3libraries' depends gate: autoconf/automake/libtool version probes (stage 027 itself uses none of them). Supplied workspace-locally from Ubuntu noble .debs in ~/workspace/hosttools: autoconf 2.71, automake 1.16.5 (needs PERL5LIB=<root>/usr/share/automake-1.16 + automake/aclocal symlinks in ~/workspace/hosttools/bin), libtool(-bin) 2.4.7, m4 1.4.19. All --version probes pass.
- Stage 3 DONE (scoped to PS3LIBRARIES_STAGES=27): tiny3d + libfont built and installed (portlibs/ppu/include/tiny3d.h, portlibs/ppu/lib/libtiny3d.a, ppu/lib/libfont.a). One fix needed: portlibs/ppu/{include,lib} had to be created first (normally made by earlier portlib stages). TOOLCHAIN COMPLETE: prebuilt ps3toolchain nightly-2026-06-16 + PSL1GHT master + tiny3d, all under ~/workspace/ps3dev-local.
- dcellphin BUILD COMPLETE (with workarounds, all command-line only unless noted):
  * PSL1GHT base_rules sets `LD ?= $(PREFIX)gcc`; GNU make's builtin default wins, so plain `make` linked with the HOST ld -> must pass LD=ppu-gcc.
  * Project Makefile's two-pass structure re-derives OFILES empty in the build/ sub-make (wildcard ./*.c there) -> objects compiled via the Makefile's own %.o rule in the top dir, moved into build/, link driven with OFILES="..." on the command line.
  * TITLE default "DolphinCell R&D Lab" breaks shell quoting in -DDCELL_TITLE -> built with TITLE=DolphinCell.
  * LIBS: current PSL1GHT has no -lsysmemory (dropped; not needed — no undefined refs) and tiny3d's font lib is -lfont3d (not -lfont, which is PSL1GHT's cellFont lib); LIBDIRS must point at portlibs/ppu for tiny3d.
  * Source patches applied to main.c (marked "build fix" in place): (1) forward declaration of s_cpu (used at line 140, defined at 165); (2)+(3) DrawString calls adapted to ps3libraries libfont3d's (x,y,str) signature — the code was written against a (x,y,color,fmt,...) variant.
  * `make pkg` in the project Makefile is an echo-only stub -> pkg assembled manually with ppu_rules' own steps (make_self_npdrm EBOOT.BIN, sfo PARAM.SFO, pkgfiles staging, pkg --contentid, package_finalize). Note: the SELF tools segfault on a nonexistent input path instead of erroring — that was the earlier "make_self_npdrm segfault" (a failed no-override `make pkg` attempt had removed build/dcellphin.elf); against the real ELF it works.
  * Artifacts (in src/ps3/): dcellphin.elf 1,350,132 B; dcellphin.self 120,928 B; dcellphin.pkg 190,848 B (contains USRDIR/EBOOT.BIN 119,328 B NPDRM, PARAM.SFO, ICON0.PNG, USRDIR/test.dol).
- FIRMWARE: RPCS3 v0.0.44 refuses to boot without firmware ("Missing Firmware"). Official 4.93 PUP obtained from Sony's own CDN (deu01.ps3.update.playstation.net, the link behind playstation.com's support page; HTTPS is broken through this VM's proxy, plain HTTP worked). Verified genuine before use: 206,197,916 bytes, SHA-256 158471fd834f8ea8036136b6aab43cd86c7ba73d79ca30e0af3c0fe0001cf365 (matches the published 4.93 reference hash). Saved at ~/workspace/rpcs3/PS3UPDAT.PUP, installed with rpcs3 --installfw (GUI mode under Xvfb; the --headless --installfw combo aborts — the GUI run populated dev_flash and then stayed open until the timeout).
- BOOT TEST PASSED (rpcs3 --headless dcellphin.self, 2nd run after first-boot SPRX/PPU cache build; exit was the 300s timeout killing the infinite frame loop, as expected). Exact guest TTY output captured in rpcs3-boot3 evidence (TTY.log):
    [dcell] boot M2 — scheduler + GX/RSX bring-up (DCELL001)
    [dcell] gekko PASS (fails=0) / dol PASS (entry=0x80004000 loaded=64) / disc PASS / timing PASS / sys PASS / tex PASS / efb PASS / adpcm PASS / vat PASS / dyn PASS (hash=165F8D7D) / fifo PASS / gx PASS (shader=0)
    [dcell] selftest ALL GREEN — speed work allowed
    [dcell] disc gate: PS1 sector -> ps1 (must refuse)
    [dcell] no DOL found — running built-in scheduler test
    [dcell] RSX: tiny3d console ready — selftest green
  All 12 suites pass inside the emulated PS3, same vectors as host-test. No test DOL was present on the emulated USB, so it fell back to the built-in scheduler test — expected.

## Payload test run (2026-12-06 ~01:05-01:20 EST, follow-up subagent)
Goal: boot dcellphin.self in RPCS3 with REAL GameCube programs on the emulated USB. Legal material only: repo test DOLs + Swiss (open-source, author-distributed). No commercial images.

### USB mapping (RPCS3 v0.0.44) — what RPCS3 actually said
- A `VFS:` section inside config.yml is IGNORED by this build. RPCS3.log: `VFS: VFS config missing. Using default settings. Path: /home/hatch/workspace/rpcs3/home/.config/rpcs3/vfs.yml` and it mounted /dev_usb000 to the default `$(EmulatorDir)dev_usb000/`. (First boot attempt therefore found no DOL — same "no DOL found" fallback as the earlier run.)
- Fix: wrote `vfs.yml` in the config dir:
  `/dev_usb***/:` -> `/dev_usb000:` -> `Path: /home/hatch/workspace/rpcs3/dev_usb/`
  RPCS3.log then confirms: `VFS: Mounted path "/dev_usb000" to "/home/hatch/workspace/rpcs3/dev_usb/"`. config.yml restored to its original 4 lines (Video/Audio Renderer Null) afterwards.
- Payloads staged at ~/workspace/rpcs3/dev_usb/dcell/test.dol (the app's first-choice path).

### Payload 1: repo test DOLs
- min.dol (272 B, sha256 2a5eab26…): `li r3,0x1234; stw r3,0x100(r0); b $` (spin by design).
  Guest TTY (verbatim):
    [dcell] dol: /dev_usb000/dcell/test.dol (272 bytes)
    [dcell] dol loaded: entry 0x80004000 pc=0x80004000
    [dcell] RSX: tiny3d console ready — selftest green
  Behavior: full 150 s headless run produced NO `cpu halt:` line — per main.c a halt logs immediately and stops the DOL, so the interpreter kept executing the spin loop, consuming its per-frame 8.1M-cycle quantum (gekko_run_until) every frame. Frame loop independently proven advancing in the OpenGL runs below (clear-color pulse). PASS.
- illegal.dol (268 B): `li r3,42; .word 0x10000000 (primary 4); blr`. The ROM's doc expects an ISI-illegal trap on the primary-4 word. OBSERVED instead:
    [dcell] cpu halt: blr (clean halt) (cycles=3 pc=0x00000000 r3=42)
  i.e. the current M1 core (paired-singles implemented) executes/decodes through 0x10000000 without trapping, reaches blr with LR=0 and halts cleanly; r3=42 in the halt line proves real guest register state. The ROM's trap expectation is stale vs the M1 core — reported as observed, not as designed. (The illegal-trap path itself is proven live by payload 2.)
- counter.dol: not run — same observable signature as min.dol (loads, spins, no halt line); its counter lives in guest RAM at 0x80000100, not visible via TTY.

### Cycle-counter visibility note (why no screenshot of "cycles N")
- In this build the `frame N cycles M pc … RUN` status line is drawn ONLY on the tiny3d/libfont on-screen console (main.c: the TTY frame printf exists only in the TINY3D_OFF stdout variant). Tried to capture it: ran RPCS3 with Video Renderer OpenGL under Xvfb :99 (libxtst6 .deb added workspace-locally to ~/workspace/rpcs3/syslibs for XTEST input; RPCS3's first-run Welcome dialog dismissed via XTEST clicks/keys — checkbox at measured (563,487), Continue (366,508)).
- Result: the tiny3d CLEAR renders perfectly (framebuffer pixels match main.c's pulse clear exactly: (44,42,74) and (116,42,74) = 0x2A/0x4A with red=pulse), and the GSFrame title showed "FPS: 33.05 | OpenGL | dcellphin.self" — but the libfont DrawString text does NOT render under RPCS3's OpenGL path (zoomed crops of top-left and bottom strip are uniform clear color). So the cycle counter is not directly readable in this emulator/renderer combo; payload-1 execution evidence is the TTY + no-halt + advancing frame pulse chain above. Screenshots kept in ~/workspace/rpcs3/shots/ (min_shot*.png, min_gl*.png, zooms).
- One RPCS3-side hiccup during the GL attempts: a second concurrent launch refused with "Another instance of RPCS3 is running … '/home/hatch/workspace/rpcs3/home/.cache/rpcs3/RPCS3.buf' still exists. Emulation is stopped" (stale lock from the timeout-killed first instance; removed, relaunched clean). The Welcome dialog also reappears per fresh instance (its seen-flag did not persist from the aborted instance).

### Payload 2: Swiss (emu_kidid) — first real GameCube program
- Source: official GitHub release v0.7.0 (r2174, 2026-11-20): asset swiss_r2174.tar.xz from github.com/emukidid/swiss-gc/releases; used the plain `DOL/swiss_r2174.dol` (905,800 B, sha256 cfcce5983833c0dc0d0a366e396d041170918accf6f22ad3325d40e138b484d8), NOT a disc image and not the LZ variants.
- Guest TTY (verbatim):
    [dcell] dol: /dev_usb000/dcell/test.dol (905800 bytes)
    [dcell] dol loaded: entry 0x802C7EA0 pc=0x802C7EA0
    [dcell] RSX: tiny3d console ready — selftest green
    [dcell] cpu halt: ISI-illegal 0x7C75FAA6 @0x802C7EE0 (cycles=2 pc=0x802C7EE0 r3=0)
- Boundary, decoded: Swiss executed from its real entry 0x802C7EA0 and halted at entry+0x40 after 2 cycles on word 0x7C75FAA6 = `mfspr r3, ICTC` (opcode 31, XO 339, SPR 1013 — the PowerPC 750/Gekko Instruction Cache Throttling Control register, read by Swiss's libogc-derived CPU/cache init). gekko.c case 339 implements mfspr only for XER/LR/CTR/PVR/SRR0-1/HID0-2/GQR0-7/SPRG0-3/IBAT/DBAT; SPR 1013 is unimplemented -> illegal() halt. So the wall is one step BEFORE any hardware-register access: an unimplemented SPR read in CPU init. Next fix on the core side would be modelling ICTC in the mfspr/mtspr dispatch; after that, Swiss's GX/VI/EXI hardware accesses are the expected next boundary (HW regs are currently a zero-stub per BUILD.md M2).
- RPCS3-side errors during the Swiss run: only cellAudio backend failures (VM has no audio device; cosmetic, also present in the passing runs). No PPU/cellFs errors; the halt is the guest core's own designed trap report.

### Final state
- test.dol restored to min.dol (sha256 verified). config.yml back to Null renderers. Added disk this run: ~/workspace/rpcs3/swiss 8.9 MB, ~/workspace/rpcs3/shots 620 KB, libxtst6 in syslibs (~30 KB). dcellphin source untouched.

### Payload 3: Charlize's own Animal Crossing disc image (user-supplied CISO)
- Input: ~/workspace/dcellphin-inspect/test-images/Animal Crossing (USA, Canada).ciso (31,490,624 B, supplied by Charlize in chat — her file, her test). NO commercial image was downloaded; this section covers only the user-supplied file.
- CISO layout AS FOUND IN THIS FILE (differs from the textbook header — adapted from verified facts): magic "CISO"; block size = u32 LE @0x04 = 0x200000 (2 MiB); block map starts @0x08 (1 byte/block, 1=stored); header+map zero-padded to 0x8000 where stored data begins (GAFE01 at file 0x8000, GC magic at 0x801C). There is NO total-size field in this header; total derived from the standard GC size 1,459,978,240 -> 697 blocks (last block partial, 360,448 B). Stored blocks: {0, 683..696} (15). The textbook B=0x8000 hypothesis was REFUTED empirically: under it, the DOL (disc 0x1E000) and FST (disc 0xFE500) would sit in unstored blocks; under B=0x200000 both sit in stored block 0.
- Decompressed with a small Python CISO reader (/tmp/ciso2iso.py) to: Animal Crossing (USA, Canada).iso — exactly 1,459,978,240 B.
- Output verification (all from the decompressed ISO): id GAFE01, magic 0xC2339F3D @0x1C, name "AnimalCrossing", apploader date 2002/04/10; main DOL @0x1E000 parses (entry 0x80003140, text/data sections at sane 0x80xxxxxx); FST @0xFE500 (11 entries: foresta.rel.szs, forest_1st.arc, forest_2nd.arc, famicom.arc, audiorom.img, opening.bnr, ...) — EVERY FST file's span lies inside the stored blocks (AC's files genuinely live at the disc tail, offsets 0x55xxxxxx-0x56xxxxxx, which is exactly blocks 683-696); opening.bnr starts with "BNR1". Decompression is correct end-to-end, not just header-deep.
- Disc identification (project's own disc.c, compiled unmodified into a host harness /tmp/disc_probe.c):
    ISO @0, 64 bytes   -> disc_identify = 1 (gamecube)
    ISO @0, 1 MiB      -> disc_identify = 1 (gamecube)
    CISO @0, 1 MiB     -> disc_identify = 0 (unknown)   [control: the gate does not identify the compressed container]
- BOOT BOUNDARY (exact, from source — no boot of this image was attempted or claimed):
  * No code path in the app can boot a commercial disc image today. main.c opens exactly two file kinds: a DOL executable (DOL_PATHS: /dev_usb000/dcell/test.dol, usb001, HDD USRDIR, ./test.dol) or a 2 MiB user-dumped IPL (IPL_PATHS). No .iso/disc-image fopen exists anywhere in main.c/dol.c.
  * disc_identify's only in-app uses (main.c:200,212): (a) a synthetic PS1 sector gate demo, (b) the first 64 bytes of a loaded test.dol file, solely to refuse PS1 content ("BOOT REFUSED — PS1 disc, not a GameCube DOL"). It is a refusal gate, not a disc booter.
  * If the raw ISO were renamed to test.dol it would pass the gate (identify=1, not refused) and then be parsed as a DOL header: dol.c dol_parse rejects it (section addr==0 / off+size>len -> -1, dol.c:23-31) -> "dol load FAILED (-1) — check BAT/sections". (Source-derived; not executed.)
  * The game's main DOL inside the image (disc offset 0x1E000) is never extracted: the code has no DI (DVD interface) model, no disc/FST walker, no apploader/OS HLE.
  * Even the only real-boot route (user's own IPL dump) stops ~110 instructions into BS1 at the first PI register store (0xCC003030, DSI) per BUILD.md §7 — the HW stub covers only 0x0C00xxxx pokes (gekko.c M2f); the 0xCC00xxxx device region (PI/EXI/DI/SI/AI/VI) is unmodelled, so execution halts long before any disc access could occur.
  Bottom line for payload 3: the identifier VERDICT is "gamecube" (correct), and the boot boundary is "identification only — no disc boot path exists in the app yet."

## CPU engineering pass (2026-12-06 ~01:33-01:52 EST, subagent) — ICTC -> EAR -> eciwx/ecowx -> r0; Swiss 2 -> 25 cycles, stops at the external-device window

Goal: implement the ICTC fix from the payload-test map, then iterate on small CPU
gaps only, stopping at the device wall. Helper script: `rebuild-boot.sh` in the
inspect root (recompile all 14 objects -> manual link -> make_self -> boot Swiss
in RPCS3 headless, vfs.yml mapping as before).

### Fix 1 — ICTC (SPR 1013), C + JS parity
- Dolphin treats ICTC as plain stored SPR (no side effects, reset 0). Implemented
  identically: `gekko.h` gained `uint32_t ictc;`; gekko_reset clears it; mfspr
  case 339 / mtspr case 467 handle spr==1013. JS twin (src/gc-core.js): `ICTC`
  state, reset, mfspr/mtspr cases, getState exposes `ictc`.
- Honest self-test extension (nothing weakened): gekko_selftest block M2h —
  mfspr r4,ICTC after reset == 0; mtspr ICTC,r3 (0x1234) + mfspr r5 roundtrip.
  JS self-test "ictc spr roundtrip" added (assembler mnemonics verified present).
- Host-test after: 12 suites ALL GREEN. JS self-test 16/16 (was 15/15).
- Swiss retest: halt moved from `mfspr r3, ICTC @0x802C7EE0, cycles=2` to
  `mtspr EAR @0x002C7F1C, cycles=15` — word 0x7C1A43A6 = mtspr r0 -> SPR 282.

### Fix 2 — EAR (SPR 282), C + JS parity
- SPR 282 = EAR (External Access Register): IBM AIX SPR table + the PowerPC
  750GX/750GL manual (Table 2-33) list it as a real supervisor storage SPR on
  the 750 family, mfspr/mtspr both, reset 0. Implemented exactly like ICTC
  (`ear` field, reset 0, case 339/467). JS parity: `EAR` state + cases + getState.
- Self-test M2i: reset read 0; roundtrip 0x0C0C (Swiss's own mtspr word form
  0x7C7A43A6 used as the vector's store). Host-test ALL GREEN; JS 17/17.
- Swiss retest: 15 -> 19 cycles; halt now the NEXT stub word,
  `ecowx 0x7C041B6C @0x002C7F2C` — but the run also exposed that EAR was being
  written as 0 (see Fix 3b), so this round's true blocker was twofold.

### Fix 3a — eciwx / ecowx (op31 XO 310 / 438), C core
- Semantics taken verbatim from Dolphin's Interpreter_LoadStore.cpp:
  EA = (rA==0 ? 0 : GPR[rA]) + GPR[rB]; if EAR bit 0x80000000 is clear -> DSI
  at EA; otherwise a plain 32-bit load/store through the normal MMU path
  (Dolphin comment: "eciwx/ecowx technically should access the specified
  device — we just do it instantly from ppc"). Implemented via the existing
  gekko_r32/gekko_w32 accessors (so IPL window + the sanctioned M2 HW stub
  apply exactly as for lwz/stw); EAR-off calls dsi(g,ea,"eciwx-ear-off") /
  ("ecowx-ear-off"). Cycles modeled on lwzx/stwx (3/2).
- Self-test M2j: EAR-off eciwx -> DSI (halted, exceptions>0); EAR=0x8000000C,
  ecowx r5,r4,r0 stores 0x77 to RAM 0x400, eciwx r6 reads it back.
- JS twin: NO change — the JS text-asm subset has no indexed load/store
  mnemonics at all (no lwzx/stwx), so there is no JS case to mirror; the EAR
  register storage parity (Fix 2) is in place.

### Fix 3b — r0 is a real register (root cause of the round-2 stall)
- First ecowx boot halted `DSI(ecowx-ear-off) @0x0C003000, cycles=19`: the EAR
  gate fired because EAR actually contained 0. Host probe of the stub's exact
  word stream showed why: gekko_step ZEROED gpr[0] at entry AND exit
  (`g->gpr[0]=0;` twice), and ~30 destination writes were guarded
  `if(rt!=0)` / `if(ra!=0)` / `if(rt!=0||rc)` — r0 was hardwired to 0, so
  `xoris r0,...` / `lis r0,...` / `ori r0,...` in Swiss's stub silently did
  nothing and mtspr EAR,r0 stored 0.
- On the 750 and in Dolphin, r0 is a full GPR: every destination is written
  unconditionally (verified in Dolphin's Interpreter_Integer.cpp: ori/oris/
  xori/xoris write gpr[RA] directly; addi/addis special-case only the rA
  SOURCE as 0; addic/subfic/mulli read gpr[RA] raw — matching this core's
  existing raw reads, which were left untouched).
- Fix: removed both gpr[0]=0 pins; removed the destination-write guards in
  addi/addis, addic, mulli, subfic, the logical-immediate group, the rotate
  group, D-form lwz/lwzu, X-form add/subf/neg/and/or/xor/nor/mullw/divw/
  divwu/cntlzw/extsh/extsb, mfspr, mftb, mfsr, mfsrin, mfmsr, lwzx/lwzux,
  lwarx, and eciwx. Source-side rA==0->0 rules (addi/addis, all EA math) were
  NOT touched. Update-form writebacks (`if(ra!=0)g->gpr[ra]=ea`) were left
  as-is: rA=0 in an update form is an invalid encoding, out of this pass.
- Self-test M2k: xoris r0,r3,0x8000 (0x6C608000) + ori r0,r0,0xC (0x6000000C)
  — Swiss's own words — leave gpr[0]==0x8000000C; addi r3,r0,5 still reads the
  source as 0 (gpr[3]==5); add r5,r0,r0 reads the real value (gpr[5]==0x18).
- Host-test after: 12 suites ALL GREEN (gekko PASS fails=0 incl. M2h/M2i/M2j/M2k).

### Final Swiss state (this pass)
- Rebuilt dcellphin.self (121,488 B) boots in RPCS3; in-app selftest ALL GREEN.
- Swiss executes 25 cycles (progression this pass: 2 -> 15 -> 19 -> 25):
  ICTC probe, SRR0/SRR1 + rfi into physical mode, EAR=0x8000000C, ecowx writes
  1 to 0x0C003000 (existing M2 HW stub), eciwx reads it back, then:
  `cpu halt: DSI(load32) @0x10000000 (cycles=25 pc=0x002C7F38 r3=0x0C000000)`
  on `eciwx r0, r0, r5` with r5=0x10000000 — the stub probes the external-
  interface window at physical 0x10000000.
- STOPPED HERE per the project rule: 0x10000000 is outside RAM, the IPL
  window, and the existing HW stub; whatever answers there is a device
  (external-interface/ARAM territory — the next milestone's PI/EXI/EI work).
  No stub was extended and no device was faked to force progress.
- Regression: min.dol still loads and runs on the final .self (no halt line,
  selftest green in the same boot).
- Artifacts (src/ps3/): dcellphin.self 121,488 B; dcellphin.pkg rebuilt
  193,152 B (+ dcellphin.gnpdrm.pkg finalized; EBOOT.BIN 121,616 B NPDRM;
  PKG magic verified). NOTE: .elf sizes differ from the previous run
  (1,165,458 B vs 1,350,132 B) — strip/debug-path differences in the manual
  link; the boot tests above are the judge and both payloads ran.

## Payload 4: Animal Crossing's own main DOL through the core (2026-12-06 ~01:55 EST, subagent) — measurement only, no fixes

Purpose: run the actual game code (not a disc boot — no DI/ISO path exists) by
extracting the game's main DOL from Charlize's verified ISO and loading it via
the app's normal test.dol route.

### Extraction (from the ISO header, not assumed)
- ISO header field @0x420 = 0x1E000 -> DOL offset (matches earlier analysis).
  Disc GAFE01 "AnimalCrossing".
- DOL header parsed with the correct GC layout (all offsets, then all
  addresses, then all sizes — a first attempt with per-type grouping produced
  garbage and was discarded). Sections:
    text0 0x000100 -> 0x80003100 (0x2520 B)
    text1 0x002620 -> 0x800056C0 (0xA40C0 B)
    data0 0x0A66E0 -> 0x80005620 (0x40 B)
    data1 0x0A6720 -> 0x80005660 (0x60 B)
    data2 0x0A6780 -> 0x800A9780 (0x40 B)
    data3 0x0A67C0 -> 0x800A97C0 (0x20 B)
    data4 0x0A67E0 -> 0x800A97E0 (0x6080 B)
    data5 0x0AC860 -> 0x800AF860 (0x32A20 B)
    data6 0x0DF280 -> 0x80217B80 (0x700 B)
    data7 0x0DF980 -> 0x80218BE0 (0xB40 B)
    BSS 0x800E2280 (0x13695D B); entry @0xE0 = 0x80003140 (verified == expected).
- Computed DOL length from the section table: 918,720 B (0xE04C0), extracted
  exactly that many bytes to test-images/ac-main.dol
  (sha256 e3166b15b810ff20397784fc83b2eb053db5d0c2a9e22ac2ead63a645881d150).
  Only the main DOL was extracted from the image; nothing else.

### Boot (current rebuilt dcellphin.self, RPCS3 headless, vfs as before)
Staged ac-main.dol as dev_usb/dcell/test.dol (min.dol backed up first,
restored after, sha256 2a5eab26... verified). Guest TTY, verbatim:
    [dcell] dol: /dev_usb000/dcell/test.dol (918720 bytes)
    [dcell] dol loaded: entry 0x80003140 pc=0x80003140
    [dcell] RSX: tiny3d console ready — selftest green
    [dcell] cpu halt: ISI-illegal 0x7C79FAA6 @0x8007869C (cycles=128 pc=0x8007869C r3=2148400072)
In-app selftest ALL GREEN in the same boot.

### The stopping point (decoded)
- The game code executed 128 cycles from its real entry 0x80003140, reaching
  pc 0x8007869C (inside text1), r3 = 0x800DFBC8 (a pointer into the game's
  data5 section).
- Halting word 0x7C79FAA6 decodes as: primary op 31, XO 339 = mfspr,
  RT = r3, SPR = 1017. SPR 1017 is L2CR, the L2 cache control register of
  the PowerPC 750 family (the Gekko is 750CXe-based) — early CPU/cache init
  code reading back the L2 configuration.
- gekko.c's mfspr dispatch (case 339) has no SPR 1017 case (grep: no L2CR in
  gekko.c) -> the core's designed illegal-instruction halt. Same failure CLASS
  as Swiss's original wall (unimplemented SPR read in CPU init), one register
  further along the 750 SPR map than ICTC (1013).
- NOT reached: any 0xCC00xxxx device access, any `sc` OS call, any disc/FST
  activity — the stop is pure CPU-init, ~128 cycles in.
- Per this run's orders, nothing was fixed; this is the measured boundary.
  The next core fix on the map would be modelling L2CR (stored SPR, like
  ICTC/EAR) — after which the game's init would advance to its next request.

### Final state
- test.dol restored to min.dol (sha256 verified). Source untouched this run.
  ac-main.dol kept at test-images/ac-main.dol for future passes.

## CPU pass 2: Animal Crossing startup walked forward (2026-12-06 ~02:05-02:35 EST, subagent)

Brief: iterate AC's main DOL (test-images/ac-main.dol, entry 0x80003140)
through the small CPU gaps, Swiss-pass discipline. Host-test 12 suites
ALL GREEN after every change; JS twin self-test 18/18 at the end.

### Round 1 — L2CR (SPR 1017)
- Dolphin semantics (Interpreter_SystemRegisters.cpp, read from source):
  plain stored register, no side effects, no masking; reset 0 (Dolphin
  SPR storage is zeroed at reset; MPC750 reset state = L2 disabled).
  AC's halting word sits in an SDK accessor-stub table at 0x80078674+
  (mfmsr/mtmsr/GetHID0/SetHID0/GetL2CR 0x7C79FAA6/SetL2CR 0x7C79FBA6,
  each + blr) — the read is a GetL2CR accessor, not an inline poll.
- gekko.h: `uint32_t l2cr` field; gekko.c: reset clears it; mfspr/mtspr
  cases for 1017. Self-test M2l: reset-reads-0, roundtrip of 0x80008000
  (L2E|L2IP) incl. AC's exact words. JS parity: `l2cr` state in
  gc-core.js + "l2cr spr roundtrip" test.
- AC: 128 -> 461 cycles. Next halt: ISI-illegal 0x7FA52014 @0x8007F748
  = addc r29, r5, r4 (op31 XO 10, unimplemented).

### Round 2 — XER carry family + addic/subfic CA
- One mechanism: addc(10)/adde(138)/subfc(8)/subfe(136)/addze(202)/
  subfze(200)/addme(234)/subfme(232), CA = carry-out of the full
  unsigned sum computed in 64-bit (Dolphin's SetCarry results). Also
  fixed: addic (op 12) and subfic (op 8) never set CA; addic. (op 13)
  was missing entirely — all three now architecturally complete.
  OE forms remain honest traps. Helpers xer_ca/xer_set_ca/
  cr0_from_result. Self-test M2m (6 vectors, leads with AC's word).
  JS: no carry mnemonics in the text-asm subset — no parity change.
- AC: 461 -> 521 cycles. Next halt: ISI-FPSCR op 0xFFA0004C @0x80078710
  = mtfsb1 29 (op63 XO 38; PPCTables: 38=mtfsb1, 70=mtfsb0, 134=mtfsfi,
  583=mffs, 711=mtfsf, 64=mcrfs). Bit 29 = FPSCR NI.

### Round 3 — FPSCR move group (FPSCR as stored state)
- gekko.h: `uint32_t fpscr` (reset 0). Implemented per Dolphin's
  Interpreter_SystemRegisters.cpp: mtfsb0/1 (bit = 0x80000000>>CRBD),
  mtfsfi (nibble write), mtfsf (FM-nibble copy from FPR), mffs
  (0xFFF8000000000000 | fpscr), mcrfs (nibble to CR + read-clear of
  FX|ANY_X = 0xFFF80700). Rc -> CR1 raw FX/FEX/VX/OX nibble (new
  helper cr_set_field_raw). FP arithmetic still does NOT update FPSCR
  exception/FPRF bits — documented limit, header comment updated.
  Self-test M2n (4 vectors, leads with AC's word). JS: no FPSCR
  mnemonics — no parity change.
- AC: 521 -> 5,945,084 cycles (RPCS3 count), then DSI(load8)
  @0xFFFFFFFF in a downward lbzu/stbu copy loop at 0x800034CC
  (memmove backward path) — the loop ran ~990k iterations. This was
  NOT a game fault and NOT a device wall: see round 4.

### Round 4 — THE REAL BUG: X-form RA-destination fields swapped
- Diagnosis via a host trace harness (/tmp/ac_trace.c, same portable
  core + dol_load_into): the memmove caller (OSInitFPU, lr=0x80078CD8)
  computes the length 0x24 by subf r21 = dst - src, then moves it
  with `or r5, r21, r21` (mr r5, r21) = AC word 0x7EA5AB78. Our core
  executed it as r21 = r5 | r21, leaving r5 = 0x80078F34 (a pointer)
  as the count — the copy then faithfully walked the source pointer
  off the bottom of RAM. The core's BAT/DSI behavior was correct;
  the argument was poisoned by our own decode bug.
- Root cause: in the op31 switch, the logical group (and 28, or 444,
  xor 316, nor 124) wrote gpr[rt] reading gpr[ra]; the architecture
  (Dolphin table31: FL_OUT_A | FL_IN_SB) writes the RA field and
  reads RS. Same swap in cntlzw (26) and extsh (922) / extsb (954).
  cntlzw additionally counted SET bits (popcount) instead of leading
  zeros — also fixed (Dolphin: countl_zero).
- The M1a self-test had been written against the bug: its extsh/
  extsb words (0x7C830734 / 0x7CA40774) encoded the destination in
  the RS field. Re-encoded to true field order (0x7C640734 =
  extsh r4, r3; 0x7C850774 = extsb r5, r4); test intent and expected
  values unchanged. New self-test M2o pins the whole group, leading
  with AC's exact or word. Rc on the one-line logical group still
  follows the integer group's existing no-CR0 simplification.
  JS twin is text-asm (dest named first) — correct by construction,
  no change.
- AC after fix: memmove called with dst=0x80080060 src=0x80078EDC
  n=0x24 exactly as the caller computed; OSInit then installs the
  exception-vector stubs (0x98-byte copies to 0x80000100, 0x200,
  0x300, ...). Next halt: ISI-illegal 0x7C600030 @0x8008324C = slw
  (op31 XO 24, RA-destination shift group, unimplemented).

### Round 5 — shift group slw/srw/sraw/srawi
- Cases 24/536/792/824 added verbatim from Dolphin's slwx/srwx/
  srawx/srawix: amount 0x20 bit = ">=32" (slw/srw -> 0; sraw ->
  all-sign-bits, CA = sign); sraw/srawi CA also set when a negative
  RS loses a 1-bit; Rc -> CR0. Self-test M2p (leads with AC's word
  slw r0, r3, r0 = 0x7C600030). JS: no raw shift mnemonics — none.
- AC: proceeds past 0x8008324C, finishes the vector install (slots
  through 0x80001700) and further OS init, then stops at the wall
  below. STOPPED per the pass rules (device access).

### Final AC state (this pass)
- Progression (RPCS3 cycle counts): 128 (L2CR) -> 461 (addc) -> 521
  (mtfsb1) -> 5,945,084 (runaway copy; core field bug, round 4) ->
  732,235 with sane state, final halt:
  `cpu halt: DSI(store32) @0xCC003004 (cycles=732235 pc=0x8007ACE8
   r3=4294967264)` — a 32-bit store to 0xCC003004, the PI interrupt
  mask register (PI region 0xCC003000+): the game's OS init finished
  its CPU-side setup and started programming the interrupt
  controller. That is the M3 device-model boundary. No stub was
  extended and no device was faked to force progress.
- Regressions on the final build: Swiss re-boot = identical device
  wall (25 cycles, DSI(load32) @0x10000000, selftest ALL GREEN);
  min.dol loads and runs (no halt line over a full 90 s boot,
  selftest green). In-app selftest ALL GREEN on every boot.
- Artifacts (src/ps3/): dcellphin.self 123,776 B; dcellphin.pkg
  rebuilt 195,456 B (PKG magic verified; EBOOT.BIN 123,904 B NPDRM;
  + dcellphin.gnpdrm.pkg finalized). Host-test: 12 suites ALL GREEN.
  JS twin: 18/18. test.dol restored to min.dol (sha256 2a5eab26...).
  boot-payload.sh helper added (stages any DOL + boots the current
  .self headless). Original zip untouched; only the inspect copy
  was modified.

## Device pass 3 (M3 begins): PI + boot-environment BATs + andc group + MI (2026-12-06 ~02:40-03:15 EST, subagent)

Walked Animal Crossing's main DOL forward from pass 2's wall (store to
PI INT_MASK, 0xCC003004, 732,235 cycles). Four rounds; host-test
12 suites ALL GREEN after every change; semantics transcribed from
Dolphin master source fetched this run (ProcessorInterface.cpp/.h,
MemoryInterface.cpp/.h, CommandProcessor.h for the FIFO mask) and the
GC-Forever bootrom documentation. No test weakened, no BAT/exception
check skipped, no zero-stub extended.

- Round 1 — PI register block (0x0C003000-0x0C00303F), gekko.c/gekko.h.
  INT_CAUSE stored with write-1-to-clear ack, INT_MASK plain store,
  FIFO_BASE/END/WPTR stored & 0x03FFFFE0, FIFO_RESET write-only (reads
  0; gather-pipe side effect not modeled), ERROR_CAUSE & 0x7,
  ERROR_ADDRESS read-only, RESET_CODE plain store (Dolphin's DI reset
  side effect not modeled), UNKNOWN & 0x3FF (reset 0x1FF),
  FLIPPER_REV constant 0x246500B1 (REV_C), BUS_STRENGTH & 0x07FFFFFF
  (reset 0x02492492). Reset cause 0x00010100 (RST_BUTTON|VI, Dolphin
  Init). Cause bits are set ONLY by devices via the new
  gekko_pi_set_interrupt(); software can never set one; external
  interrupt delivery is NOT modeled (MSR EE stays stored-not-honored,
  like IR/DR) — gekko_pi_pending() exposes Dolphin's
  (cause & mask) != 0 computation as state only. Routing in all six
  accessors, EA form and BAT-translated PA form (new translate_pa(),
  a RAM-bound-free mirror of gekko_translate); 64-bit accessors
  deliberately not routed (Dolphin registers no 64-bit PI handlers).
  Self-tests M3a (EA form) + M3a2 (DBAT form). JS twin: EA-form PI
  parity carved out of its HW stub + "pi register block" test (twin
  has no PA-form MMIO by its own documented scope).
  Result: AC halted IDENTICALLY (732,235, DSI(store32) @0xCC003004) —
  the PI store still did not land. Host trace (/tmp harness, portable
  core + dol_load_into) showed why: at the halt NO SPR BAT in either
  bank is valid. AC's OS init never programs a BAT; on hardware it
  inherits the bootrom's map.
- Round 2 — boot-environment BATs in dol_load_into (dol.c). A bare DOL
  on real hardware never starts from a cold CPU: BS1 programs the
  BATs and Dolphin OS inherits them (GC-Forever bootrom doc lists the
  exact configuration; BATs 0/1 are OS-reserved). The loader — our
  stand-in for that boot flow — now installs them after loading:
  DBAT0/IBAT0 80001FFF/00000002 (256MB 0x80000000->0), DBAT1
  C0001FFF/0000002A (256MB 0xC0000000->0, the write-through mirror of
  the physical map — this is what lands EA 0xCC003004 on physical
  0x0C003004), DBAT3/IBAT3 FFF0001F/FFF00001 (1MB bootrom window).
  gekko_reset stays clean; the IPL path is untouched (BS1 programs
  its own). dol_selftest extended: bootmap check (BAT values + PI
  store/read-back through the mirror) + dev-wall check (DSP
  0xCC005004 still DSIs). No aperture guard needed in the accessors:
  HW PAs (0x0C000000+) always exceed the 24MB RAM bound in
  gekko_translate, so unmodeled devices still DSI via the PA path —
  verified by the wall tests.
  Result: the PI store LANDS (guest pi_mask = 0xF0). AC: 732,266
  cycles, new halt ISI-illegal 0x7FE30078 @0x8007B020 = `andc r3,
  r31, r0` — a legal instruction the core didn't implement.
- Round 3 — andc/nand/eqv (op31 XO 60/476/284, Dolphin table31,
  RA-destination logical fields like their and/or/xor/nor siblings,
  which pass 2 fixed). Self-test M2q leads with AC's exact word
  0x7FE30078; JS twin gained the three mnemonic cases (its step() is
  a text-asm interpreter — no binary decoder exists there).
  Result: AC: 732,307 cycles, halt DSI(store16) @0xCC00401C — the MI
  IRQ_MASK register. (Old M3a2 "pi-bat-wall" vector targeted
  0xCC004004, an MI register; retargeted to the DSP block
  0xCC005004, the standing wall on that path, and dol_selftest's
  wall probe likewise — the wall moved because MI got modeled, not
  because a check was relaxed.)
- Round 4 — MI register block (0x0C004000, 0x1000 aperture),
  gekko.c/gekko.h. Dolphin's MemoryInterface is a pure register
  file: Init memsets the struct to 0; every named register is a
  plain u16 cell — protection regions 0x00-0x0E, PROT_TYPE 0x10,
  IRQ_MASK 0x1C, IRQ_FLAG 0x1E, UNKNOWN1 0x20, PROT_ADDR 0x22/0x24,
  timers 0x32-0x58, UNKNOWN2 0x5A. Unnamed offsets have no handler
  (read 0, writes ignored); 32-bit accesses decompose into the two
  u16 lanes; 8-bit writes have no handler (accepted, no effect).
  IRQ_FLAG/IRQ_MASK are plain storage: Dolphin's model never raises
  the PI MEMORY interrupt from them and protection faults are not
  enforced on CPU accesses — neither is done here (M3c asserts
  pi_cause is untouched by MI writes). Self-test M3c; JS twin MI
  parity + "mi register block" test (twin 20/20).
  Result: AC: 732,328 cycles, halt DSI(load16) @0xCC00500A
  (pc 0x8007ADDC) — a 16-bit load from the DSP register block
  (physical 0x0C00500A). CONFIRMED in RPCS3 on the final build
  (identical halt line).
- FINAL WALL: the DSP block (0x0C005000-). It is a behavior device
  (CPU<->DSP mailboxes carry data; control bits gate a second
  processor; ARAM behind it) — per the pass rules the walk stops
  here. Modeling it honestly is the next M3 step, not a register
  file. Per-round AC progression: 732,235 -> 732,266 -> 732,307 ->
  732,328 cycles. Small cycle deltas, real distance: PI programmed,
  OS interrupt init complete, MI protection/IRQ registers
  programmed — OSInit is now walking the audio/DSP init path.
- Regressions on the final build: Swiss = identical device wall
  (25 cycles, DSI(load32) @0x10000000 — its EXI/ARAM-window path
  never touches PI/MI; reported as observed). min.dol loads and
  runs a full 90 s boot with no halt line. In-app selftest ALL
  GREEN on every boot.
- Artifacts (src/ps3/): dcellphin.self 127,760 B; dcellphin.pkg
  rebuilt 199,424 B (PKG magic verified; EBOOT.BIN 127,888 B
  NPDRM; + dcellphin.gnpdrm.pkg finalized). Host-test: 12 suites
  ALL GREEN. JS twin: 20/20. test.dol restored to min.dol
  (sha256 2a5eab26...). Original zip untouched; only the inspect
  copy was modified.

## Device pass 4 (M3 continues): DSP page + AI + EXI + VI + SI + mulhw/mulhwu (2026-12-06 ~04:40-05:35 EST, subagent)

Pass 3 ended: AC at 732,328 cycles, DSI(load16) @0x0C00500A
(DSP_CONTROL) inside the OS interrupt-mask dispatcher at
0x8007AD14 (called in a loop from 0x8007B03C; per-bit cases RMW
the device mask registers). Five rounds this pass, each: Dolphin
master sources fetched as the semantic reference, host-test 12
suites ALL GREEN after the change, AC re-walked on the host trace
harness (scratch/ac-trace.c). No test weakened; the only test
edits were retargets of stub/wall probes onto the next still-
unmodeled page BECAUSE the probed device got modeled (0x0C005000
-> 0x0C006000 DI page; DSP wall probe 0xCC005004 -> 0xCC006004 in
gekko pi-bat-wall + dol dev-wall).

- Round 1 — DSP interface page (M3d), 0x0C005000-0x0C005FFF.
  Dolphin DSPManager RegisterMMIO + UDSPControl + mailbox rules.
  u16 register file: MAIL_TO (HI write sets high half, LO write
  completes + sets the full flag; CPU reads peek — consumption
  belongs to the unmodeled DSP core, so written mail stays full
  forever, truthfully), MAIL_FROM (reset empty; LO read returns
  low half + clears full; CPU writes invalid; only the missing
  DSP core can fill it — tests stage g.dsp_mail_from directly).
  DSP_CONTROL: stored mask 0x0C07 (reset/assert/halt/initcode/
  init) + mask bits (AID 0x10 / ARAM 0x40 / DSP 0x100) stored
  from CPU writes; status bits (0x08/0x20/0x80) write-1-to-clear;
  DMAState never CPU-stored; DSPReset write zeroes audio DMA
  control; reset value 0x0004 (DSPHalt). PI INT_CAUSE_DSP (0x40)
  is a LEVEL = ((control>>1) & control & 0xA8) != 0. AR regs:
  AR_INFO mask 0x007F, AR_MODE read-only (reset 1), AR_REFRESH
  mask 0x07FF (reset 156), DMA addr masks 0x03FF/0xFFE0, CNT_H
  mask 0x83FF (dir bit31). ARAM DMA runs synchronously on the
  CNT_L write: real 16 MB ARAM (heap, in gekko_t), plain byte
  copy, ARAM offsets wrap on 0x00FFFFFF, MRAM bounded by
  ram_size, registers end drained (count 0, dir kept), ARAM
  status bit + interrupt level applied in the same access.
  Audio DMA: registers only — CONTROL_LEN stored verbatim,
  enable rising edge latches source/remaining, BLOCKS_LEFT reads
  remaining-1; NO draining, NO AID (AI streaming stop line).
  Unregistered offsets read 0 / writes ignored. New tests M3d
  (reset, mail-to, mail-from, control store + W1C, AR regs,
  audio regs, not-stub, DMA to/from ARAM roundtrips, DMA irq,
  BAT form). AC: 732,328 -> 732,357. New wall: DSI(load32)
  @0xCC006C00, pc 0x8007AE2C — the dispatcher's AI case.
- Round 2 — AI registers (M3e), 0x0C006C00-0x0C006C0F. Dolphin
  AudioInterface master: four u32 regs; AI_CONTROL reset 0x42
  (AISFR 48kHz + AIDFR 32kHz raised by Init's rate setters);
  control write stores only bits 0x57, AIINT (bit3) is W1C,
  SCRESET (bit5) is a strobe zeroing the sample counter; PI
  INT_CAUSE_AI (0x20) level = AIINT && AIINTMSK after every
  write. VOLUME / INTERRUPT_TIMING stored verbatim; SAMPLE_
  COUNTER stored on write and NEVER advances (advances only
  under the streaming clock — the AI streaming stop line).
  Tests M3e (reset + BAT form, control fields, int level, regs
  verbatim, SCRESET, sub-word, not-stub). AC: 732,357 ->
  732,382. New wall: DSI(load32) @0xCC006800, pc 0x8007AE5C —
  the dispatcher's EXI0 CSR case.
- Round 3 — EXI register file (M3f), 0x0C006800-0x0C00683B.
  Dolphin EXI_Channel master: 3 channels x 5 u32 regs, stride
  0x14. STATUS write stores EXIINTMASK/TCINTMASK/CLK/CHIP_SELECT
  (+EXTINTMASK ch0/1, +ROMDIS ch0); EXIINT/TCINT/EXTINT are W1C;
  EXT is device-presence computed — no devices here, reads 0.
  Reset STATUS: ch0 0x800 (EXTINT), ch1 0x880 (EXTINT+CS), ch2 0.
  MAR/LEN/CR/IMM_DATA verbatim. PI INT_CAUSE_EXI (0x10) level =
  any channel (EXIINT&mask)|(TCINT&mask)|(EXTINT&mask). CR is
  stored verbatim INCLUDING TSTART: a TSTART write requests a
  peripheral transfer and with no device model it never runs —
  TSTART never clears, TCINT never sets (pinned by test
  exi-tstart-wall; the EXI transaction stop line, not papered
  over). Tests M3f. AC: 732,382 -> 733,277 (+895 — the
  dispatcher's full mask installation completed; execution moved
  into new code). New wall: DSI(load16) @0xCC00206C, pc
  0x80083144 — `lhz` of VI_CLOCK (a static config register:
  0=27MHz, 1=54MHz) selecting between two video-mode tables.
  NOT the beam position and not cadence.
- Round 4 — VI register page (M3g), 0x0C002000-0x0C002FFF.
  Dolphin VideoInterface master: u16-native page, u32 accesses
  decompose, u8 writes accepted with no effect. Reset = Init ->
  Preset(true) NTSC table (VTR 0x0006, DCR 0x0001, HTIM0
  0x476901AD, HTIM1 0x02EA5140, VTIM odd/even 0x000501F6 /
  0x000401F7, bursts 0x410C410C / 0x40ED40ED, INT0 0x110701AE,
  INT1 0x10010001, PICCONF 0x2828, VI_CLOCK = 1). DCR write:
  stores mask 0x03FD; RST (bit1) is a strobe zeroing all 8
  interrupt-register cells + re-evaluating interrupts, never
  stored. FB HI writes (0x1C/0x20/0x24/0x28): a set CLRPOFF bit
  (cell bits 13-15) clears POFF (bit12). Interrupt HI writes
  re-evaluate PI INT_CAUSE_VI (0x100) = any IR_INT && IR_MASK.
  Beam positions (0x2C/0x2E) read their frozen Init value 1
  forever, writes ignored — Dolphin computes them from the
  half-line counter; the generator is the cadence (not modeled).
  Offsets >= 0x80 read 0. Tests M3g. AC: 733,277 -> 733,331.
  New wall: DSI(store32) @0xCC006430 = SI_POLL.
- Round 5 — SI register block (M3h) + mulhw/mulhwu (M3i).
  Dolphin SerialInterface master (SI.cpp/SI.h): channel OUT/IN
  regs stored (a read of IN_HI/IN_LO clears the channel's RDST
  bit in STATUS + re-evaluates interrupts); POLL stored verbatim,
  reset X=492 -> 0x01EC0000; COM_CSR write stores only CHANNEL /
  INLNGTH / OUTLNGTH / RDSTINTMSK / TCINTMSK, RDSTINT/TCINT are
  W1C, TSTART latches and never completes (no devices), RDSTINT
  is DERIVED = any channel RDST bit; STATUS error bits W1C, the
  WR copy strobe is never stored; EXI_CLOCK_COUNT verbatim;
  128-byte IO buffer at 0x80 (u32/u16 claimed, u8 not — no
  Dolphin handler); PI INT_CAUSE_SI (0x08) level =
  (RDSTINT&RDSTINTMSK)|(TCINT&TCINTMSK). RDST bits never set:
  the poll engine that sets them is VI-cadence driven in Dolphin.
  Tests M3h. With SI in, AC ran past every device wall and
  halted on ISI-illegal 0x7C040016 @0x80082F30 = mulhwu (a
  compiler magic-number divide-by-65). mulhw (XO 75) + mulhwu
  (XO 11 — verified against binutils' powerpc:750 table after a
  first wrong guess of 73 failed the walk) added in mullw's
  style; tests M3i lead with AC's exact word.
- FINAL WALL — no halt. With mulhwu in, AC runs unbounded: the
  3M-step trace reached 5,049,654 cycles mid-loop; a 30M-step
  run (50,049,654 cycles) never halted and never escaped. The
  CPU is parked in an OS wait loop in the interrupt-management
  layer (function at 0x80080380, reached after OSInit and the
  early driver-init sequence completed): 0x80080580 polls bit
  (value 0x4) of the RAM word at [r31+12], 0x800803A4 polls bit
  0 of the RAM word at [r29+12]; the work fall-throughs
  (0x800803B0 / 0x80080574) executed ZERO times in 30M steps,
  the loop head executed 4,931,362 times. Both flags live in OS
  RAM interrupt-state structures; only an interrupt handler can
  set them. This core does not deliver interrupts (MSR EE
  stored-not-honored since M1), and the events behind the flags
  are the stop-line set: VI retrace cadence, SI poll completion,
  EXI transfer completion, decrementer timing. No device
  register is read inside the loop (hw_pokes stayed 0 for the
  entire walk) — this is not a stub-spin; it is the game
  truthfully waiting for asynchronous events the machine does
  not generate yet. The walk NEVER reached a DSP microcode
  upload: dsp_mail_to stayed 0x00000000 and dsp_control stayed
  0x0004 across the whole run; no ARAM or audio DMA was ever
  programmed. Next milestones, each its own pass: interrupt
  delivery + a timing source (decrementer / VI retrace
  generator), SI poll engine, EXI device models, DSP core.
- JS twin parity: AI/EXI/VI/SI blocks + mulhw/mulhwu added to
  src/gc-core.js in the established pattern (DSP parity was
  already in from round 1). Twin: 27/27 (was 21; +ai, +exi,
  +vi, +si, +mulhwu, +mulhw). One twin-only catch: viRead16
  initially lacked the C core's beam special-case (reads 1) —
  fixed, test green.
- Regressions on the final build: Swiss = identical wall
  (25 cycles, DSI(load32) @0x10000000, pc 0x002C7F38, selftest
  ALL GREEN). min.dol loads (272 B, entry 0x80004000) and runs
  a full 60 s boot with no halt line. AC in RPCS3: loads
  (918,720 B, entry 0x80003140), selftest ALL GREEN, NO cpu
  halt line over a full 90 s boot — runs until the harness
  timeout, matching the host trace exactly.
- Artifacts (src/ps3/): dcellphin.self 134,848 B; dcellphin.pkg
  rebuilt 206,528 B (PKG magic verified; EBOOT.BIN 134,976 B
  NPDRM; + dcellphin.gnpdrm.pkg finalized). Host-test: 12
  suites ALL GREEN. JS twin: 27/27. test.dol restored to
  min.dol (sha256 2a5eab26...). Original zip untouched; only
  the inspect copy was modified.

## Interrupt delivery + timing pass (2026-12-06 ~05:35-11:00 EST, subagent) — M5: MSR EE honored, DEC + TBL/TBU time base, VI retrace generator; AC's wait loop NOT served — the wall is the EXI transaction engine

Goal (pass 5 brief): honor MSR EE so a PI cause bit set + unmasked takes the 0x500 external interrupt; implement the decrementer (DEC + TBL/TBU time base) and the VI retrace generator at the documented NTSC rate — the two timing sources AC's wait loop needs. Measure honestly whether the loop breaks; stop at the next honest wall (DI / DSP core / EXI peripheral transactions). Cap ~8 rounds.

### Round 0 — what the wait loop actually polls (settles the pass-5 open question)
- Re-ran the failed objdump with the correct flags (`ppu-objdump -D -EB -b binary -m powerpc --adjust-vma=0x800056c0` — the first attempt read the DOL little-endian and produced garbage). The wait function at 0x80080380 is the OS's EXI sync-wait: it ping-pongs between two polls — `[r31+12]` bit 2 (a per-channel RAM flag, 0x80207E40+12 = 0x16, bit set) and the EXI channel's CR TSTART bit (`lwz r0,12(r29)` where r29 = 0xCC006800 = EXI0 base; `clrlwi. r0,r0,31` tests bit 0). It runs with **MSR EE = 0** (probe: msr=0x2000, FP bit only). On real hardware the transfer completes in the EXI engine and TSTART clears by itself; the sync path never needs an interrupt. Consequence recorded before any code was written: the interrupt/timing milestone is still the right build (the game will need it the moment it reaches its main loop), but it will NOT break this particular spin — the live blocker is the EXI transaction engine, a named stop-line for this pass.
- Probe evidence at the wait point (3M steps): pi_cause=0x00010100, pi_mask=0x000000F8 (MEMORY|DSP|AI|EXI|SI — **VI 0x100 is NOT unmasked**), pi_pending=0; r29=0xCC006800, r31=0x80207E40; [r31+12]=0x00000016; [r29+12] is EXI0 CR, not RAM (ram32 returns 0xDEADBEEF there).

### Round 1 — M5 core: interrupt delivery + DEC + TBL/TBU + VI retrace
- Sources: MPC750 User's Manual ch. 6 (exception priorities/entry), Dolphin Core/PowerPC/Interpreter/Interpreter_SystemRegisters.cpp (DEC/mftb/mtspr TBL/TBU) and PowerPC.cpp CheckExceptions, Dolphin Core/HW/VideoInterface.cpp (NTSC field period 8,100,000 CPU cycles = TIM_FRAME_CPU). MSR bits are Dolphin PowerPC.h values.
- `gekko.h`: new state — `dec` (SPR 22 value at last write), `dec_tb` (TB at arming), `dec_armed`, `dec_pending` (sticky underflow), `tb_offset` (mtspr TBL/TBU adjustment), `vi_next_field` (guest cycles of the next retrace). MSR/PI/VI header comments updated (EE honored now; retrace generator exists; beam still frozen at 1). `gekko_tb()` exported for harnesses.
- `gekko.c` (all after `vi_update_interrupts`, so the retrace can call it):
  - `gekko_tb()` = cycles/12 + tb_offset. TB and DEC both tick at bus/4 = 40.5 MHz = CPU cycles/12 (750 manual; matches the old mftb comment).
  - DEC arm-on-write (Dolphin reschedule-on-write): mtspr DEC stores the value + current TB and clears any pending decrementer exception; mfspr DEC returns the effective value (written − TB ticks since arming), wrapping like hardware once it underflows.
  - `gekko_take_exception()`: SRR0 = interrupted PC, SRR1 = interrupted MSR (wholesale copy — the mirror of this core's wholesale rfi), MSR clears EE|PR|FP|FE0|SE|BE|FE1|IR|DR and sets RI, NPC = vector (0xFFF00000+vector when MSR[IP] set).
  - `gekko_vi_retrace()`: sets IR_INT (0x8000) on INT0 and INT1 HI (both have IR_MASK set in the NTSC Preset) and re-evaluates the PI VI cause via vi_update_interrupts().
  - `gekko_tick()`, hooked at the end of gekko_step on every successfully executed instruction (rfi included — a pending interrupt is taken at the next instruction boundary once EE is live again, exactly as on hardware): DEC underflow → sticky pending; VI retrace every 8,100,000 guest cycles; delivery needs MSR[EE]; priority MPC750 Table 6-2 — external (5) beats decrementer (9). Taking the decrementer exception clears the pending flag; if the handler does not rewrite DEC it re-pends on the next tick, exactly like hardware.
  - mftb TBU bug fixed: it returned 0; now returns tb>>32. mtspr TBL (284)/TBU (285) move the base (tb = cycles/12 + tb_offset).
  - Self-tests M5a–M5d (before M2g): M5a external delivery (EE=1 + VI cause&mask → 0x500, SRR0 = interrupted PC, SRR1 = interrupted MSR, MSR RI set/EE clear; EE=0 → no delivery); M5b DEC underflow (DEC=5 underflows after 6 TB ticks, reads 0xFFFFFFFD, pending set) + rewrite clears pending; M5b2 DEC delivery (DEC=2 underflows at cycles 36 → 0x900, SRR0 = the interrupted nop); M5c TBL/TBU (mftb TBU reads tb>>32; mtspr TBL moves the base to 0x1002; mtspr TBU sets the high half); M5d VI retrace (reset VI cause cleared first so the only cause comes from the retrace; shortened field 120 cycles → delivery at 0x500 with SRR0 = the interrupted nop, vi_next_field advances by exactly 8,100,000, IR_INT set on both interrupt registers).
  - Two test-expectation corrections during the round (core was right both times): the clean-halt `blr` sets pc = lr&~3 = 0 (pre-existing convention), not the next instruction; and after a DEC take the pending flag legitimately re-arms because the test handler never rewrites DEC (documented in the test comment).
- Host-test: 12 suites ALL GREEN after every change.

### Round 2 — AC measurement, unforced (30M steps, host trace)
- Baseline is byte-identical to pass 4: halted=0, steps=30,000,000, cycles=50,049,654, pc=0x800803A8, loop580 hits=4,931,362, deliveries ext=0 dec=0, **VI retraces fired=6** (50,049,654 / 8,100,000 = 6.18), vi INT0 HI=0x9107 INT1 HI=0x9001 (IR_INT set on both), vi_next_field=56,700,000, pi_cause=0x00010100 pi_mask=0x000000F8 pi_pending=0, msr=0x2000 EE=0, **DEC armed=0 (the game never writes DEC in this stretch of boot)**, EXI0 CR=0x00000035 TSTART=1, flag31=0x16. The retrace generator runs and the cause sets; delivery waits on the game's mask + EE, which the game has not raised at this point in boot. The wait loop is NOT served — as predicted in Round 0. The new core changes nothing in the unforced path.

### Round 3 — forced delivery (ac-probe `force-ee`): the game's real handler runs
- The probe forces MSR EE + the PI VI mask the first time the wait loop is seen (step 411830, cycles 736,036), to prove end-to-end delivery against the game's own handler stub.
- Delivery: ext(0x500)=1, first_ext_step=411831, first_srr0=0x80080584 (the interrupted loop instruction), first_srr1=0x0000A000 — SRR0/SRR1/vector/MSR all correct.
- The stub (0x98 bytes at 0x500, disassembled in the probe) ran to completion and rfi'd to the real handler at 0x80078FD0 (the stub sets SRR0=handler, SRR1 |= IR|DR (0x30), then rfi).

### Round 4 — mfcr was implemented under the wrong primary opcode
- The handler faulted at 0x524: ISI-illegal 0x7C600026 = `mfcr r3` (op31 XO 19). mfcr/mtcrf existed only under op63 (the FP X-form) — unreachable for valid code, since op63 has no XO 19/144. Added to the op31 switch (mfcr: RT = CR, destination written unconditionally like mfspr/mftb; mtcrf: CRM mask bits 12-19 select CR fields from gpr[rt], Dolphin semantics), with a comment noting the op63 misplacement. Self-test M5e (cmpwi → mfcr reads CR0=EQ 0x20000000; mtcrf CRM=0x80 rewrites CR0 to LT 0x40000000). Host-test green.

### Round 5 — DSISR/DAR storage SPRs
- The handler then faulted at 0x80079018: ISI-illegal 0x7CB202A6 = `mfspr r25,DSISR` (SPR 18). Added SPR 18 DSISR + SPR 19 DAR as plain storage, reset 0 (Dolphin stores them; the CPU writes them on a DSI, which this core traps as a halt rather than an exception — so nothing sets them yet, and a handler reading them after a non-DSI interrupt correctly sees 0). Self-test M5f roundtrip. Host-test green.
- After this fix the forced run completes the handler with NO halt over 30M steps (see Round 6).

### Round 6 — forced delivery, full run: the handler chain never returns to the wait loop
- 600k-step and 30M-step force-ee runs agree: 1 delivery (the forced VI), stub rfi to 0x80078FD0, **no second rfi in 30M steps**. The handler at 0x80078FD0 dispatched into a chain of real OS/game functions (0x8007A9CC → 0x8005A750 → 0x8005A66C → 0x8009AED0 → 0x8005A680 → 0x8007DCDC → 0x8005A698 → 0x8007AC24 — the EXI completion routine the wait loop itself calls — → …), and the game continued executing elsewhere (pc=0x8009C8E8 at 600k steps, pc=0x800786C8 at 30M steps, lr=0x8007ABB8, no halt). It NEVER returned to the interrupted instruction 0x80080584 (return_step=-1 over 30M steps) and never re-entered the wait loop head.
- EXI0 CR still 0x00000035, TSTART=1 — the EXI transfer never completed in hardware. The game left the wait without the transfer completing.
- Honest status of this finding: the delivery mechanism is proven (correct SRR0/SRR1/vector/MSR, stub + handler + dispatch chain all execute real game code without faulting). Why the handler chain never returns to the interrupted instruction is NOT settled from here: the forced state is artificial — on real hardware the OS would not have a pending VI interrupt while EE=0 inside the EXI wait, since it unmasks VI only after EXI init — so the chain's behavior in that state may be the OS's legitimate dispatch (the dispatcher never returns to the interrupted thread in this situation) rather than a core bug. No evidence of a core bug was found (the one rfi logged is the stub's own, correct one; the handler chain's calls/returns are ordinary bl/blr). This is the open question for the next pass, not a claim either way.
- The unforced boot path — the real milestone criterion — is unchanged: the wait loop is served only when the EXI transfer completes, and that needs the EXI transaction engine.

### Regressions + artifacts
- Swiss (RPCS3, rebuilt .self): selftest ALL GREEN, 25 cycles, DSI(load32) @0x10000000, pc 0x002C7F38 — identical to every previous pass.
- min.dol (RPCS3): loads (272 B, entry 0x80004000), selftest ALL GREEN, no halt over a full 60 s boot.
- AC (RPCS3, rebuilt .self): loads (918,720 B, entry 0x80003140), selftest ALL GREEN, NO cpu halt line over a full 90 s boot — runs until the harness timeout, matching the host trace exactly.
- Host-test: 12 suites ALL GREEN. JS twin: 27/27 (untouched; parity N/A for M5 — the twin has no interrupt/DEC/timebase machinery, and none was invented for it).
- Artifacts (src/ps3/): dcellphin.self 136,272 B; dcellphin.pkg rebuilt 207,936 B (PKG magic verified; EBOOT.BIN 136,400 B NPDRM, content ID UP0001-DCELL001_00-0000000000000000; + dcellphin.gnpdrm.pkg finalized). test.dol restored to min.dol (md5 699351e02e044682c717c718cf61db0a). Original zip untouched; only the inspect copy was modified.
- Scratch kept: scratch/ac-probe.c (extended: delivery/retrace/DEC counters, EXI0 CR snapshot, post-delivery pc trace + rfi log, vector-stub disassembly), scratch/m5-debug.c (M5 assertion debugger).

### FINAL STATE
- Interrupt delivery works end-to-end (proven by self-tests M5a–M5d and by a forced VI delivery into AC's real handler stub: correct vector, SRR0, SRR1, MSR). The decrementer and VI retrace generator are real and faithful (Dolphin/MPC750 semantics, rates stated). The unforced AC boot is unchanged: 50,049,654 cycles, still parked in the EXI sync-wait at 0x80080380, TSTART=1.
- **The next wall is the EXI transaction engine** (the named stop-line): EXI0 CR=0x35, TSTART set, transfer never runs, TCINT never sets. After that, in the milestone queue: SI poll engine, EXI devices, DSP core, DI disc path. The forced-delivery open question (handler chain never returns to the interrupted instruction) rides along as a note for the next pass.

## EXI + SI pass (2026-12-06 ~08:08-09:00 EST, subagent) — M6: EXI transfer engine + SI poll engine + DI register block + sc exception + DSP reset; AC leaves the wait loop and runs unbounded to the DSP FROM-mail handshake
- Brief: the pass-5 wall was the EXI transfer engine. Trace first, then model per Dolphin's EXI/SI/DSP semantics, cap ~8 rounds, host-test green after every change, Swiss + min.dol regressions, rebuild .self + .pkg, restore test.dol to min.dol.

### Round 0 — trace: what the wait loop is actually polling (scratch/exi-probe.c)
- First wait entry at step 411821, cycles 736,019. **EXI0: STATUS=0x00000130 (CHIP_SELECT=2), MAR=0, LEN=0, CR=0x00000035 (TSTART=1, DMA=0, RW=1=WRITE, TLEN field 3 → 4 bytes), IMM=0x20000100.** EXI1/EXI2 idle. **SI: POLL=0x01EC0200, COM_CSR=0x40010301 (TSTART=1, CHANNEL=0), STATUS=0** — an SI transfer is also pending. **DEC armed=0 — the decrementer is NOT the path; skipped and documented.** MSR=0x2000 (EE=0), pi_cause=0x00010100, pi_mask=0xF8, pi_pending=0.
- Wait-loop disassembly (decisive): function 0x80080380; r29 = EXI0 base 0xCC006800, r31 = channel struct (0x80207E40). Loop head **0x80080580**: `lwz r0,12(r31)` (RAM flag, value 0x16 — bit 2 (0x4) already SET and never changes), test → branch to **0x800803A4**: `lwz r0,12(r29)` = EXI0 CR; `clrlwi.` tests bit 0 (TSTART); **if TSTART clear → 0x800803B0 → `b 0x8007AC24` (the completion routine — the exit)**. Probe counters over 3M steps (pre-engine core): loop580 hits=431,362, site 0x800803A4 hits=431,362, EXI0 CR never changed. **The loop exits when EXI0 CR TSTART clears; the RAM flag is the second poll and never moves because TCINT never sets.**
- Dolphin EXI reference (fetched from dolphin-emu/dolphin master, EXI_Channel.h/.cpp, EXI_Device.cpp): CR bit layout — TSTART bit 0, DMA bit 1, RW bits 2–3 (0=READ, 1=WRITE, 2=READWRITE), TLEN bits 4–5 (transfer length = TLEN+1 bytes). CR write handler: store CR; if TSTART: `device = GetDevice(m_status.CHIP_SELECT)` — **CHIP_SELECT 1→devices[0], 2→devices[1], 4→devices[2], anything else → nullptr → return with TSTART still set (transfer never runs)**. If a device exists: IMM — READ: `m_imm_data = device->ImmRead(TLEN+1)`; WRITE: `device->ImmWrite(m_imm_data, TLEN+1)`; READWRITE: `device->ImmReadWrite(...)`. DMA — READ: `device->DMARead(m_dma_memory_address, m_dma_length)`; WRITE: `device->DMAWrite(...)`. Then **TSTART=0**, and if `!device->UseDelayedTransferCompletion()` → `SendTransferComplete()` (STATUS.TCINT=1 + UpdateInterrupts). **Base IEXIDevice (= the None device, what every slot holds when nothing is attached): TransferByte is a no-op → ImmRead returns 0, ImmWrite discards, DMARead zero-fills guest memory, DMAWrite reads-and-discards, UseDelayedTransferCompletion()=false, IsPresent()=false.** STATUS read computes EXT from `GetDevice(1)->IsPresent()` (ch0/1; ch2 EXT=0) — so EXT reads 0 with no devices, as the core already does. Channel constructor: ch0/1 EXTINT=1; ch1 CHIP_SELECT=1. **For AC's pending transfer: CS=2 → devices[1] → None device → the IMM WRITE of 4 bytes (0x20000100) completes synchronously inside the CR write: discard data, clear TSTART, set TCINT.** (On Dolphin's default setup ch0 devices[1] is the MaskROM/IPL device, which also implements the RTC — this core has no device models, so None-device semantics are the honest model; if the OS then reads the RTC and gets 0, that outcome is the next measurement, not a reason to invent an RTC.)
- Dolphin SI reference (fetched from dolphin-emu/dolphin master, SI.h/SI.cpp/SI_Device.cpp/SI_DeviceNull.cpp/VideoInterface.cpp): IN_HI layout — INPUT0 bits 24–29, INPUT1 16–23, INPUT2 8–15, INPUT3 0–7, **ERRLATCH bit 30, ERRSTAT bit 31**. POLL — VBCPY bits 0–3, EN0–EN3 bits 4–7, Y bits 8–15, X bits 16–25 (Init: X=492). COM_CSR — TSTART bit 0, CHANNEL bits 1–2, CALLBEN 6, CMDEN 7, INLNGTH bits 8–14, OUTLNGTH bits 16–22, CHANEN 24, CHANNUM 25–26, RDSTINTMSK 27, RDSTINT 28, COMERR 29, TCINTMSK 30, TCINT 31; length fields convert via `((field-1)&0x7F)+1`. STATUS — per channel (NOREP = bit 3 of each channel byte = 0x08<<(ch*8)): UNRUN/OVRUN/COLL/NOREP (W1C), WRST, RDST (RDST bit = 0x20000000 >> ch*8); WR bit 31 strobe (sends OUT as command to all devices, clears WRST bits). **`UpdateDevices()` is the poll engine:** per channel `device->GetData(in_hi, in_lo)` → Success: RDST bit set; ErrorNoResponse: SetNoResponse (NOREP bit) + fallthrough to NoData handling; NoData: ERRLATCH preserved-then-set — net effect for a no-data poll: **ERRSTAT=1 and ERRLATCH=1 in IN_HI, RDST stays clear**; then UpdateInterrupts (RDSTINT derived = any RDST). **CRITICAL CORRECTION (verified from SI_DeviceNull.cpp): `CSIDevice_Null::GetData` returns `DataResponse::ErrorNoResponse` (NOT NoData) and `CSIDevice_Null::RunBuffer` returns −1.** So a no-device poll sets **NOREP + ERRLATCH + ERRSTAT** (STATUS image 0x08080808 for all 4 channels; IN_HI 0xC0000000). COM_CSR write: on TSTART runs RunSIBuffer — **for a None device RunBuffer returns −1 → the transfer is rescheduled forever and TSTART never clears** (the OS's own timeout is what ends an SI probe with no device) — the core's store-and-never-complete COM_CSR behavior already matches; only the poll engine was missing. Dolphin schedules SI polls from the VI half-line counter (NUM_HALF_LINES_FOR_SI_POLL = 15; first sampling at vsync, then every POLL.X lines) — this core has no line counter (beam frozen at 1), so **one poll per VI retrace is the documented approximation**, per the brief's "wired to the VI retrace generator."

### Round 1 — EXI transfer engine
- `exi_run_transfer` added in gekko.c (forward declaration of static `dsi()` added near the top of the file); CR write stores v, then if TSTART runs the transfer synchronously, Dolphin-exact: invalid CS → no transfer, TSTART stays; None device → IMM READ zeroes IMM, IMM WRITE discards, IMM READWRITE no-ops, DMA READ zero-fills via gekko_w8, DMA WRITE reads-and-discards via gekko_r8, DMA RW 2/3 no data movement (Dolphin release path), then TSTART clears, TCINT sets, exi_update_interrupts. DMA fault → dsi(g, mar+i, "exi-dma") + return (halt reason precise). gekko.h EXI comment updated; M3f `exi-tstart-wall` comment corrected (assertion unchanged — its CR=0x0D has CS=0 → still never runs).
- **M6a self-tests added** (after M5f): exi-ac-transfer (AC's exact values: STATUS 0x130, IMM 0x20000100, CR 0x35 → CR reads 0x34, TCINT set, no PI level with TCINTMASK=0), exi-tcint-level, exi-imm-read-zero, exi-dma-read-zero, exi-dma-write-discard, exi-cs4-completes, exi-cs3-never-runs, exi-imm-readwrite. **One test-authoring bug found and fixed: the DMA CR vectors were swapped — DMA READ (TLEN=3) = 0x33, DMA WRITE = 0x37** (0x37 has RW bit 2 set = WRITE; the implementation was right, the vectors were wrong). Host-test ALL GREEN after the fix.

### Round 2 — SI poll engine
- `gekko_si_poll` defined in the SI block (forward declarations for it and si_update_interrupts added as needed), called from `gekko_vi_retrace` after the VI interrupt work. Per channel: NOREP bit set in si_status (0x08<<(ch*8)), IN_HI |= 0xC0000000 (ERRLATCH+ERRSTAT), then si_update_interrupts (RDSTINT stays 0). gekko.c SI header comment + gekko.h SI comment updated (incl. the RunBuffer −1 correction).
- **M6b self-tests added:** si-poll-norep (direct gekko_vi_retrace call: STATUS 0x08080808, all four IN_HI 0xC0000000, RDSTINT 0, no PI SI cause), si-poll-repeat (idempotent), si-poll-in-read, si-poll-tick (retrace inside gekko_run_until with vi_next_field=120 polls SI too). Host-test ALL GREEN.
- **JS twin parity:** `exiRunTransfer` + CR-case wiring and `siPoll()` added to src/gc-core.js with comments updated (twin has NO retrace generator, so siPoll is callable-but-untriggered — same documented gap as M5's interrupt machinery); two twin tests added ("exi transfer engine", "si poll engine"); existing twin EXI test still passes (its CR=1 has CS=0). **Twin: 29/29** via node scratch/gc-test.js.

### Round 3 — rebuild + decisive measurement
- `rebuild-boot.sh` → **dcellphin.self 137,648 B**; Swiss regression in RPCS3: **25 cycles, DSI @0x10000000, guest selftest ALL GREEN** — unchanged.
- **STALE-BINARY INCIDENT (recorded so it is never trusted again):** the first exi-probe rebuild (Dec 6, 13:12) produced a binary that strings-verified to contain ZERO occurrences of "exi-dma" — it lacked the engine, and its two runs falsely showed the OLD behavior (CR=0x35, loop580=431,362). A fresh rebuild (strings-verified, count 1) and the instrumented build (scratch/exi-probe-dbg, temporary fprintf in the CR case, gekko.c restored from /tmp/gekko.c.bak afterwards — the working gekko.c has NO instrumentation and the T macro is silent again) agree exactly. **Lesson: verify a rebuilt harness binary actually contains the new code (strings) before trusting its measurements.**
- **DECISIVE MEASUREMENT (verified, two independent binaries): AC LEAVES the 0x80080380 wait loop on its FIRST iteration** — halt at step 411,862, cycles 736,083; loop380/loop580/site3a4 hits = 1 each; EXI0 CR first=last=0x34 (TSTART=0), STATUS 0x138 (TCINT set), IMM 0x20000100; RAM flag changed 0x16 → 0x14. **New wall: DSI(load32) @0xCC006024 at pc=0x80079068.** Post-exit trace (new harness scratch/p6-trace2.c, 41 steps): wait prologue → loop head → flag bit set → 0x800803A4 reads CR=0x34 → exit branch 0x800803B0 → `b 0x8007AC24` (completion stub: mfcr/rlwinm/mtcrf/rlwinm/blr) → back at 0x800803B4, remaining flag checks pass → 0x800804F4 clears flag bit 1 (stw) → `b 0x80079060`: `lis r3,0xCC00; addi r3,r3,0x6000` → 0x80079068 `lwz r0,36(r3)` = **DI_CONFIG read** → DSI (DI block unmodeled).

### Round 4 — DI register block
- Dolphin reference fetched from dolphin-emu/dolphin master: DVDInterface.h/.cpp (the files are named DVDInterface, NOT DI — the DI.h/DI.cpp URLs 404'd) and ProcessorInterface.h. **Semantics:** registers at 0x0C006000, size 0x28 — 0x00 STATUS (UDISR: BREAK 0, DEINTMASK 1, DEINT 2, TCINTMASK 3, TCINT 4, BRKINTMASK 5, BRKINT 6; write stores masks+BREAK — mask 0x2B — and DEINT/TCINT/BRKINT are W1C-only, a write of 0 leaves them), 0x04 COVER (UDICVR: CVR 0 = drive state, never CPU-stored; CVRINTMASK 1 stored; CVRINT 2 W1C), 0x08/0x0C/0x10 CMD_0/1/2 plain stored, 0x14 DMA_ADDR (GC write mask ~0xFC00001F), 0x18 DMA_LEN (write mask ~0x1F), 0x1C CONTROL (UDICR: stored = val & 7; TSTART → ExecuteCommand), 0x20 IMM_BUF plain stored, 0x24 CONFIG read-only (writes invalid). **Reset (Dolphin Init): STATUS 0, COVER 1 (cover open — no disc attached; "Disc Channel relies on cover being open when no disc is inserted"), CMD/MAR/LEN/CONTROL/IMM 0, CONFIG 1 (CONFIG field = 1, "Disable bootrom descrambler").** UpdateInterrupts: PI INT_CAUSE_DI = **0x04** (confirmed from ProcessorInterface.h; also confirms SI 0x08, EXI 0x10, AI 0x20, DSP 0x40, MEMORY 0x80, VI 0x100) level = (DEINT&DEINTMASK)|(TCINT&TCINTMASK)|(BRKINT&BRKINTMASK)|(CVRINT&CVRINTMASK).
- **Implementation (gekko.c/gekko.h):** GC_DI_BASE 0x0C006000 / GC_DI_SIZE 0x28 defines; stale "stay unmodeled" comments in the AI + EXI define blocks corrected; state fields `di_status, di_cover, di_cmd[3], di_dma_addr, di_dma_len, di_control, di_imm_buf, di_config` added to gekko.h with the full semantics comment; di_update_interrupts / di_cell_read / di_cell_write / di_read / di_write added after the SI block (u32-native: sub-word reads are lanes, sub-word writes no effect); reset values in gekko_reset; **di_read/di_write wired into all 12 dispatch sites** (6 read + 6 write — EA and PA forms of r32/w32/r16/w16/r8/w8, inserted after the si_read/si_write lines). **CONTROL TSTART = the wall:** the write stores val & 7 and never completes (TCINT never sets) — the DI command engine (disc reads from an attached volume) is deliberately NOT built; no disc is attached (this core loads a DOL directly, the drive holds no disc). M3a2 `pi-bat-wall` retargeted 0xCC006004 → **0xCC008000 (CP block)** with comment updated (same precedent as M3c/M3d retargets; assertion unchanged in strength).
- **M6c self-tests added:** di-reset (incl. BAT-form CONFIG read at 0xCC006024 = 1 — the exact AC read), di-status-store (write 0xFFFFFFFF → 0x2B), di-status-w1c, di-cover, di-cmd-verbatim, di-dma-masks (addr 0x03FFFFE0, len 0xFFFFFFE0), di-control-tstart-wall, di-config-ro, di-int-level, di-subword, di-not-stub.
- **Test fallout (all test-authoring, core right each time):** `hwstub` (M2f) retargeted to **0x0C006028** (just past the DI page, still unmodeled) with comment updated; `di-cover` W1C sub-case expectation corrected to 0x00000001 (writing 0x04 clears CVRINT AND stores CVRINTMASK=0, leaving only CVR=1); `di-control-tstart-wall` stages `g.di_status=0` first (the preceding W1C test leaves di_status=0x54); `dol` suite dev-wall retargeted 0xCC006004 → **0xCC008000** (CP wall) with the comment updated, exactly like the M3a2 fix.
- **JS twin DI parity:** diReset/diRead32/diWrite32/diUpdateInterrupts + dispatch hooks in all 6 accessors + a "di register block" test; twin HW stub test retargeted 0x0C006000 → 0x0C006028 (same reason as the C hwstub). **Twin: 30/30.** Host-test 12 suites ALL GREEN.

### Round 5 — rebuild + measure past DI
- Probes rebuilt + strings-verified (exi-dma count 1). p6-trace2 safety cap raised 412500 → 420000 (the halt sits past the old cap); vector dump added (reads the 0x500/0x900/0xC00 vectors + r0/r3/r4/msr at the halt).
- **DI_CONFIG read returns 1, the function returns, the wait function returns r28=1, and the caller proceeds.** A SECOND EXI sync transfer ran (loop380 hits=2; exi0_cr last=0x02 — a DMA READ completed, status 0x08 TCINT set). **New halt: step 413,728, cycles 738,774, pc=0x80079BB0, reason sc (HLE syscall).**
- Trace to the sc: the second EXI transfer was a DMA READ of 128 bytes into RAM 0x81000000; the function at 0x80079B84 (r3=0x81000000, r4=128) runs a `dcbf` cache-flush loop (op31 XO 86, 4 iterations of 32 bytes) and then executes `sc` (0x44000002). Vectors at the halt: 0x80000500 = 7C9043A6 808000C0, 0x80000900 = same, **0x80000C00 = 7D30FAA6 612A0008 — the game installed a real handler at the System Call vector** (same mtspr/ori stub shape as its 0x500/0x900 vectors). Registers at the sc: r0=0x00000002, r3=0x81000080, r4=0x00000004, msr=0x00000002.

### Round 6 — sc: System Call exception (MPC750 vector 0xC00)
- `case 17` (sc) no longer halts with "HLE syscall". It now takes the System Call exception via the existing `gekko_take_exception(g, 0xC00u)`: **SRR0 = the instruction AFTER the sc** (next, 0x80079BB4 — per the 750 manual, unlike interrupts where SRR0 is the interrupted instruction), SRR1 = MSR, MSR clears EE|PR|FP|FE0|SE|BE|FE1|IR|DR and sets RI, jump to the game's own 0xC00 vector handler. No HLE, no faked return — the handler dispatches on r0 itself.
- **Return-value trap found and fixed:** the first version returned 0 from the case; `gekko_run_until` stops stepping on r<=0, so the game stranded at the vector and the M6d test failed. Standalone probe scratch/sc-dbg.c proved the mechanism correct (sc → 0xC00 → handler sets r3 → rfi → 0x4 → marker → blr halt, srr0=0x4, exceptions=1); the fix is `return 1` (not halted — the handler runs next step), with the reason in the comment.
- **M6d self-test added:** sc-exception (sc at 0x0, handler at 0xC00 `li r3,0x1234` + rfi → r3=0x1234, r4=0x77, srr0=0x4, exceptions==1). Host-test ALL GREEN.
- **JS twin gap documented (not invented):** the twin is an assembler-level lab with no exception machinery at all — no SRR/MSR, no rfi, no sc — so the sc exception cannot be expressed there; noted in the SI-block comment as the same gap class as M5's interrupt machinery. Twin stays 30/30.

### Round 7 — DSP reset is self-clearing
- Post-sc trace: the game's 0xC00 handler is a 7-instruction no-op stub (mtspr / ori r10,r10,8 / mtspr / isync / sync / mtspr / rfi) — **the sc is a sync call, not a service dispatch**; it returns to 0x80079BB4 and the game proceeds. Then DSP init: `sth 0x43` to **0x0C005012 — AR_INFO, NOT AR_REFRESH** (Dolphin's DSP.cpp enum: AR_INFO 0x5012, AR_MODE 0x5016, AR_REFRESH 0x501A; the earlier "AR_REFRESH" reading was wrong); DSP_CONTROL = 0x08AC, then read-modify-write sets bit 0 → 0x08AD; poll loop 0x80079918–0x80079920 (`lhz` DSP_CONTROL, `rlwinm.` extracts bit 0, `bc` while set) — **the game waits for DSP_CONTROL bit 0 (DSPReset) to clear**.
- Dolphin DSP.h/DSP.cpp (fetched from master): UDSPControl comment **"Write 1 to reset and waits for 0"**; DSP_CONTROL_MASK = 0x0C07; the masked bits' read-back comes from the DSP emulator's ReadControlRegister, NOT the stored register; the write handler zeroes the audio DMA control on a reset write.
- **Model:** DSPReset is SELF-CLEARING in this core — there is no DSP core to take time resetting, so the reset completes synchronously in the write: the stored image keeps bit 0 clear, and the reset's CPU-visible side effects land at once (audio DMA control zeroed — Dolphin's handler — plus the DSP's mailboxes and any in-flight ARAM DMA count cleared, as a hardware reset clears the DSP's state). The DSP core itself — microcode execution, mailbox consumption, FROM-mail replies — is still unmodeled and remains the wall after the reset. (A timed clear would invent a duration with no source; "never clears" would fabricate a reset that never completes, which is false on hardware — the reset always completes. Same reasoning class as the EXI None-device synchronous completion.)
- **Test correction (not a weakening):** `dsp-control-store` wrote 0x0D47 (bit 0 set) and expected read-back 0x0D47 — that encoded the pass-4 assumption that bit 0 stores verbatim. Corrected to **0x0D46** (exact-value assertion, same strength, now matching the documented contract), with the reason in the comment.
- **M6e self-tests added:** dsp-reset-self-clears (AC's exact pair: 0x08AC → read 0x0804, 0x08AD → read 0x0804), dsp-reset-side-effects (staged mail + audio ctrl + ARAM cnt all cleared by a 0x0001 reset write, control reads 0). Twin: dspWriteControl updated identically + "dsp reset self-clears" test (AC's pair). **Twin: 31/31.** Host-test ALL GREEN.

### Round 8 — final measurement: AC runs unbounded to the DSP FROM-mail handshake
- Probes rebuilt + strings-verified; .self rebuilt (139,248 B). **AC runs UNBOUNDED: 3M steps, halted=0, cycles=3,965,042, pc=0x80079A0C.**
- Path after the DSP reset (p6-trace2, cap raised to 500000): FROM-mail drain loop at 0x80079930 (1 iteration — FROM mail is 0/empty at reset, so it exits immediately); **ARAM DMA setup #1** (stwu: MMADDR_HI 0x0100, ARADDR_HI 0, CNT_HI 32 — the 32-bit stores decompose into u16 lanes across the DSP page, so the CNT_LO lane write triggers the transfer: **32 bytes, MRAM 0x01000000 → ARAM 0**); DSP_CONTROL DMAState poll (1 iteration, exits); **TB delay loop at 0x80079994** (mftb subroutine at 0x8007F710, subf, cmpwi 0x892 = 2194 TB ticks ≈ 54 µs, 4387 iterations — a pure timebase delay, no device needed); ARAM DMA setup #2 (same values via stw — re-initializes the addresses, so the end state shows one 32-byte advance); DSP_CONTROL ack writes (load/rlwinm/store-back sequences clearing status bits); then the spin at **0x80079A00–0x80079A0C (639,970 hits each)**: `lhz r0,0(r30)` = **MAIL_FROM_HI (0x0C005004)**, two rlwinm tests, `bc` back — **the game waits for the DSP's init reply via the FROM mailbox, and with no DSP core the FROM mail stays 0 forever**.
- End state: dsp_control=0x0000, mail_to=0, mail_from=0, aram_mm=0x01000020, aram_ar=0x00000020, aram_cnt=0 (drained), audio_ctrl=0, exi0 cr=0x02 status=0x08.
- **The DSP core is the next real wall** (round cap reached at 8): it must consume the TO mail / run the 32 bytes of init code copied to ARAM 0 and write a FROM-mail reply. Building it means a 16-bit DSP interpreter + the DSP microcode path — a major new subsystem, not a register tweak. After that, in the milestone queue: EXI devices (a real IPL/RTC model), SI transfer completion for real devices, DI disc path (command engine + ISO reads), GX→RSX graphics, dynarec for speed.
- Side note: the pc-hist probe needed **32MB RAM** — GC RAM is 24MB; a 16MB allocation DSI'd at 0x8100007F (the end of the EXI DMA buffer at 0x81000000 + 128). The exi-probe already used a big enough RAM; the new probe was fixed to match.

### Regressions + artifacts
- Swiss (RPCS3, rebuilt .self): selftest ALL GREEN, 25 cycles, DSI(load32) @0x10000000, pc 0x002C7F38 — identical to every previous pass.
- min.dol (RPCS3): loads (272 B, entry 0x80004000), selftest ALL GREEN, no halt over a full 60 s boot.
- AC (RPCS3, rebuilt .self): loads (918,720 B, entry 0x80003140), selftest ALL GREEN, NO cpu halt line over a 25 s boot — runs until the harness timeout, matching the host trace exactly.
- Host-test: 12 suites ALL GREEN after every change. JS twin: 31/31 (DI + DSP-reset parity added; sc is a documented twin gap — no exception machinery there).
- Artifacts (src/ps3/): dcellphin.self 139,248 B; dcellphin.pkg rebuilt **210,896 B** (PKG magic 7f504b47 verified, EBOOT.BIN 139,376 B NPDRM, content ID UP0001-DCELL001_00-0000000000000000, package_finalize run — it finalizes dcellphin.pkg in place; build/pkg/ staging reused from pass 5, incl. its PARAM.SFO. NOTE: dcellphin.gnpdrm.pkg 206,528 B is STALE from pass 4/5 — package_finalize does not produce it, and the current artifact is dcellphin.pkg). test.dol restored to min.dol (md5 699351e02e044682c717c718cf61db0a). Original zip untouched; only the inspect copy was modified.
- Scratch kept: scratch/exi-probe.c (EXI/DI wait-state snapshots), scratch/p6-trace2.c (post-exit trace, cap 500000, exception-vector + register dump at halt), scratch/sc-dbg.c (sc mechanism debugger), scratch/pc-hist.c (top-PC histogram + device state, 32MB RAM).

### FINAL STATE
- AC no longer waits on EXI: the transfer engine + SI poll engine + DI register block + sc exception + DSP reset are all modeled and proven by the game's own code running past them. The unforced boot now runs unbounded (3M steps, no halt) through OS init, two 32-byte ARAM DMAs, and a timebase delay, to the DSP FROM-mail handshake at 0x80079A00.
- **The next wall is the DSP core** (mailbox consumption + microcode execution + FROM-mail reply). Nothing installs on her PS3 until she says so.

## DSP core pass (2026-12-06 ~10:30-14:50 EST, subagent) — M7: the GameCube DSP interpreter; AC passes the FROM-mail handshake and runs unbounded in its OS loop

- Brief: build the DSP core (interpreter) so the DSP executes uploaded microcode and answers the CPU's mail. Dolphin's DSP implementation is the reference; honest self-tests; never weaken a test; never fake a reply. R&D report: ~/workspace/research_notes/gamecube-dsp-core-rnd-20261206-1403/report.md. Dolphin master sources vendored for reference in scratch/dolphin-dsp/ (DSPCore, DSPMemoryMap, DSPHWInterface, DSPTables, DSPAccelerator, all Interpreter/*.cpp, DSPStacks, HW/DSP, HW/DSPLLE, DSPHLE ROM ucode).

### What AC actually uploads (traced in the host harness, pass-6 end state + this pass)
- AC's DSP init is the INIT-bit path, NOT the IROM handshake: DSP_CONTROL writes 0x08AC (INIT+HALT set) -> ARAM DMA x2 -> INIT cleared (1->0 fall) -> HALT cleared. The INIT fall copies 0x1000 bytes from main RAM physical 0x01000000 to IRAM 0; RAM there holds a 128-byte boot block the game copied from its own data at 0x800DF980 (ARAM[0..32] holds its first 32 bytes from the earlier DMA).
- The uploaded block, disassembled: JMP 0x0010; vectors 0x0002-0x000E are JMP->RTI stubs; clears SR interrupt enables; warm-up IROM-read BLOOP + dummy DMEM loops; at 0x0028 waits for the DSP->CPU mailbox to be free, posts FROM mail 0x80544348 (SI @0xFFFC #0x0054; SI @0xFFFD #0x4348), HALTs at 0x0032. The CPU spin at 0x80079A00-0x80079A0C checks only the MAIL_FROM_HI full flag (r30=0xCC005004, mask 0x8000), then consumes via MAIL_FROM_LO, sets HALT, and starts a second DSPInit phase (control write 0x08AC + reset pulse at 0x80079A24). The reply is produced by EXECUTING the uploaded code — nothing staged.

### The core (new files src/ps3/dsp_core.c ~2,100 lines + dsp_core.h; dsp_table.h generated from Dolphin's DSPTables by scratch/gen-dsp-table.py: 230 main + 25 ext templates in Dolphin table order, 120 main + 25 ext handler ids)
- State: ar/ix/wr[4], st[4], cr, sr, prod l/m/h/m2, ax l/h[2], 40-bit ac[2] (int64), pc, 4 stacks x 32, exceptions, IRAM 0x1000 words @0x0000, IROM 0x1000 @0x8000, DRAM 0x1000 @DMEM 0x0000, COEF 0x800 @DMEM 0x1000 (read-only, zero-filled — the real coefficients are a Nintendo dump this project does not ship), IFX page @DMEM 0xF000, accelerator state. Reset vector 0x8000; reset SR 0x0A00, WR all 0xFFFF.
- Decode: 65536-entry first-match LUT (Dolphin DSPTables order — first match wins, NOT most-mask-bits) + 256-entry ext LUT, built once. Extended opcodes execute FIRST into the write backlog, then the main op, then ApplyWriteBackLog (Dolphin's non-PRECISE mode: backlog overwrites). Dispatch switch generated by scratch/gen-dispatch.py (hand-writing it glitched twice with duplicate cases; generated version verified: 120 main + 25 ext ids).
- Semantics transcribed from the Dolphin sources, incl.: modern SR map (carry 0x0001, ovf 0x0002, arith-zero 0x0004, sign 0x0008, over-s32 0x0010, top2bits 0x0020, logic-zero 0x0040, sticky-ovf 0x0080, int-enable 0x0200, ext-int-enable 0x0800, MUL_MODIFY 0x2000, SET40 0x4000, SET15/MUL_UNSIGNED 0x8000 for MULX only — duddie's map is wrong above bit 3 and was NOT used); SET40 saturating ACM reads; CLRP magic (prod l=0, m=0xFFF0, h=0x00FF, m2=0x0010); address-wrap arithmetic copied exactly (not modulo); LOOP/BLOOP counters unsigned; stacks push-old-then-increment, depth 32; exceptions vector = n*2, exception 7 taken regardless of INT_ENABLE; HandleLoop called after every step (its own guards decide) instead of Dolphin's static Analyzer gating — documented simplification.
- IFX: mailboxes bound to gekko_t's dsp_mail_to/dsp_mail_from with Dolphin's merge rules (WriteMailboxHigh merges + CLEARS bit31; WriteMailboxLow merges + SETS bit31; ReadMailboxHigh peeks; ReadMailboxLow clears bit31 after read); DMA via DSCR/DSBL (write to DSBL triggers when AMDM==0)/DSPA/DSMAH/DSMAL, ctl&3 = 0 DMEM<-RAM, 1 DMEM->RAM, 2 IMEM<-RAM, 3 IMEM->RAM, length in BYTES, BE bytes <-> u16 words; DIRQ (0xFB write bit0) raises the PI DSP cause through the existing level model; accelerator transcribed (format bits: size 0-1, decode 2-3, gain 4-5; addresses masked 0x3FFFFFFF/0xBFFFFFFF) with its byte memory = gekko_t.aram (documented approximation — Dolphin's host-memory resolution could not be fully resolved from fetched sources; only matters once AX runs).
- Clean-room boot ROM (src/ps3/dsp_irom.h, 262 words, HALT-filled to 0x1000; source scratch/bootrom.ds, assembled by the validating scratch/dsp-asm.py): implements the DOCUMENTED IROM protocol (DSPHLE ROM.cpp behavior) — posts 0x8071FEED at reset; command mail 0x80F3xxxx then one parameter mail: A001 RAM address, A002 IRAM length (bytes), B002 DMEM length, C002 IMEM word address, D001 start PC -> DMA + jump; any other mail while awaiting a command is answered 0xFEEE0000|(mail&0xFFFF). No Nintendo bytes anywhere — original code implementing a documented protocol.

### Wiring (gekko.c/gekko.h/Makefile/rebuild-boot.sh)
- gekko.h: struct named gekko_tag (dsp_core.h forward-declares it), embeds dsp_state_t dsp + INIT_CODE deadline + DSP cycle bookkeeping; gekko_dsp_raise_irq declared. gekko.c: gekko_reset calls dsp_init_state; dsp_write_control keeps the pass-4/6 image merge + reset side effects (mailboxes cleared, audio DMA control zeroed — existing tests assert these) and then calls dsp_control_transition(g, old_core, new_core) with 0x0C07-masked values; dsp_read16 runs a 72-step DSP slice before mailbox reads (offsets 0x00-0x06) and auto-clears INIT_CODE at offset 0x0A once cycles >= deadline; gekko_tick accumulates CPU-cycle deltas and runs dsp_run(rem/6) (DSP = 81 MHz = CPU/6) with a 100000-step per-tick cap + time-warp guard, before interrupt delivery. dsp_core.c added to BOTH host-test compile lines, the PS3 object list, and rebuild-boot.sh (OBJS + link line).
- DIVERGENCE (noted, not hidden): Dolphin's mailbox slice runs on HI reads only and only when an accumulator exceeds DSP_MAIL_SLICE=72; ours runs 72 steps on every mailbox read (HI and LO). Ours is a superset that cannot starve the core; left as-is because the AC path is proven with it. JS twin: dsp.js is an ARAM + AX-mixer MODEL with no interpreter — a different kind of model, so no twin parity was forced; the twin is untouched this pass and still passes 31/31.

### Bugs found and fixed (~3 fix rounds)
1. Spurious external interrupt (core bug): the boot ROM vectored into IRAM HALT at 0x000E before posting mail — dsp_check_external_interrupt pended exception 7 on every dsp_run because SR_EXT_INT_ENABLE is set at Initialize. Dolphin gates this via external_interrupt_waiting (consumed-once flag set by DSPLLE only when CR_EXTERNAL_INT is written). Fix: gate on the stored image's DSP_CR_EXTERNAL_INT bit (asserted until consumed — behaviorally equivalent for our flows).
2. Mailbox flag leak in the boot ROM (ROM bug): CMBH bit15 IS the full flag, so a parameter mail's high half reads back with 0x8000 merged in (a RAM address 0x00040000 arrived as 0x80040000 -> DMA from zeros). Protocol convention: parameter address = mail & 0x7FFFFFFF. Fix: andi $ac0.m, #0x7FFF in p_addr; ROM regenerated.
3. Self-test vector bugs (test bugs, core was right): LRI $ac0.m/$ac1.m are 0x009E/0x009F (ACM0=0x1E, ACM1=0x1F), not 0x009A/0x009B (AXH0/AXH1); SET40 is the SRBITH-group opcode 0x8F00, not SBSET (SBSET's field covers only SR bits 6-13).

### The dsp-control-store reconciliation (the one gekko-suite failure)
- M6e's third clause (write 0x0004 after 0x0D47, immediate read == 0x0004) was written in the pre-core model, when clearing INIT did nothing. With the core live, that write is an INIT 1->0 fall, and Dolphin's Interpreter::WriteControlRegister (fetched, local copy scratch/dolphin-dsp/DSP/Interpreter/DSPInterpreter.cpp:221) answers a fall by setting CR_INIT_CODE in the returned register until the clear deadline (~130 fake-timebase ticks; "Clearing CR_INIT immediately sets CR_INIT_CODE, which gets unset a bit later"). DSPLLE::DSP_WriteControlRegister returns ReadControlRegister(); HW/DSP.cpp substitutes the core's mask bits (0x0C07) into the stored image. SDSP::Reset (DSPCore.cpp:183) sets only pc + wr — it does NOT clear control_reg, so no faithful reading makes the immediate read 0x0004.
- Resolution (documented in the test): the clause now advances g.cycles += 100000 past the INIT_CODE deadline before the read — the same pattern as dsp-initcode-clear — and asserts the same exact value 0x0004, under the new name dsp-control-store-initfall with the reason in the comment. The transient itself is asserted by dsp-init-copy and is genuinely observed by AC's own DSPInit poll (below). No assertion was weakened; the pre-core clause was measuring a hardware event that did not exist when it was written.

### Self-tests (suite 13, dsp_selftest — all PASS)
- dsp-reset-state, dsp-irom-boot-mail (mail_from == 0x8071FEED produced by executing the ROM; ROM parks in mail_wait), dsp-irom-handshake (full 0x80F3 A001/C002/A002/B002/D001 sequence; staged task posts 0xDCD10000 by executing), dsp-vec-bloop (ac0 == 0x50000), dsp-vec-callret (ac1 == 0x12340000), dsp-vec-set40 (ac0 == -2147483648), dsp-vec-extbacklog (word 0x8160: ac0 == 0xBEEF, ar0 == 0x0101 — ext-before-main + backlog-wins), dsp-init-copy / dsp-init-mail / dsp-initcode-clear (INIT-bit boot through the real MMIO path with AC's boot-mail program shape: mail_from == 0x80544348, produced by execution).
- Host-test: 13 suites ALL GREEN after every change (final state). JS twin: 31/31 (untouched).

### DECISIVE MEASUREMENT — AC passes the DSP wait (host harness, scratch/ac-trace.c rebuilt with dsp_core.c, strings-verified)
- Control trace: step 440114 INIT falls (0x0804 -> 0x0404, INIT_CODE set by the transition); step 441285 the game's poll read auto-clears INIT_CODE (0x0404 -> 0x0004); step 441290 HALT clears (0x0000) — the DSP runs AC's uploaded 128-byte block; step 442192, CPU at the spin (pc=0x80079A00), control -> 0x0004: the DSP posted 0x80544348 and HALTed itself (only the core sets that bit). The CPU consumes the mail (LO read; mail_from reads 0 at end) and proceeds: step 442201, pc=0x80079A24, second DSPInit phase writes control -> 0x0804. The wait that was infinite in pass 6 completes ~900 CPU steps after HALT clears; by step 450,000 (cycles 780,142) the game is executing library code at 0x80003434+.
- Long run (scratch/pc-hist.c, 200M steps): halted=0, cycles=381,096,090, no DSI, no new device wall. Hot loop: 0x8007AC24-0x8007AC6C (mfmsr/rlwinm/mtmsr interrupt disable/restore helpers, ~1.16M hits each) calling the mftb helper at 0x8007F700-0x8007F770; the ac-trace ring shows repeated excursions through the 0x900 decrementer vector into the handler code at 0x8007A38C-0x8007A424 (SPRG save/restore shape). THE GAME IS IN ITS OS SCHEDULER/IDLE LOOP, taking timer interrupts — there is no next stopping point yet in the pass-1-6 sense. DSP end state: control=0x0804 (the second init phase stands armed: INIT+HALT set), mail_to=0, mail_from=0 (consumed), aram counters advanced 0x20. What has NOT happened yet: the second phase completing / a real task (AX) load — on hardware that is driven by later game progress (frame/audio startup), which needs VI/GX progress this core doesn't render yet.

### RPCS3 verification (rebuilt .self)
- Swiss: selftest ALL GREEN (the guest gekko suite initially showed the same dsp-control-store failure — same fix), 25 cycles, DSI(load32) @0x10000000, pc 0x002C7F38 — identical to every previous pass.
- AC: loads (918,720 B, entry 0x80003140), selftest ALL GREEN, NO cpu halt line over a full 150 s boot — runs to the harness timeout, matching the host trace.
- min.dol: loads (272 B, entry 0x80004000), selftest ALL GREEN, no halt over 60 s.

### Artifacts + regressions
- src/ps3/: dcellphin.self 154,384 B; dcellphin.pkg rebuilt 226,048 B (PKG magic 7f504b47 verified; EBOOT.BIN 154,512 B NPDRM, content ID UP0001-DCELL001_00-0000000000000000; make_self_npdrm + pkg + package_finalize, build/pkg/ staging reused incl. PARAM.SFO; dcellphin.gnpdrm.pkg remains the STALE pass-4/5 file — not produced by this procedure). Host-test 13/13 ALL GREEN; JS twin 31/31. test.dol restored to min.dol (md5 699351e02e044682c717c718cf61db0a). Original zip untouched; only the inspect copy was modified.
- Scratch kept: scratch/dsp-tools.py (extractor/disassembler — decode picks most-mask-bits, for reading only), scratch/dsp-asm.py (validating assembler), scratch/gen-dsp-table.py, scratch/gen-dispatch.py, scratch/bootrom.ds, scratch/dolphin-dsp/ (vendored Dolphin reference sources).

### FINAL STATE
- The DSP core is real: AC's own uploaded boot microcode executes on it, posts its genuine reply 0x80544348, and the game leaves the mailbox wait it was parked on since pass 6 and runs unbounded (200M steps / 381M cycles, no halt) in its OS loop with decrementer interrupts firing. The IROM handshake path is also live and self-tested (0x8071FEED -> task staged -> 0xDCD10000) for the task loads that come later.
- Next walls, in expected order: the second DSPInit phase / first real task load (AX audio) once the game asks for it, then GX->RSX graphics (the game still renders nothing), EXI devices (real IPL/RTC), SI transfer completion for real devices, DI disc path, dynarec. Nothing installs on her PS3 until she says so.

## Verification + adoption pass 8 (2026-12-06 ~11:37-12:05 EST, subagent) — M8 DI engine + M8+ CISO + M8++ streaming, built by Charlize on Perchance, handed back and adopted after independent verification

### Origin
Charlize took the pass-7 source snapshot to Perchance, built M8/M8+/M8++ there (DI command engine modeled on Dolphin's DVDInterface::ExecuteCommand; CISO reader in the disc module; file-backed streaming volumes + PS3 backend in main.c), verified via Godbolt + the JS suite, and handed back `dcellphin-handoff_0_ov9g.zip` (HANDOFF_NOTE.md + scratch/CURRENT_TASK.md inside; copies filed at scratch/handoff-dec6/). Her note stated plainly what she had NOT done: `make host-test` on a local gcc and the ps3toolchain rebuild. This pass did both, plus RPCS3 end-to-end.

### Diff (handoff tree vs our pass-7 tree)
- Differing files (10): src/ps3/gekko.c, src/ps3/gekko.h, src/ps3/disc.c, src/ps3/disc.h, src/ps3/main.c, src/disc.js, src/gc-core.js, src/README.md, src/SPEC.md, src/ps3/BUILD.md. index.html and main.pjs identical.
- NO regressions: every pass-7 file she didn't need to touch is byte-identical (dsp_core.c/.h, dsp_irom.h, dsp_table.h, host_test.c, dol.c, sys.c, fifo.c, Makefile, testrom/min.dol — md5-verified). Her gekko.c contains our pass-7 dsp-control-store-initfall test verbatim — her adoption claim verified, not trusted. Her tree lacks only our build artifacts (.self/.pkg/.elf), which are rebuilt below.
- Test-change judgment: the ONLY test of ours she removed is `di-control-tstart-wall`, which asserted TSTART never completes (TCINT never sets). That behavior no longer exists because the engine now completes commands — the legitimate kind of change. It is replaced by `di-control-tstart-engine` plus 22 new DI/CISO/stream tests (di-attach, di-read-discid, di-read-sector, di-read-oob, di-ciso-*, di-stream-*, di-request-error, di-seek, di-invalid, di-detach, ...). The JS `di register block` test asserts MORE than before (ctl=6/DEINT + Inquiry words + stream/CISO words). No assertion anywhere was relaxed; several got stricter.
- All other "ours-only" diff lines are the old M6 wall comments/doc paragraphs her M8 text supersedes.

### Verification of her tree BEFORE adoption (extracted fresh to /tmp)
- `make host-test` (gcc 13.3, her tree): **13 suites ALL GREEN**, exit 0 — gekko (with all 23 new DI tests), dol, disc (CISO + stream checks folded in), timing, sys, tex, efb, adpcm, vat, dyn, fifo, gx, dsp. Warnings under -Wall -Wextra are the pre-existing ones (adpcm.c is byte-identical to ours; gekko.c's arith_rc warning is in pass-7 code) — her Godbolt "zero warnings" claim does not reproduce under this gcc, but no warning is in her new code paths' logic and none is an error.
- JS suite (node, window-shim harness, GCSuite.runAll): OVERALL PASS — cpu 31/31, disc 15/15 (ours was 6/6; hers adds the CISO/stream checks), all other module CRCs identical to our baseline run of the same harness.

### Adoption
- The 10 differing files were copied into this tree file-by-file; our build-log.md preserved (this section appended). Host-test re-run on the adopted tree: 13/13 ALL GREEN.

### The one real bug this pass found — in main.c, disclosed, fixed, re-verified
- RPCS3 staged boot printed `di: staged /dev_usb000/dcell/game.ciso (CISO bs 2097152, 0MB)`. The 0MB was a tell, not a printf quirk (a padded 70MB CISO on the streaming branch printed `70MB` correctly in the guest): in BOTH staged branches of di_attach_volume (CISO line ~204 and raw line ~230), `disc_file_close(&s_disc_file)` runs BEFORE `gekko_di_attach_*` — and disc_file_close zeroes `d->len`, so the attach was called with **len 0**. The staged bytes were read correctly, but the core was told the volume is empty; any DI read against it would have DEINT'd BlockOOB. Her host tests could not catch this: main.c is not in host_test (she syntax-checked it only), and her worker probe wired the attach by hand with the correct length.
- Fix (marked "pass-8 fix" in place, both branches): capture `uint64_t flen = s_disc_file.len;` before the close and pass flen to the attach + the log print. Nothing else in her code was touched.
- Rebuilt and re-proved in the guest: `di: staged /dev_usb000/dcell/game.ciso (CISO bs 2097152, 30MB)`, AC full 90 s boot, no halt.

### RPCS3 end-to-end (rebuilt .self, vfs /dev_usb000 -> ~/workspace/rpcs3/dev_usb)
- AC + real CISO staged at /dev_usb000/dcell/game.ciso (first path in main.c's list): guest TTY shows the staged line (above), selftest ALL GREEN, AC loads (918,720 B, entry 0x80003140), NO cpu halt over 150 s (pre-fix build) and 90 s (fixed build) — at least as far as pass 7.
- AC + padded 70MB CISO: guest TTY `di: streaming /dev_usb000/dcell/game.ciso (CISO bs 2097152, 70MB, 512KB cache)` — the streaming branch (file + 512KB cache window + cached header) engages on the guest; no halt over 90 s.
- Independent host probe (this pass, /tmp/di-probe.c, adopted core + REAL CISO attached at full length): at step 7,293,313 AC stages DI cmd0=0x12000000 (Inquiry); at step 7,293,321 TCINT completes it — MAR 0x207340->0x207360, LEN 0x20->0, err=0 — and the Inquiry triple (0x00000002, 0x20060526, 0x41000000) is physically present in RAM at 0x207340. Matches her M8 probe numbers exactly. The game then ran 60M steps / 113,748,083 cycles, no halt, ending in the OS idle loop (pc 0x8007A390, decrementer handler) — pass-7 state or better.
- Honest limits: in 60M steps AC issued ONLY the Inquiry — no DiscID/sector reads were issued by the game in this window, so those paths rest on the C selftests (synthetic volumes) + her worker's real-data probe (DiscID -> 0x47414645 etc.), which this pass did not independently reproduce against the real image through the engine. main.c logs no DI-command lines, so guest-side Inquiry completion is inferred from the staged line + no-halt + the host probe, not read off the TTY. The guest `disc PASS` selftest does not exercise disc_file_open's ftell path (it sets len manually) — the staged/streaming guest boots above are the actual evidence for the file backend.

### Regressions + artifacts
- Swiss (fresh build): selftest ALL GREEN, 25 cycles, DSI(load32) @0x10000000, pc 0x002C7F38 — identical to every prior pass. min.dol: loads (272 B, entry 0x80004000), ALL GREEN, no halt over 60 s. test.dol restored to min.dol (md5 699351e02e044682c717c718cf61db0a). The staged game.ciso was removed from dev_usb afterward (rig left as found).
- Artifacts (src/ps3/): dcellphin.self 162,512 B; dcellphin.pkg REBUILT 234,176 B (PKG magic 7f504b47 verified; EBOOT.BIN 162,640 B NPDRM, content ID UP0001-DCELL001_00-0000000000000000; make_self_npdrm + pkg + package_finalize, build/pkg/ staging reused incl. PARAM.SFO; staged test.dol in pkg = min.dol, md5-verified). dcellphin.gnpdrm.pkg remains the stale pass-4/5 file. Original handoff zip untouched; nothing installed on Charlize's PS3.

### FINAL STATE
- The DI command engine is real and adopted: Inquiry completes against an attached volume with Dolphin drive-state/error semantics; CISO and raw images attach from memory, file-staged (<=64MB), or streamed (>64MB, 512KB cache) through one tested layer. AC's boot now has a working disc drive behind it for the reads it will issue as it progresses.
- Next walls unchanged: second DSPInit phase / first AX task, GX->RSX graphics, EXI devices (RTC), SI completion for real devices, dynarec. Nothing installs on her PS3 until she says so.

## Pass 9 (Dec 6, 2026) — Her GX handoff (M9a/M9b/M10) verified + adopted; the local long run their note asked for

Charlize's Perchance side handed back `dcellphin-handoff__1__0_rsh3.zip` (HANDOFF_NOTE.md + CURRENT_TASK.md + RUN-38r.txt inside; copies filed at scratch/handoff-dec6-gx/). Claims: M9a GX sync core (CP/WPAR/FIFO decoder, BP/PE sync, EFB clear, copy-to-XFB), M9b software rasterizer, M10 IPL handoff (dol_apply_ipl_handoff), DI engine made asynchronous with Dolphin latency (145,800 cycles non-reads / 291,600 reads, TSTART latch + gekko_di_poll), DI staged-CISO reads chunked to 1KB windows, host-test 15/15. This pass verified all of it, adopted it, rebuilt, and ran the local long run their Godbolt harness could not finish.

### Diff (their tree vs our pass-8 tree)
- NEW (5): src/gx_raster.js, src/ps3/gx.c, src/ps3/gx.h, src/ps3/gx_raster.c, src/ps3/gx_raster.h. Plus the three handoff note files at zip root.
- DIFFERING (16): index.html (Raster lab panel + suite count 13->14), src/README.md, src/SPEC.md, src/dol.js, src/gc-core.js, src/suite.js, src/ps3/BUILD.md, src/ps3/Makefile, src/ps3/dol.c, src/ps3/dol.h, src/ps3/gekko.c, src/ps3/gekko.h, src/ps3/gx_rsx.c, src/ps3/gx_rsx.h, src/ps3/host_test.c, src/ps3/main.c.
- NO source regressions: every pass-8 source file exists in their tree; ours-only files are build artifacts (.self/.pkg/.elf/.o), build-log.md, and the two helper scripts. All files they didn't touch are byte-identical (dsp_core, disc, sys, tex, efb, adpcm, vat, dynarec, fifo, testrom, pkgfiles).
- Notable changes judged on their merits: (1) DI went ASYNC in both twins — pass 8's engine executed synchronously on TSTART ("300us latency NOT modeled" was our documented gap); theirs latches the command and completes it from gekko_di_poll/diPoll after the Dolphin latency, with selftests asserting the latch state before completion ("no TCINT yet: 145800 cycles out"). Stricter, more faithful. (2) gx_rsx's gx_init renamed gx_rsx_init (the new gx.c owns gx_init) — main.c updated to match. (3) dol.js twin: BSS zero moved BEFORE section loads (apploader order; AC's .sdata lives inside the BSS range).
- Test-change judgment: host_test.c only ADDS (gx_core_selftest + gx_raster_selftest RUN lines). suite.js only ADDS the raster row. In gekko.c exactly ONE test was removed: `pi-bat-wall` (BAT-path write to 0xCC008000 must halt) — replaced by `wpar-live` + `cp-live`, which assert strictly more (WPAR page accepts the write with no halt and no stub poke, reads back 0 across the page, CP status reads idle 0x0C, PE token reads 0). The wall moved because the device got modeled — the legitimate kind, same precedent as passes 3 and 8. 15 new gekko tests (async-DI latch set, di-ciso-bulk-id/bulk/span/detach locking tests, wpar/cp live tests); dol handoff selftests ok5/ok6/ok7 (synthetic CISO NTSC, raw PAL VI=1, detached/bad-magic no-op with drive state untouched). Nothing anywhere was relaxed.
- Clean-room: no embedded data blobs in the new files (gx_raster.c is 86KB of code); the handoff function publishes only bytes read from the attached image.

### Verification of their tree BEFORE adoption (extracted fresh to /tmp)
- host-test: **15 suites ALL GREEN** (gekko, dol — with handoff-ciso/raw/noop ok — disc, timing, sys, tex, efb, adpcm, vat, dyn, fifo, gx, gx-core [draws=1 verts=3 copies=1 errs=0], gx-raster [tris=1 pix=42240], dsp). Run via the Makefile's primary host-test target with CC=gcc.
- DEFECT FOUND in their Makefile (not silently fixed; their file adopted as-is): the host-only FALLBACK host-test target (used when PSL1GHT is unset — i.e. a plain PC, exactly the "make host-test on any PC" their note promises) omits gx_raster.c from its file list, so it fails at link with undefined gx_raster_selftest/gx_raster_draw. The PSL1GHT-branch target has the file and links. One-line fix owed by her side: add gx_raster.c to the fallback target. (With the toolchain env set but default CC, the primary target also fails — ppu-gcc defines __PPU__, pulling tiny3d.h without the portlibs include path; CC=gcc is the correct host invocation.)
- Warnings: their "zero warnings" Godbolt claim does not reproduce under this gcc — gx.c/gx_raster.c add -Wmisleading-indentation style warnings (clamp one-liners). No errors; no warning is in a logic path.
- JS suite (node, window-shim, GCSuite.runAll on their tree): OVERALL PASS — cpu 31/31, disc 15/15, raster 26/26 (new), all other modules pass.

### Adoption
- The 21 differing/new source files were copied into this tree file-by-file; our build-log.md preserved (this section appended); handoff notes filed at scratch/handoff-dec6-gx/. Host-test re-run on the merged tree: **15/15 ALL GREEN**.

### THE LONG RUN (host harness, merged tree, real CISO — the run their note begged for)
- Harness (/tmp/longrun.c + /tmp/diagrun.c, gcc -O3 -fno-strict-aliasing -fwrapv, same flags as their probes): gekko_init (24MB RAM) -> dol_load_into(ac-main.dol) -> gekko_di_attach_ciso(real 31,490,624 B CISO, staged in memory) -> dol_apply_ipl_handoff -> gekko_run_until in 50k-cycle quanta. Handoff rc=1, drive state 6->1 synthesized, RAM 0 = "GAFE" from the image. (Their probe38r amalgam was not in the zip — it lives on their side — so this run is the merged-tree equivalent against the FULL real image, strictly more complete than their synthetic 25.3MB volume.)
- FIRSTGX (criterion a): **26,800,223 cycles** — GXInit FIFO traffic, 54 WPAR bursts / 1,726 B drained. Init traffic only; draws come later.
- Boot proceeds exactly as their probes mapped: Inquiry + DiscID (drive 1->0 through the real command path, di_err=0 throughout), audiorom stream lands in ARAM (nonzero-sample count 124,117/262,144, stable), 2.5s-timer wake, placeholder draws begin (~1.28B cycles).
- THE REL LOAD COMPLETES — the thing Godbolt could never finish: 992B DI reads (di_dma marching through 0x017FFAE0, len 0x3E0) stream foresta.rel.szs, the Yaz0 decode loop (0x8006C400-0x8006C700) runs hot, and between the 4B- and 5B-cycle diagnostic dumps the ARAM nonzero-sample count jumps 139,725 -> **218,548** (~83% of ARAM) — the decoded REL is in ARAM. (Read counting note: TCINT rising-edge sampling undercounts during back-to-back streaming — it saw 67 edges — because the bit is not cleared between all completions; the di_dma progression + ARAM fill are the trustworthy meters. Their ~5,900-read estimate is consistent with 5.87MB / 992B.)
- THE NEXT WALL (new, named exactly): after the decode completes (~5B cycles), the game stops issuing DI reads entirely and never takes the link step. Final state, frozen identically from 5B to 12B cycles across two runs: CPU parked in the OS idle loop (pc 0x8007E18C), DI idle (di_ctl=0x2, di_complete_at=-1, di_err=0, drv=0, last di_dma=0x017FE600 len 0), DSP alive in its boot-task loop (pc 0x0031-0x0036, 1,158,567,664 steps by 7B, unknown_opcs=0, ctl=0x0950 — second DSPInit phase still armed, mail_from=0x00000064), VI frames presenting (copies 707 by 7B and climbing 1/frame, clears == copies). No halt, no error, no exception anomaly. Neither side has been past this point before: their probe lineage also never completed the REL load (38k ended "still loading, draws=0"; 38o/38p were +221KB into REL), so the post-decode gate is unexplored territory, not a regression. What the game waits on here (a DSP-side signal, an EXI/SI completion, a thread wake our scheduler doesn't deliver) is the next diagnostic target — thread/semaphore-level tracing, not another blind long run.
- Criterion (b) — first frame: NOT claimed. EFB->XFB copies complete every frame from ~1.28B cycles, but the rasterizer has written **zero pixels in 12B cycles** (rast_pix=0 lifetime): of 431 draw commands, 335 triangles were dropped by the rasterizer (drop counter; trivial reject/cull/clip-empty) and the rest wrote nothing, so every copied frame is the EFB clear color. A PNG of a clear frame would be a false release trigger, so no first-frame.png was produced (the one degenerate copy at 1.28B cycles had bp_dst=0/vi_tfbl=0 — GXInit placeholder — and its dump was deleted). Two open GX questions for her side, with counters as evidence: (i) why does the rasterizer drop ALL of AC's real triangles while its synthetic selftest triangle rasterizes (42,240 pix)? — XF projection/viewport latch or clip logic on real game state is the suspect; (ii) the post-decode wait above may itself be downstream of the game never seeing a drawn frame.

### RPCS3 regressions (rebuilt .self)
- Guest selftest: ALL GREEN (dol line shows the new handoff-ciso/raw/noop checks). Swiss: 25 cycles, DSI(load32) @0x10000000, pc 0x002C7F38 — identical to every prior pass; ipl handoff correctly skipped (no volume). min.dol: loads (272 B, entry 0x80004000), ALL GREEN, no halt over 60 s. test.dol restored to min.dol (md5 699351e02e044682c717c718cf61db0a, verified in dev_usb and in the pkg staging).

### Artifacts
- src/ps3/: dcellphin.self 201,632 B; dcellphin.pkg REBUILT **273,280 B** (PKG magic 7f504b47 verified; EBOOT.BIN 201,760 B NPDRM, content ID UP0001-DCELL001_00-0000000000000000; make_self_npdrm + pkg + package_finalize; build/pkg/ staging reused incl. PARAM.SFO; staged test.dol = min.dol). Growth vs pass 8 (234,176 B) is the GX core + rasterizer. dcellphin.gnpdrm.pkg remains the stale pass-4/5 file. Original handoff zips untouched; nothing installed on Charlize's PS3.

### FINAL STATE
- M9a/M9b/M10 are real and adopted: the GX core decodes AC's FIFO stream, the IPL handoff boots the game from its disc image, DI is asynchronous with Dolphin latency, and AC now boots from disc, streams and Yaz0-decodes its full REL into ARAM — further than any prior run on either side.
- Next walls, in order: (1) the post-REL-decode wait (game idles with everything error-free; needs thread-level tracing), (2) the rasterizer dropping all real triangles (rast_pix=0 with drop=335), (3) the Makefile fallback-target one-liner her side owes, then the standing list (AX task, EXI devices/RTC, SI completion, dynarec). Nothing installs on her PS3 until she says so.

## Pass 10 — the post-REL-decode stall, dissected (thread/semaphore-level diagnostic)

### Method
- Instrumented COPY of the merged pass-9 tree in /tmp (trace hooks added to gekko.c / dsp_core.c: exception deliveries, DSP mailbox post/consume/read, ARAM DMA, full thread-table + device freeze dumps at 5.5B cycles, periodic probe samples). The merged tree itself was NOT modified. Host harness, real CISO, main.c's boot order (dol_load_into -> di_attach_ciso -> dol_apply_ipl_handoff). Stall reproduced identically: REL/archive load completes, draws stop at 431 (~4.24B cycles), then frame-flip idle forever.
- One instrumentation bug caught and corrected during the pass: the first MAIL_TO hook landed after a `break;` (dead code) and reported zero CPU->DSP sends; the DSP-side consume log proves the sends happened (below). No conclusion rests on the broken hook.

### The idle loop itself (brief item 1)
- pc 0x8007E18C is the OS scheduler's idle loop (entered from the run-queue dispatch at 0x8007E188 region): it restores MSR[EE] and polls exactly ONE address — **0x80218950, the OS ready-queue bitmask** (SDA2-0x7AB0) — branching back to the idle entry while it reads 0. It makes no OS calls and polls no device register. The CPU is not waiting on hardware; it is waiting for ANY thread to become ready.

### OS thread state (brief item 2)
- Full OSThread walk at the stall (queues at 0x80207458): **all 32 priority ready queues are EMPTY; 11 threads exist and every one is WAITING on a message queue.** No thread is runnable, none is suspended on a semaphore/mutex (every wait is an OSReceiveMessage-family queue wait), and no wait has a timeout armed.
  - Boot/default thread (prio 18): waits on queue 0x8021A684, called from the REL module's main function (REL 0x80407C4C via DOL thunk 0x8006011C -> wrapper 0x8007BD48).
  - Prio 23 (display/frame thread): waits on queue 0x80227620 for the VI frame-counter message — and DOES wake every frame (below).
  - Prio 16: waits inside the wait-for-VI-counter-change function (DOL 0x80088740), called from the REL's per-frame function (REL 0x80408770).
  - Prio 0 worker: waits on queue 0x800DEFA8 (1-slot; receives work-descriptor pointers, caller 0x8007146C).
  - Prio 7: queue 0x800DECA8 (caller 0x8006D75C). Prio 6: queue 0x800DE580 (caller 0x80066174). Prio 8: queue 0x800DE410+ (caller 0x80067BE8).
  - SDK driver threads, all in their normal idle receives: DVD prio 13 (0x80018E90) and prio 15 (0x800192C8), PAD prio 14 (0x8001A410), plus three REL-created heap threads (prio 13 @0x812F3620 on its own queue 0x812F35E8, prio 17 @0x812F4CE8, prio 10 @0x812F50F8).
- Correction to pass 9's framing: **the REL module IS loaded and linked, and has been running since early in the boot** (module PCs appear in the executed-PC histogram by the 2.0-2.5B window; its main function ran its init calls and settled into its receive loop; its worker threads were created; its per-frame PAD-copy/state-machine function 0x80408750 cycles every frame). The link step was taken long before the archive finished. What never happens is the first scene start — a different, later gate than pass 9 assumed.
- The frame cadence is alive at the stall: probe samples show the VI retrace counter (0x80218A50) and the display thread's expected counter (0x802186CC) advancing in lockstep — 557/557 at 4.5B, 619/619 at 5.0B, 681/681 at 5.5B — frame messages post and are consumed every frame. The frame threads wake on schedule and find no work. "A thread that never wakes" is therefore false as a root cause: the wake sources work; the game's task graph simply has no runnable work and no producer with anything to post.

### Interrupt state (brief item 3)
- Run totals: 10,279 external interrupts delivered. Cause histogram: DI 6,669; DSP/ARAM 1,888; **PE_FINISH 1,045 (delivered — the GX finish path works; a missing GX-finish interrupt is eliminated)**; VI 676; plus exactly 2 decrementer deliveries in the whole run (the game times itself off VI, not DEC; no OSAlarm is outstanding at the stall).
- At the freeze: PI cause = 0x00010000 (only the always-set RST bit). Per-device check: DI ctl=0x2 (TCINT acked, no pending), DSP status clear, VI INT2/INT3 clear, PE token/finish none pending. **Nothing is pending-but-masked and nothing is enabled-but-never-raised.** External interrupts continue after the stall at ~185 per 500M cycles (VI retraces + PE token/finish from the per-frame flip) — the interrupt system is alive and serviced every frame.

### The DSP lead (brief item 4)
- Complete mailbox ledger for the whole run — ALL traffic happens in one burst at ~48.74M cycles: IROM posts 0x8071FEED; the game posts 0x88881111; the CPU sends 0x000D5620, 0x000D55E0, 0x001A9740 (task-load parameters — all three consumed by the DSP); the DSP posts 0x80000062 and 0x80000064 (both read by the CPU). After that: **total silence in both directions for 5.45B cycles.**
- The resident DSP program's main loop (IRAM 0x0031-0x0036, decoded against Dolphin's DSPTables) is the standard wait-for-CPU-mail poll: CLR $ac0 / CLR $ac1, read CMBH, ANDCF 0x8000 (mailbox full flag), loop while unset. **The DSP is waiting for the NEXT CPU mail** — in this protocol the per-frame audio mail the CPU sends only after the game starts its audio flow. The DSP owes the CPU nothing: it consumed the final parameter and posted its final ack, which the CPU read.
- The "second DSPInit phase still armed" (ctl=0x0950) is the standing post-init register image, not an unfinished step: the DSP demonstrably completed both phases (it executed the uploaded program and answered the handshake). AI state agrees: PSTAT=0 (playback never started), audio DMA armed (src=cur=0x000ECF40, rem=0x46) and never drained — the audio start is downstream of the same gate as everything else, not an independent suspect.
- ARAM DMA completion signaling: every ARAM DMA in the run was MRAM->ARAM (the archive store); the last one completes at 4,053,545,555 cycles, the same moment DI traffic ends. **Zero ARAM->MRAM DMAs were ever issued** — no decompress-out request exists, so no ARAM completion is owed to anyone. Completion interrupts (cause 0x10040) were delivered 1,888 times across the run, and the game ran ~25 more frames past the final DMA — delivered and consumed.

### EXI / SI state
- EXI transfers complete synchronously in our model (TSTART clears, TCINT sets): the status 0x08 on channel 0 at the freeze is that benign TCINT leftover, no transfer is pending, and status reads mask EXT=0 — the game sees NO device in the slot, exactly what unattached hardware reports. SI: all channels NOREP, no controller ever responded. The game probed both buses and got the answers empty hardware gives.

### Hypotheses, tested and eliminated in the open
1. Missing interrupt — ELIMINATED (cause histogram + freeze-state check above; PE finish, VI, DI, DSP/ARAM all demonstrably delivered; DEC has nothing outstanding).
2. Unsignaled semaphore — ELIMINATED as a modeling gap: there are no semaphore waits at all; all 11 waits are message-queue receives, all queues empty because no producer thread has work. The wait graph is internally consistent — no count is stuck.
3. DSP mail never posted — ELIMINATED, and inverted: the DSP posted everything its protocol requires; the unposted mail is the CPU's next one, which the game's flow never issues.
4. A thread that never wakes — TRUE only downstream: every game thread is parked, but the frame threads provably wake every frame; the root is not a lost wakeup.
5. ARAM completion never signaled — ELIMINATED (above).
6. EXI transfer never completing (pass 4's old stop line) — ELIMINATED: transfers complete synchronously; none is pending.

### Verdict — what the game is waiting for
- **No modeling gap is convicted, and no code was changed.** Every device model behaves exactly as the unattached hardware would. The game's task graph is deadlocked in the software sense: every producer thread waits for a message only the game's own progression logic can post, and that progression is gated on an EXTERNAL stimulus the harness does not provide — **controller input (Animal Crossing's boot, having found no memory card on EXI channel 0, sits in its card-check/interactive phase; the per-frame PAD thread runs and copies PAD states that are permanently NOREP, and the boot state machine never advances)**. The DSP's wait-for-mail, the unstarted AI stream, and the idle scheduler are all downstream of that one gate.
- Per the pass rules, nothing was faked: no synthesized button press, no injected card, no forced wakeup, no stubbed wait. The two devices that unblock this gate — an SI controller device and an EXI memory card — are already the next job on the Perchance side's list (controller first, per the pass-9 note); this stall is the first thing the controller device will test when it lands.
- No rebuild (no behavior change): .self/.pkg untouched, so the RPCS3 Swiss/min.dol regressions were not re-run; test.dol verified still min.dol (md5 699351e02e044682c717c718cf61db0a). First frame still NOT claimed (rast_pix remains 0 — the separate GX wall from pass 9, unchanged).

### FINAL STATE (pass 10)
- The post-REL-decode stall is explained: the module is linked and running, all requested device work completed and signaled, and the game waits for controller input past its no-memory-card boot phase — external stimuli, not a missing model behavior.
- Next walls, in order: (1) SI controller device + EXI memory card (Perchance side's queued job — now proven to be the boot gate, not just a roadmap item), (2) the rasterizer dropping all real triangles (rast_pix=0, pass 9), (3) the Makefile fallback-target one-liner her side owes, then AX task, dynarec. Nothing installs on her PS3 until she says so.

## Pass 11 — GX pass-10 handoff merged; the long run names the triangle wall

### Diff (her pass-10 tree vs our pass-10 tree)
- DIFFERING (9): src/ps3/Makefile, src/ps3/gekko.c, src/ps3/gx.h, src/ps3/gx_raster.c, src/ps3/gx_raster.h, src/gx_raster.js, src/README.md, src/SPEC.md, src/ps3/BUILD.md. Plus the three zip-root notes (HANDOFF_NOTE.md, CURRENT_TASK.md, RUN-38r.txt), filed at scratch/handoff-dec6-gx-pass10/. Everything else byte-identical; index.html/main.pjs unchanged; host_test.c unchanged (the new selftests live in gx_raster.c).
- The changes are EXACTLY her note, nothing else moved: Makefile host-only fallback target links gx_raster.c (one line — the pass-9 defect, now fixed); gekko.c braces on the two DI chunk loops (whitespace only, same bytes/faults/latency); gx.h adds the additive drop-path fields (rast_drop_trivial/cull/clip, rast_zero, rast_first[512] capture) alongside the unchanged rast_drop total; gx_raster.h adds the gx_raster_first_drop() declaration; gx_raster.c adds gx_log_first() + per-reason counter increments at the three existing drop sites + the zero-bin check after rasterization, and appends selftests T12–T15 after T11; gx_raster.js mirrors the counters (clip stays 0 in the twin — it stubs the 6-plane clip, noted in its header); docs updated (BUILD.md pass-10 section, SPEC.md, README.md).
- Test judgment: T1–T11 untouched. T12–T15 assert strictly MORE than existed before: T12 (perspective tri at z=-1 draws clean, pix increase, NO first-drop capture left), T13 (off-screen tri lands in the trivial bin AND leaves reason=trivial as the capture), T14 (cull-all lands in the cull bin, reason=cull), T15 (scissor-empty fullscreen tri lands in the zero bin with rast_drop UNCHANGED, reason=zero). Nothing was relaxed anywhere; the instrumentation is count/log only (verified in the diff: the only new control flow is counter increments and the capture call).

### Verification (merged tree)
- host-test: **15/15 ALL GREEN** (gx-raster line now ends `drop=0(triv=0 cull=0 clip=0) zero=1` — T15's zero bin, as her note predicts). The two known style-only warnings reproduce locally (gx_raster.c:47 misleading-indentation note, unused parameter in gx_blend_f) — no errors, same as the standalone check.
- JS suite (node, window-shim, GCSuite.runAll): **OVERALL PASS** — pass=true, det=true; cpu 31/31, disc 15/15, raster 26/26, all other modules pass.
- Rebuild: dcellphin.self **203,328 B**; dcellphin.pkg **275,008 B** (PKG magic 7f504b47 verified; EBOOT.BIN 203,456 B NPDRM, content ID UP0001-DCELL001_00-0000000000000000; build/pkg staging reused, staged test.dol = min.dol). Growth vs pass 9 (201,632 / 273,280) is the instrumentation strings/counters.
- RPCS3 regressions on the rebuilt .self: guest selftest ALL GREEN. Swiss: 25 cycles, DSI(load32) @0x10000000, pc 0x002C7F38 — identical to every prior pass. min.dol: loads (272 B, entry 0x80004000), ALL GREEN, no halt over the full 90 s window. test.dol restored to min.dol (md5 699351e02e044682c717c718cf61db0a, verified in dev_usb and in the pkg staging).

### THE RUN (host harness, merged tree, real CISO, main.c's boot order, gx_raster_first_drop printed at heartbeats and at end; second run with harness-side re-arming of the capture at draws 60/200/400/430 to sample later populations)
- Population reproduced EXACTLY: 7.0B cycles, draws=431, verts=2394, rast_tris=862, copies=707 == clears=707, di_err=0, no halt — the game parks in the same input wait pass 10 proved. rast_pix=0 lifetime.
- The pass-9 "335 dropped, rest wrote nothing" now splits cleanly: **drop=335 — ALL of them clip (triv=0, cull=0, clip=335)** — and **zero=527**. 335 + 527 = 862: every single triangle either dies in the homogeneous clip or survives it and writes zero pixels.
- THE FIRST-DROP LINE (verbatim, run 1):
  `reason=clip draw=1 tri=1 cull=0 clipdis=0 proj=1 vp=(320,-240,1.67608e+07,662,582,1.67608e+07) pr=(2.40518e+11,0,1.71799e+12,6.44245e+09,-0.00390625,-0.5) V0:p=(-1.11566e+23,4.03523e+20,-0.5,1) ndc=(-1.1157e+23,4.0352e+20,-0.5) scr=(-35701118280610628379869184.00,-96845478444569183911936.00,8380407.50) m=9 V1:p=(-1.11566e+23,-1.35108e+18,-0.5,1) ndc=(-1.1157e+23,-1.3511e+18,-0.5) scr=(-35701118280610628379869184.00,324259454645652422656.00,8380407.50) m=5 V2:p=(1.1983e+23,4.03523e+20,-0.5,1) ndc=(1.1983e+2...` (line truncated at the capture's 512-byte bound, as designed).
- Re-arm sampling (run 2) — the decisive extra evidence: the captures at draws 61 and 201 are BIT-IDENTICAL to draw 1 (same pr, same clip positions). At draw 401 the population changes character: `reason=zero draw=401 tri=801 ... pr=(0.003125,-1,-0.00416233,1,-0.5,-0.5)` with all three verts at p=(-1,1,-0.5,1), ndc=(-1,1,-0.5), scr=(342.00,342.00,8388607.50), m=0 — and draw 431/tri 861 is identical again.

### Verdict — the wall, named exactly
- **The clip logic is innocent, and so is the viewport latch.** The viewport state is sane in EVERY capture of both runs: (320, -240, 2^24, 662, 582, 2^24) = a 640x480 viewport with the SDK's +342 origin bias and the full 24-bit Z range — exactly what a correct latch holds. The clipper correctly rejects the garbage it is fed, and correctly passes the degenerate tris that then write nothing.
- **The fault is upstream, in the XF vertex-transform inputs** (her note's "absurd NDC" branch — projection/matrix side, NOT viewport, NOT scissor). Every triangle reaches the clipper already broken, in one of two ways:
  - Draws 1–400: clip positions of magnitude ~1e23 under a type-1 (orthographic) projection whose first row reads (2.40518e11, 1.71799e12). Back-solving the ortho formula gives modelview-space positions like (-4.64e11, 2.35e8, 0) — absurd in ANY space, and bit-identical across hundreds of draws.
  - Draws 401–431: the projection is a textbook 640x480 ortho (0.003125=1/320, -1, -0.00416233≈-2/480.5, 1, -0.5, -0.5) — proof the projection latch DOES land sane game-written values later in the same run — yet every vertex still collapses to exactly the projection's translation column (-1, 1, -0.5), which is the algebraic signature of modelview·pos ≡ (0,0,0) for every vertex.
- **No fix landed — deliberately, per the pass-11 bar.** The evidence convicts "the transform's inputs" as a class but does NOT convict one specific latch/clip behavior: the projection latch demonstrably works (population B), the viewport latch is clean, and the remaining suspects are (1) the modelview matrix path (per-vertex matrix index / XF matrix-memory addressing — code-level note: gx_xf_vert reads the position matrix at xf[slot*4 + i], an overlapping window for slot>0, where Dolphin indexes position matrices on a per-matrix stride; AC's slot usage is unmeasured, so this is a suspect, not a conviction), (2) indexed vertex-array base/stride latch (positions read as 0 or stale), (3) the FIFO vertex fetch repeating stale data. Distinguishing them needs one more probe, not a guess: dump dv->pos (pre-transform), the slot index, and xf[slot*16 .. +11] alongside the capture at the first drop.
- First frame still NOT claimed (rast_pix=0); no first-frame.png produced — a dump of the final XFB exists only as raw harness scratch (/tmp/xfb-final.raw, clear color), not shipped.

### FINAL STATE (pass 11)
- Her pass-10 GX instrumentation is merged and green everywhere (host 15/15, JS OVERALL PASS, RPCS3 regressions identical); the pass-9 Makefile defect is closed by her fix.
- The triangle wall is named: NOT clip, NOT viewport — the XF vertex-transform input path (projection/modelview/vertex-fetch), with the modelview matrix addressing and the vertex-array latch as the two live suspects. Next probe specified above; then the standing order (controller + memory card devices — still the proven boot gate — AX task, dynarec). Nothing installs on her PS3 until she says so.

## Pass 12 — her pad + memory-card handoff merged AND WIRED; the game gets a controller and a card for the first time

### Diff (her pass-11 tree vs our pass-11 tree)
- NEW (6): src/ps3/si_pad.c, src/ps3/si_pad.h, src/ps3/exi_card.c, src/ps3/exi_card.h, src/si_pad.js, src/exi_card.js.
- DIFFERING (6): index.html (script tags + 14→16 suite-count strings), src/suite.js (pad/card aggregation), src/ps3/host_test.c (bridge #includes + 2 RUN lines), src/README.md, src/SPEC.md, src/ps3/BUILD.md (docs — her pass-11 sections, counts updated to 17 C / 16 JS).
- Her "no forbidden files" claim VERIFIED byte-for-byte: gx.c, gx.h, gx_raster.c, gx_raster.h, gekko.c, gekko.h, Makefile are all identical to our pass-11 tree — the zip stacks nothing on the GX work. main.pjs identical. Nothing our tree has is missing from hers except build artifacts + build-log.md + helper scripts.
- Standalone re-verification before merge (already done by the coordinator): her zip alone = 17/17 ALL GREEN incl. si_pad + exi_card. Notes filed at scratch/handoff-dec6-padcard/.

### The merge + wiring (this side)
- Modules merged as-is (not one line of si_pad.c/exi_card.c changed). JS twins + suite.js + index.html + docs merged; doc suite counts corrected to the final reality (18 C suites / 16 JS).
- Makefile (per her §6 template): si_pad.c + exi_card.c added to BOTH host-test link lines (PSL1GHT branch and host-only fallback). host_test.c: took only her two RUN lines — the bridge #includes were NOT taken (the .c files are linked now, per her template); added RUN(gekko_wire_selftest) as an 18th suite.
- gekko.h: includes si_pad.h/exi_card.h; `si_pad_t si_pad[4]` in gekko_t; `exi_card_t exi_card[2]` + media backing + CS tracker. API: gekko_exi_card_attach/detach + gekko_wire_selftest declared.
- **Design correction found by the RPCS3 guest boot**: the first wiring put the 2×512KB card media INSIDE gekko_t as arrays — host-test passed, but the guest .self crashed instantly in RPCS3 (access violation before the first selftest line): embedders (gekko_selftest, main.c's selftest path) stack-allocate gekko_t, and +1MB of struct blew the PS3 main-thread stack. Fix, following the core's own ARAM precedent: backing is now `uint8_t *exi_card_backing[2]`, calloc'd in gekko_init. Struct back to pass-11 size class; guest boot green.
- SI wiring (per her header sketch): gekko_si_poll's body is now `si_pad_poll_apply(g->si_pad, &g->si_status, g->si_in_hi, g->si_in_lo); si_update_interrupts(g);`. gekko_reset resets all four pads and connects channel 0 only. The COM_CSR RunBuffer path remains unmodeled (documented in the SI comment — buffer probes still end by OS timeout; the poll path is the live one).
- EXI wiring (per her header sketch, extended where the engine required it):
  - gekko_reset: attached cards keep media; protocol state re-inits; CS tracker re-seeds from the constructor status images.
  - EXT: exi_cell computes STATUS.EXT from the attached card's presence (ch0→A, ch1→B, ch2→0) instead of the hard 0.
  - CS edges: exi_write_status tracks the card channel's CHIP_SELECT; a change away from CS=1 calls exi_card_deselect (commits erase/program, Dolphin's SetCS(false)), a change to CS=1 calls exi_card_select.
  - Transfers: exi_run_transfer routes slot 0 of ch0/ch1 to the card when attached — IMM: TLEN+1 bytes MSB-first through exi_card_transfer_byte (host byte during reads = outgoing IMM_DATA byte, Dolphin's ImmRead shape); DMA: exi_card_dma_read/write in 512B chunks with the existing DSI-on-unmapped-MAR behavior. All other slots/channels keep the exact None-device code path.
  - Interrupt: exi_card_sync_int latches the card's pending request (iset, set by the module when an erase/program completes with its switch on) into STATUS.EXIINT and re-evaluates the PI EXI cause — after deselect commits and after card transfers.
- main.c: card file backend (load_card_images/save_card_images) on the same /dcell/ search paths as the disc (usb000/usb001/hdd0 USRDIR): existing card-a.raw/card-b.raw loads; a missing one is created erased via the module (format-on-first-use) and materialized immediately; a wrong-size image leaves the slot honestly EMPTY (detached + logged), never faked media. Images save back on clean exit. Guest selftest list gains si_pad + wire (exi_card's suite does file IO, so it stays host-side only).
- Wiring selftests (new suite `wire`, in gekko.c — the module suites test the devices standalone; these test that the ENGINE reaches them): wire-si-status/data (a retrace poll latches pad 1's real packed state — A held → IN_HI 0x01808080, IN_LO 0x80800000, RDST set, ch1 still NOREP), wire-si-unplugged (unplugging restores the exact 0x08080808 no-device image), wire-exi-ext-empty/a/detach, wire-exi-card-id (the Nintendo ID stream 80 00 00 00 04 clocked through real IMM writes/reads), wire-exi-card-rw (PageProgram via IMM, committed by the deselect edge, ReadArray back = 0xDEADBEEF, media bytes verified in the backing), wire-exi-dma-read (DMA in a fresh ReadArray frame lands 0xDEADBEEF in guest RAM), wire-exi-slotb-none (ch1 CS=1 with no card = None behavior, IMM reads 0).
- **Existing-test reconciliation (one, documented)**: the M6b SI tests assert the no-device poll image after gekko_reset; reset now connects pad 1, so their setup explicitly unplugs all four pads first — every assertion byte-identical, premise made explicit (the test text always said "channels with no device"). The M6a EXI tests are untouched (they use CS=2/4 slots and run unattached — the None path is byte-identical when no card is attached).

### Verification (merged + wired tree)
- host-test: **18/18 ALL GREEN** (15 prior + si_pad + exi_card + wire). The two known style-only GX warnings reproduce; nothing new.
- JS suite: **OVERALL PASS** (pass=true, det=true; cpu 31/31, disc 15/15, raster 26/26, pad 13/13, card 8/8 — 16 suites).
- Rebuild: dcellphin.self **212,080 B**; dcellphin.pkg **283,712 B** (PKG magic 7f504b47 verified; EBOOT.BIN 212,208 B NPDRM). Growth vs pass 11 (203,328 / 275,008) = the two device modules + wiring + selftests.
- RPCS3 regressions on the rebuilt .self: guest selftest ALL GREEN — including si_pad PASS and wire PASS on the guest build itself. min.dol: loads (272 B, entry 0x80004000), no halt over the full 90 s window. Swiss: 25 cycles, DSI(load32) @0x10000000, pc 0x002C7F38 — identical to every prior pass. test.dol restored to min.dol (md5 699351e02e044682c717c718cf61db0a, verified in dev_usb and pkg staging).
- Guest-boot bonus evidence: the new main.c backend ran in RPCS3 — TTY shows "card A: created erased image /dev_usb000/dcell/card-a.raw (unformatted)" and the same for card B (no disc staged in that boot, so the handoff skipped as usual).

### THE RUNS (host harness, merged tree, AC from its CISO, main.c's boot order, pad 1 connected, FRESH erased card in slot A via exi_card_load_file on a scratch file)
- Boot milestones reproduce exactly: PADDATA at 8,100,063 cycles (first retrace — see Run A), FIRSTGX at 26,800,210 cycles, handoff rc=1, drive 6→1, RAM 0 = "GAFE".

#### Run A — neutral pad, fresh card, 8.0B cycles
- **SI delta is immediate and total**: at the first VI retrace (8.1M cycles) IN_HI ch0 = 0x00808080 — the pad's real neutral packed state — and it stays there all run; si_status = 0x28080800 (RDST on ch0; NOREP only on the three unconnected channels). In every pass ≤11 run this read 0xC0000000 (ERRLATCH+ERRSTAT, no data). The game's per-frame PAD thread now copies valid pad states, exactly the pass-10 gate's missing half #1.
- **The card is never clocked.** Across all 8.0B cycles: zero bytes to the card (module pos never advanced), zero media writes (hash watch), saved card image verified uniformly 0xFF, formatted=0 at end. EXT read present the whole run — the game simply never reaches for the card in this state. This refines pass 10: the boot's interactive wait comes BEFORE any card traffic; the CARD probe is downstream of the player committing, not part of the gate itself.
- **Thread/queue state = the pass-10 freeze, unchanged**: ready mask 0x00000000 at every 500M sample, current-thread 0, frame counters advancing in lockstep (984/985 at 8B), PC histogram dominated by the OS idle trio 0x8007E18C/88/90 (~150k of ~160k samples). No halt, no error, di_err=0 throughout.
- **GX population identical to pass 11**: draws=431, verts=2394, rast_tris=862, drop=335 (triv=0 cull=0 clip=335), zero=527, rast_pix=0; copies=830=clears (longer run = more frame flips). First-drop line identical (clip, draw 1, garbage XF inputs) — the pass-11 wall is untouched by this pass, as expected.
- Run A verdict: an honest end state — a fully booted game with a live controller and an inserted (unformatted) card, parked in its interactive wait for a button press. Neutral input does not advance it; nothing was owed by any device.

#### Run B — one real A press at the park (fresh card, 11.0B cycles)
- Trigger: ready mask 0 at two consecutive 500M samples past 5.5B → **PRESS-A at 6,000,008,930 cycles** via `si_pad_set_input(&g.si_pad[0], PAD_BUTTON_A, ...)` — the module's own host-state interface, the same state the poll engine packs (wire-si-data proves A-held → IN_HI 0x01808080 through gekko_si_poll). Held 130M cycles (~16 retraces of real A-held polls delivered to the game's PAD thread), released at 6,130,008,960.
- **The game did not advance.** Over the 5.0B cycles after the press: ready mask 0 at every sample, current-thread 0, PC histogram = the same OS idle trio (0x8007E18C 135,517 samples), frame counters in lockstep to 1355/1356, DI reads frozen at 69, GX population frozen (draws=431, drop=335 all-clip, zero=527, rast_pix=0), copies grew only by frame flips (to 1201=clears). **Zero card traffic after the press as well** — no command ever clocked, card_writes=0, saved image verified uniformly 0xFF, formatted=0.
- Run B verdict: the remaining gate is NOT "pad answers polls" and NOT "one A press." With both of pass 10's missing halves now present and consumed, the boot still waits. Live suspects for the next diagnostic pass (named, not chased here): a different button (START is the classic title key — one press of A does not stand in for it); the SI COM_CSR buffer-command path (unmodeled — if any part of the game's input uses PADRead-style buffer transfers instead of the retrace poll, it still sees nothing); or a non-input producer for the boot thread's queue (a GX/DSP/timer event upstream of input entirely — pass 10's elimination list did not include "the prompt isn't a prompt"). The card probe remains downstream of whatever this gate is: two runs, 19B cycles total, and the game has never once reached for the card.

### FINAL STATE (pass 12)
- Host suites 18/18 ALL GREEN; JS OVERALL PASS (16 suites). PS3 package builds (dcellphin.self 212,080 B; dcellphin.pkg 283,712 B); RPCS3 guest selftest ALL GREEN incl. the new pad + wire suites; Swiss + min.dol regressions identical to pass 11; test.dol = min.dol.
- Animal Crossing now boots with a real controller answering every retrace poll (neutral state latched from cycle 8.1M) and a real memory card present on the EXI bus (EXT honest, ID/read/write/DMA all proven through the engine by the wire suite) — and it still parks in its interactive wait, unmoved by neutral input or one A press, and never probes the card. Both device walls pass 10 named are DOWN; the gate behind them is the next mystery, and it is not the A button.
- Next candidates, in order: (1) START press at the park (cheap, decisive for the title-key theory); (2) model the SI COM_CSR buffer path so both SDK input routes are live; (3) if neither moves it, re-diagnose the boot thread's queue producer with the devices present — the pass-10 elimination list predates live devices.
- Standing walls unchanged: XF transform inputs (pass 11's probe spec), AX task load, disc boot.

## Pass 13 — her SI transfer-engine patch judged, applied, and run: START does not open the gate either

### The bundle (PATCH handoff, not a full tree)
- `dcellphin-handoff-pass13_1_mn37.zip`: HANDOFF_NOTE-pass13.md + merge-patches-si13/{README.md, 01-gekko-hunks.md (H1–H8), 02-sipad-hunks.md (P1–P3)} + CURRENT_TASK.md. Filed at scratch/handoff-dec6-si13/. Her side deliberately sent patches, not a tree — a full zip from her tree would have regressed the pass-12 EXI wiring/wire suite/main.c card backend her tree doesn't have. Correct call.

### THE JUDGMENT — NOREP bit layout vs Dolphin (decided BEFORE applying anything)
- Question: SISR per-channel NOREP positions. Her claim: Dolphin-exact is `0x08000000>>(ch*8)`; the pass-11/12 glue used the mirrored `0x08<<(ch*8)`.
- Source: the SISR table in Nintendo's patent US6811489 (the Flipper controller-interface spec — the hardware definition Dolphin's USIStatusReg bitfield in Core/HW/SI/SerialInterface.h encodes). Channel 0 occupies bits 31..24: WR=31, RDST0=29, WRST0=28, **NOREP0=27 → 0x08000000**; channel 1: RDST1=21, **NOREP1=19 → 0x00080000**; channel 2: **NOREP2=11 → 0x00000800**; channel 3: **NOREP3=3 → 0x00000008**. That is exactly `0x08000000>>(ch*8)`, descending one byte per channel. **Her side is RIGHT; the wire-suite expectation changes are a correctness fix, accepted.**
- Cross-checks, all consistent: RDST0=bit 29=0x20000000 matches the tree's pre-existing (unchanged) RDST formula `0x20000000>>(ch*8)`; the STATUS W1C mask 0x0F0F0F0F is exactly NOREP|COLL|OVRUN|UNRUN in each channel byte under this layout; Dolphin PR #13365 ("SI: Set NOREP, ERRSTAT, and ERRLATCH when GetData returns false") confirms Dolphin sets NOREP on the poll no-response path. The old formula put ch0's NOREP at bit 3 — ch3's true position — and the all-channel image 0x08080808 is identical under both layouts, which is precisely how the mirror slipped through every all-channel test since pass 11. Only per-channel assertions could catch it; hers did.
- The USIPoll EN extraction in H6 was also checked: Dolphin's USIPoll declares EN3..EN0 at bits 4..7 (X at bits 16-25, matching the tree's POLL reset 492<<16), so EN(ch) = `(poll >> (7-ch)) & 1` is Dolphin-exact.

### Application record (H1–H8, P1–P3, at their listed anchors)
- H1: gekko.h already carried the si_pad.h include (pass 12); comment aligned to the hunk text.
- H2: gekko.h SI comment block replaced with the pass-13 text (TSTART synchronous via si_run_buffer, STATUS WR strobe, poll-through-pad, Dolphin-exact NOREP note) and the si_pad[4] field folded into the block per the hunk (the pass-12 embedder aside was dropped from gekko.h; the same guidance lives in si_pad.h and main.c).
- H3: reset block replaced — functionally identical to pass 12's wiring (pads reset, ch0 connected); the si_buffer memset that follows it was retained.
- H4: si_run_buffer forward declaration added; gekko_si_poll body unchanged in substance (comment added); the stale "RunBuffer path is still not modeled" paragraph above the poll was corrected to match.
- H5: si_write_com_csr now executes si_run_buffer when TSTART latches (after the INT-flag update, Dolphin's order) and re-evaluates interrupts once TSTART clears; si_run_buffer added as specified — CH/INL/OUTL from COM_CSR, lengths converted 0→128 (read, not enforced, as in Dolphin where devices only log them), si_pad_run_buffer in place; unplugged (-1): TSTART clear + COMERR + channel NOREP (Dolphin-exact bit) + TCINT; plugged (>=0, incl. 0-length replies): TSTART clear + COMERR clear + TCINT. The 0-reply-completes-at-once simplification vs Dolphin's TransferInterval reschedule is documented in the code comment, as her hunk wrote it.
- H6: STATUS (0x38) write handler keeps the W1C line and gains the WR strobe: WR=1 routes each channel's OUT reg to si_pad_send_command with the POLL EN bit as the poll flag; WR/WRST never stored.
- H7: si-com-csr-store now writes 0xFFFFFFFE expecting 0x487F7F06 (with TSTART executing, an all-ones write would legitimately run a ch3 transfer — the stored-fields property is asserted with TSTART=0; the assertion is the same property, not a weaker one). Four new locking tests: si-tstart-unplugged (COM_CSR readback 0xA0010306, NOREP3 at 0x08, buffer untouched), si-tstart-status-ok (ID written into the buffer, tail byte kept, NOREP0 clear), si-tstart-direct (GetData hi/lo through the buffer = A-held image), si-status-wr-send (rumble/mode routing with poll flag set and clear, WR never stored). si-status-w1c and si-rdst-read-clear already matched the hunk text exactly and were left untouched.
- H8: items 1 and 3 (the M6b + tick-block unplug-all setup loops) were ALREADY present from pass 12's documented reconciliation — verified in place, no change needed; item 2 (si-poll-connected: START held → STATUS 0x20080808 = RDST0+NOREP1-3, RDSTINT derived, IN_HI ch0 0x10808080) inserted after si-poll-in-read.
- P1: si_pad_poll_apply NOREP formula `0x08<<(ch*8)` → `0x08000000>>(ch*8)`.
- P2: si_pad T12 ch1 NOREP assertion 0x00000800 → 0x00080000, plus the new exact-image assertion (status == RDST0|NOREP1|NOREP2|NOREP3, nothing else) — strictly stronger than before.
- P3: both si_pad.h wiring comments updated (header note + poll-wiring block now describe the COM_CSR/STATUS routes).
- Wire suite (gekko_wire_selftest): wire-si-status ch0 NOREP mask 0x08 → 0x08000000, ch1 NOREP mask 0x00000800 → 0x00080000 (the judged correctness fix). wire-si-unplugged's all-channel image 0x08080808 is unchanged under the correct layout — no edit, as the bundle said.
- The JS twin (src/si_pad.js) was not part of the bundle and pins no SISR image of its own; untouched.

### Verification (merged tree)
- host-test: **18/18 ALL GREEN**. Explicit lines: gekko PASS (fails=0 — incl. the four new M3h tests + si-poll-connected), si_pad PASS (fails=0 — new NOREP formula + exact-image T12), wire PASS (fails=0 — moved expectations). Only the two known style-only GX warnings (gx_raster.c:47, gx_blend_f unused param); nothing new.
- JS suite (node, window-shim, GCSuite.runAll): **OVERALL PASS** — pass=true, det=true; cpu 31/31, disc 15/15, raster 26/26, pad 13/13, card 8/8 (16 suites).
- Rebuild: dcellphin.self **212,720 B**; dcellphin.pkg **284,368 B** (PKG magic 7f504b47 verified; EBOOT.BIN 212,848 B NPDRM, content ID UP0001-DCELL001_00-0000000000000000). Growth vs pass 12 (212,080 / 283,712) = the SI transfer engine + its tests.
- RPCS3 regressions: guest selftest **ALL GREEN** on the rebuilt build (gekko PASS incl. the new SI tests on the guest itself, si_pad PASS, wire PASS; TTY also shows both card images loading unformatted and the handoff correctly skipped with no volume staged). min.dol: loaded (272 B, entry 0x80004000), no halt. Swiss: **identical** — 25 cycles, DSI(load32) @0x10000000, pc 0x002C7F38. test.dol restored to min.dol (md5 699351e02e044682c717c718cf61db0a, verified in dev_usb and in pkg staging). Process note: the first two boots of the new .self spent their whole windows in RPCS3's SPRX LLVM cache build on this VM (no TTY at 90 s or 240 s); with the cache warm the same boots completed normally — an environment cost, not a build defect.

### THE START-PRESS RUN (host harness scratch/p13-start-run.c, merged tree, AC from its CISO, main.c's boot order, pad 1 connected, FRESH erased card in slot A)
- Boot reproduces pass 12 exactly: dol load r=918720 entry 0x80003140, card A created erased (present, unformatted), handoff rc=1. Early SI image under the corrected layout: si_status=0x20080808 at the first samples (RDST0 + NOREP1-3 — the si-poll-connected image, live in the real boot). Frame counters in lockstep from 1.5B (182/183). REL streaming: DI command latches (di_complete_at transitions, a coarse per-quantum meter) climb to 5,849 and freeze there from 4.5B — the REL is in, same as passes 9-12.
- GX population reaches the identical plateau by 4.5B: draws=431, verts=2394, tris=862, drop=335 (triv=0 cull=0 clip=335), zero=527, rast_pix=0. FIRSTDROP line identical to pass 11's (clip, draw 1, garbage XF inputs) — the pass-11 wall is untouched by this pass, as expected.
- **PRESS-START at 6,000,273,446 cycles** (ready mask 0 at every check from 5.5B; delivered via si_pad_set_input with PAD_BUTTON_START — the module's own state interface, the same path wire-si-data/si-poll-connected prove packs START to IN_HI 0x10808080 through gekko_si_poll), held 130,332,508 cycles (~16 retraces), **RELEASE-START at 6,130,605,954**.
- **The game did not advance.** Over the full 5.0B post-press window (run end 11,000,241,086 cycles): ready mask 0x00000000 at every 500M sample; DI command latches frozen at 5,849 (zero new latches after the press); frame counters advanced only in lockstep to 1355/1356 (the exact end counts of pass 12's Run B); PC samples in the OS idle trio (0x8007E18C/88/90) in 31,391 of 33,210 quanta; copies grew only by frame flips (1201 = clears); di_err=0 throughout; no halt. **EXI/card traffic: zero** — the card's command position never moved at any quantum check, media hash never changed, final state formatted=0 with the image uniformly 0xFF. The park did not break, no thread woke, no new state was reached.
- Verdict: suspect #1 (START title-key gate) is CLOSED by direct experiment, and suspect #2 (COM_CSR buffer path) is closed on the model side — the engine now exists, is test-locked, and the game still parks with both SDK input routes live (poll + buffer) and a START press delivered through the real pad path. What remains is suspect #3, named for the next pass and NOT chased here: **re-diagnose the boot thread's queue producer with live devices** — pass 10's elimination list predates the pad, the card, and the buffer engine; whatever posts (or fails to post) to the boot thread's queue is upstream of input entirely, or the wait's producer is a device event none of the passes have modeled as a producer yet.

### FINAL STATE (pass 13)
- Host suites 18/18 ALL GREEN; JS OVERALL PASS (16 suites). PS3 package builds (dcellphin.self 212,720 B; dcellphin.pkg 284,368 B); RPCS3 guest selftest ALL GREEN incl. the new SI tests; Swiss + min.dol regressions identical to passes 11/12; test.dol = min.dol.
- The SI model is now complete on both routes: retrace poll through real pad devices (Dolphin-exact NOREP bits) and COM_CSR buffer transfers executing synchronously with Dolphin's RunSIBuffer outcomes, plus the STATUS WR strobe for rumble/mode. The mirrored-NOREP defect — invisible to every all-channel test — is fixed and locked per-channel in three suites (gekko M3h/M6b, si_pad T12, wire).
- Animal Crossing still parks with pad live, card inserted, buffer engine live, and a real START press delivered. The gate is not A, not START, not the poll, not the buffer, not the card. Next diagnostic: the boot thread's queue producer, re-examined with live devices (suspect #3). Standing walls unchanged: XF transform inputs (pass 11's probe spec), AX task load.

## Pass 14 — the producer-chain diagnosis, all devices live: the wait graph, complete

Method: the merged tree was NOT modified. An instrumented COPY was built in
scratch (/tmp/p14): gekko.c gained a device-audit log (every EXI transfer +
completion, EXI CS edges, DI command latches, DSP mail both directions, EXI
STATUS-read and DI register-read counters) and a store watchpoint hook on the
RAM tails of gekko_w32/w16/w8/w64. Three host runs (pad ch0 connected, fresh
unformatted card in slot A, boot from the game's own CISO):
  run 1 — 7.0B cycles with watchpoints on the 7 known queue structs; every
          store to a queue struct or (dynamically armed) message array logged
          with cycle, pc, lr, sp and a 6-deep stack return-address scan.
  run 2 — 1.6B cycles, then live disassembly of the OS message functions and
          the REL main function from guest memory.
  run 3 — 4.5B cycles, then a RAM-wide OSThread census (signature + wait-queue
          self-consistency) and a full-RAM pointer scan for every queue
          address (who in memory can even name each queue?).

### The OS layout, settled from the game's own OS code (run 2 disassembly)

OSSendMessage @0x8007BC80, OSReceiveMessage @0x8007BD48, OSInitMessageQueue
ending @0x8007BC7C read/write the queue struct at:
  +0x00 queueSend (head/tail), +0x08 queueReceive (head/tail),
  +0x10 msgArray, +0x14 msgCount, +0x18 firstIndex, +0x1C usedCount.
A waiting thread's OSThread.queue field points at &queueReceive (base+8) —
which is why pass 10's "queue 0x8021A684" is the struct at base 0x8021A67C.
OSReceiveMessage with msg==NULL is legal in this SDK (consumes and discards);
the REL main loop uses exactly that form as a drain/poll.

### The game's own boot log (new evidence: the EXI UART stream)

EXI ch0 device 1 (the MX/IPL chip) carries the SDK's OSReport UART. All 167
slot-1 sessions decoded: 1 SRAM read, 83 UART polls, 83 UART writes. The
reassembled text (Shift-JIS) is the game's boot log. It ends:
  "...モジュール(/foresta.rel.szs)の読み込み完了 / module=803701c0 /
   result=00000001 / length=00eea5f8 / どうぶつの森 main2 開始 /
   ホットスタート(80407c70)"  — then silence for the remaining ~3B cycles.
main2 STARTED. It printed nothing after "hot start".

### Device audit (whole 7.0B-cycle run; brief item 3)

(a) EXI: 539 transfers total, ALL ch0/slot1 (MX/IPL). Sessions: SRAM ×1
    (command 0x20000100, DMA read 64 B -> guest 0x80207400; our None device
    returns zeros — Dolphin returns a valid SRAM image; noted as an
    inaccuracy, NOT the gate: the game read it once at cycle 736K and
    proceeded normally for 4B cycles; nothing in the wait graph touches EXI).
    UART polls ×83 (0x20010000, 1-byte read -> 0), UART writes ×83
    (0xA0010000, the OSReport stream above). RTC region (device address
    0x000000): ZERO sessions in the entire run — the game never reads the
    EXI RTC on this boot path. Memory card (ch0 device 0): ZERO transfers in
    7B cycles — the card is never even probed; the game does not get far
    enough to look at it. ch1/ch2: zero transfers. EXI STATUS register polls:
    ch0 ×337, ch1 ×3, ch2 ×1.
(b) DI: 1x Inquiry (0x12000000) + 6669x Read (0xA8000000), no other commands.
    Every command completed; cover reported 0 (closed), drive state 0
    (ready), error 0 throughout. STATUS/COVER/LEN registers polled 6670x —
    the DVD driver's own completion polling. Final read latched at cycle
    4,053,224,225 (32,672 B tail of a sequential stream to 0x817F7DA0).
(c) DSP mail ledger: 21 mails, all in cycles 0.77M-48.75M — the pass-7 IPL
    reply (0x80544348) plus the complete audio task-init handshake
    (replies 0x8071FEED / 0x88881111 / 0x80000062 / 0x80000064). Total
    silence after 48.75M: the CPU never issues the next audio task mail.
    The DSP owes the game nothing; this is downstream of game start.
(d) RTC via other paths: none — OSGetTime reads the time base, which ticks
    (frame counters advance in lockstep; samples prove time flows).

### The wait graph (park state; ready mask 0x00000000 at every sample)

  VI retrace IRQ -> frame queue (base 0x80227618, 1 slot)
    -> DISPLAY thread (REL, prio 23, 0x812F4CE8): LOOPS FOREVER, healthy.
       707 frame messages consumed in 7B cycles; submits no new GX work
       after the plateau (431 draws total, 0 pixels — the pass-11 wall).

  BOOT thread (prio 18, 0x80207868) = REL main2:
    OSInitMessageQueue on its OWN stack-local queue (base 0x8021A67C,
    array 0x8021A69C, 10 slots) at cycle 3,985,267,887, then a drain/poll
    loop while loads finished, then blocked in OSReceiveMessage
    (REL 0x80407C4C -> thunk 0x8006012C -> OSReceiveMessage) at cycle
    4,053,539,520 — and never woke. usedCount writes after init: ZERO.
    No message was ever posted to this queue by anyone.
    main2 IS a producer: -> prio-8 queue (3 sends, last <= 4,037,140,643).

  PRIO 8 thread (0x80222DE0) -> queue base 0x800DE578: consumed main2's 3
    messages; blocked at 4,053,534,137 waiting for the 4th.
    Producer of -> prio-6 queue (205 sends, last at 4,053,520,130).
  PRIO 6 thread (0x8021E940) -> queue base 0x800DE408: consumed all 205;
    blocked at 4,053,530,798 waiting for the 206th.
  PRIO 0 worker (0x8023B840) -> queue base 0x800DEFA0 (1 slot): ZERO sends
    in 7B cycles; blocked since its first receive (~26.8M).
  PRIO 7 thread (0x802271E0) -> queue base 0x800DECA0: ZERO sends in 7B
    cycles; blocked since its first receive (~26.8M).
  REL HEAP thread (prio 13, 0x812F3620) -> queue base 0x812F35E0: queue
    created alongside main2's at 3,985,268,025; thread blocked at
    3,985,271,308; ZERO sends ever.
  DVD thread (prio 13, 0x8020D7A0) -> queue base 0x8017FFC0 (16 slots,
    first=1): idle service, waits for DVD commands nobody issues.
  DVD thread (prio 15, 0x8020E0D0) -> queue base 0x80180020 (1 slot): idle.
  PAD thread (prio 14, 0x8020E3E0) -> queue base 0x80186590 (128 slots,
    first=2): idle service, waits for PAD commands nobody issues.
  IDLE thread: spins. GX draws plateau at 431 (all clip rejects / zero-area,
  rast_pix = 0) — unchanged from pass 11.

  Producer proof (run 3 pointer scan, all 24 MB): main2's queue base and
  &queueReceive are referenced ONLY from the boot thread's own stack/frame
  and its OSThread.queue field. No other thread, no callback registration,
  no alarm struct, no framework table anywhere in RAM holds the address.
  The same holds for the prio-0, prio-7 and REL-heap queues (owner's stack
  only); prio-8's queue is additionally referenced from main2's stack
  (consistent with main2 being its producer); prio-6's only from prio-6's
  and prio-8's stacks. There is no hidden producer.

### Verdict

TERMINAL WAIT: the REL main thread (main2, on the boot/default thread)
blocked in OSReceiveMessage on its own message queue (base 0x8021A67C)
since cycle 4,053,539,520, waiting for an event message that no thread,
callback, interrupt, or alarm in the system ever posts. Every other
waiting thread chains up to main2 (prio 8 waits for main2; prio 6 waits
for prio 8) or sits on a queue that likewise never received a single
message (prio 0, prio 7, REL heap). The driver threads (DVD x2, PAD) are
idle services waiting for commands the game never issues. The only live
loop is the display thread consuming VI frame messages with nothing to
draw.

Judged against Dolphin: NO modeling gap is convicted. Every device path
the chain implicates delivered exactly what the game asked for, in
Dolphin's semantics: DI completed all 6,670 commands with cover closed /
drive ready; the DSP handshake completed in pass 7's form; SI polls run
with the pad live (passes 12-13); VI retraces post frame messages at full
cadence for 7B cycles; EXI answered every MX/IPL session (the one
inaccuracy — zero-filled SRAM where Dolphin serves a valid image — is
read once at boot and never gates anything downstream; the game logs no
complaint and proceeds 4B cycles past it). The game is not waiting for a
device event we fail to deliver, a wrong value, or an external input the
harness must supply: A/START changed nothing in passes 12-13 because no
game thread ever asks the PAD driver for input — the game never reaches
the state where it reads controllers or the card (zero card EXI traffic
in the whole run proves the latter).

What remains is a game-logic question one level above the OS: main2's
main loop drained its queue, found its framework idle, and blocked for
an event its own process system was supposed to generate — with no
process active (the display thread loops with nothing to draw). Why the
first scene/process never became active is NOT answerable from the wait
graph; the standing suspect remains the pass-11 GX transform fault: the
game DID submit 431 draws from draw 1 onward with garbage transforms
(positions ~1e23) — something rendered the intro path into a broken
pipeline and the scene lifecycle may have died with it. That probe
(pre-transform dv->pos + slot + matrix window dump) is already specified
in pass 11 and belongs to the GX workstream.

NO FIX LANDED IN PASS 14 — by the pass's own bar: the evidence convicts
no device model, and the correct behavior for the actual suspect (XF
transform inputs) is not yet unambiguous. No forced wakeups, no injected
messages, no faked device replies. Tree untouched: host suites remain
18/18, JS 16/16, package unchanged (dcellphin.self 212,720 B;
dcellphin.pkg 284,368 B). Diagnostic instruments live in /tmp/p14
(p14-run.c / p14-dis.c / p14-scan.c + patch.py) against an instrumented
copy; the merged tree carries no trace code.

## Pass 15 — her transform-input probe (X1–X7) merged + the geometry answer (Dec 6)

Her pass-14 bundle (dcellphin-handoff-pass14__1__4_5mf3.zip: HANDOFF_NOTE-pass14.md,
CURRENT_TASK.md, merge-patches-xf14/{README, 01-gx-hunks X1–X2, 02-raster-hunks X3–X7})
filed at scratch/handoff-dec6-xf14/. All seven hunks applied at their anchors in
gx.h / gx_raster.h / gx_raster.c (gx_wv_t gains raw[3]+slot; gx_raster_draw stamps
them from the decoded vertex; gx_log_first fills gx->rast_xf_first under the same
first-anomaly gate; new accessor gx_raster_first_xf(); T16/T17 in the raster
selftest). T16/T17 judged purely additive: T16 locks the new capture on a known
trivial-drop triangle (raw verts, slot 0, identity posmat window), T17 locks the
negative case (clean draw leaves the xf capture empty, mirroring T12). Nothing
weakened, nothing removed. Host-test 18/18 ALL GREEN (same two pre-existing
style warnings: gx_raster.c:47 misleading-indentation, gx_blend_f unused param).
JS suite headless OVERALL PASS (pass=true, deterministic=true).

Rebuild note: `make pkg` fails in this toolchain (its LIBS names -lsysmemory,
which this ps3dev install does not ship and nothing references) and
rebuild-boot.sh's OBJS list is stale (predates the pass-12 si_pad/exi_card
wiring; link fails on exi_card_save_file/exi_card_is_formatted). Built with
rebuild-boot.sh's recipe + the full current object list (incl. gx, gx_raster,
si_pad, exi_card) and LIBS without -lsysmemory: dcellphin.self 213,552 B,
dcellphin.pkg 285,184 B (PKG magic 7f504b47 verified; growth vs pass 13 =
the probe). RPCS3 regressions on the pass-15 build: guest selftest ALL GREEN;
Swiss identical (25 cycles, DSI(load32) @0x10000000, pc 0x002C7F38);
min.dol loads (272 B, entry 0x80004000), no halt in 90 s; test.dol restored
to min.dol (md5 699351e02e044682c717c718cf61db0a verified).

THE RUN (host trace harness, AC from its CISO, pad ch0 connected, fresh card
slot A, 7.0B cycles; XF-memory writes traced by snapshot-diff; captures
re-armed at draws 60/200/400). Park state reproduced exactly (ready mask 0,
DI frozen at 5,849 reads, copies = clears only). GX totals identical to
pass 11: draws=431 verts=2,394 tris=862 drop=335 (all clip) zero=527 pix=0.

THE PAIR (first anomaly, draw 1 tri 1; identical at draws 61 and 201;
FIRSTDROP shown truncated at the capture's own 512-byte bound):
FIRSTDROP: reason=clip draw=1 tri=1 cull=0 clipdis=0 proj=1 vp=(320,-240,1.67608e+07,662,582,1.67608e+07) pr=(2.40518e+11,0,1.71799e+12,6.44245e+09,-0.00390625,-0.5) V0:p=(-1.11566e+23,4.03523e+20,-0.5,1) ndc=(-1.1157e+23,4.0352e+20,-0.5) scr=(-35701118280610628379869184.00,-96845478444569183911936.00,8380407.50) m=9 V1:p=(-1.11566e+23,-1.35108e+18,-0.5,1) ndc=(-1.1157e+23,-1.3511e+18,-0.5) scr=(-35701118280610628379869184.00,324259454645652422656.00,8380407.50) m=5 V2:p=(1.1983e+23,4.03523e+20,-0.5,1) ndc=(1.1983e+2…
FIRSTXF:   draw=1 tri=1 V0:raw=(-7.59983e+15,3.84829e+12,0) slot=3 V1:raw=(-7.59983e+15,-1.28849e+10,0) slot=3 V2:raw=(8.16278e+15,3.84829e+12,0) slot=3 posmat3=(6.10352e-05,0,0,0,0,6.10352e-05,0,0,0,0,6.10352e-05,0)
Second population (draw 401, the final capture): reason=zero, sane ortho
pr=(0.003125,-1,-0.00416233,1,-0.5,-0.5), raw=(0,0,0) (640,0,0) (640,480,0)
slot=0, posmat0 all zeros — the fullscreen quad, collapsed because the game
itself loads zeros into posmat0 in-stream and never reloads the GXInit
identity.

VERDICT — the GX chain is an innocent messenger; the fault is upstream of
it, in the data the game itself produces. Evidence (instrumented copy in
/tmp/p15dbg, harnesses /tmp/p15-xf-run*.c; merged tree carries no trace code):
1. Draw 1's setup, all from the game's own FIFO stream, in order: XF load at
   0x000C of diag(0x3C800004, 0x3C800004, 0x38800004) then diag(0x38800004 ×3);
   XF load at 0x1020 of (0x52600002, 0, 0x53C80002, 0x4FC00002, 0xBB800002,
   -0.5, ortho); CP VCD_LO=0x2200 (POS direct, CLR0 direct), VAT0 A=0x5EA16009
   (pos f32 ×3, color RGBA8888); then the draw (prim=triangles, vat 0, n=6,
   16 B/vert). Our loader/decode is faithful at every step — the "garbage"
   values are the game's stream bytes verbatim.
2. The vertex words are D9D80002 54600002 00000000 AAAAAAAA …: as f32,
   ±1e15 nonsense; as (s16, s16) pairs they are a perfect rectangle —
   x ∈ {-9768, 23016}, y ∈ {21568, -12224}, z = 0, color 0xAAAAAAAA — and
   the slot-3 scale (2^-14) would map that rectangle to NDC range
   (x -0.60…1.40, y -0.75…1.32). The data is coherent in s16 form and
   incoherent in the f32 form the game's own VAT programs.
3. The source bytes exist verbatim in guest RAM at phys 0x205BBC (the
   game's data region), and in the CP ring at 0x228A66 / 0x229D31 (the two
   per-frame executions). The "cleaned" variant (low halfwords zeroed)
   exists nowhere. The write-gather path alters nothing: ring copies match
   the source buffer byte for byte.
4. Draw 2 (the fullscreen quad) passes through the SAME registers, VAT and
   fetch path with genuine f32 data and decodes perfectly — the decoder,
   the VAT unpack, and the FIFO fetch are all proven good by it.

Suspects disposed of: (1) modelview window indexing — EXONERATED as the
primary fault: the game loads slot 3's matrix at XF word 0x000C and our
slot*4 window reads exactly those 12 words; the matrix is a coherent
uniform scale; no stride choice rescues 1e15 positions. (2) indexed
vertex-array base/stride latch — EXONERATED for this population: VCD
programs POS as DIRECT; no array fetch is involved. (3) FIFO vertex fetch
repeating stale data — EXONERATED: stream bytes verified in RAM at the
source and in the ring; fetch is verbatim.

NEW PRIME SUSPECT (upstream of GX): the game's model-data production on
our CPU. The position array at phys 0x205BBC holds (s16, 0x0002) pairs
while the game programs f32 — the data the game loads/converts from its
REL does not match the format the game itself sets up. That is a
CPU-side / load-side divergence (REL decompression or the game's
load-time format conversion), not a GX behavior — and it is a plausible
single root for BOTH remaining walls: a scene whose data tables are
subtly wrong never populates its process list (pass 14's park) and
renders a degenerate frame stream (this pass). Known upstream gaps that
could feed it, already on record: the synthesized IPL handoff
(dol_apply_ipl_handoff) and the zero-filled EXI SRAM image (read once at
~736K cycles). NEXT DIAGNOSTIC (not done here): Yaz0-decompress
foresta.rel.szs offline from the ISO and compare the model array bytes
against RAM 0x205BBC — file-clean/RAM-polluted convicts our CPU's
decompress/convert path; file-polluted moves the question to the game's
format descriptors.

NO FIX LANDED IN PASS 15 — by the pass's own bar: the probe convicted
the data, not a behavior; no single GX behavior stands convicted, and
there is no unambiguous "correct" GX semantics to change to (the stream
is self-inconsistent: f32 VAT over s16-shaped data). No faked formats,
no reinterpretation hacks. The probe itself (X1–X7) stays merged:
host 18/18, JS PASS, dcellphin.self 213,552 B, dcellphin.pkg 285,184 B.
rast_pix remains 0; no first frame; the game does not advance past the
pass-14 park. Nothing installed on the real PS3.

## Pass 16 — the offline REL comparison: decompression innocent, stfs convicted (Dec 6)

QUESTION (pass 15's decisive test): does the game's model data diverge
from its disc bytes in the Yaz0 decompression, in a load-time conversion,
or at draw/setup time? Worked in layers; the trail convicted at Layer C.

STEP 1 — OFFLINE TRUTH. Own extractor + own Yaz0 decompressor (source
consumed exactly = compressed size). foresta.rel.szs: ISO offset
0x5641D6EC, compressed 6,137,393 B, decompressed 15,640,056 B
(0xEEA5F8) — exactly the game's own boot-log "length=00eea5f8". REL
header sane (id=1, 20 sections, version 2, bssSize 0x2332BC,
relocOff 0xDBC838, impOffset 0xEEA5E8). These bytes are the reference.

LAYER A — MODULE INTEGRITY: DECOMPRESSION EXONERATED. Host boot to
5,502,676,234 cycles (park reproduced: pc=0x8007E188, rast_pix=0,
draws=431). The decoded REL is NOT in ARAM verbatim (pass 9's framing
was nonzero-count inference; ARAM head is deadbeef padding, a "Yaz0"
magic at ARAM 0xCF8800 belongs to another stream). The REL image IS in
main RAM at 0x803701C0 (the boot log's module address), file layout
preserved. Full word diff, RAM image vs offline decompression:
154,550 diff words of 3,910,014 — EVERY ONE explained, ZERO garbled:
72,918 = ADDR32 relocations into zeroed pointer slots (file 0 ->
guest pointer); 69,422 = halfword-immediate patches; 12,195 =
branch-relative patches; 2 = ADDR32 file+base; 13 = header/section
bookkeeping. Section 1 (code) had ZERO unexplained diffs. The game's
Yaz0 loop on our CPU produces a byte-exact module modulo documented
OSLink patching.

LAYER B — THE ARRAY IS NOT ON THE DISC AT ALL. The rectangle pattern
(s16 pairs D9D8/59E8 x 5460/D040, f32 corners -9768/23016/21568/-12224,
lone words D9D80002/54600002) has ZERO hits in the decompressed REL, in
foresta.map / static.map (text linker maps), forest_1st.arc,
forest_2nd.arc, famicom.arc, audiorom.img, ac-main.dol — and the word
D9D80002 has ZERO hits in the entire 1.46 GB ISO. The (s16, 0x0002)
words are MANUFACTURED AT RUNTIME by game code. Guest 0x80205BBC is
heap/BSS territory (no DOL section covers it); the buffer is transient
(absent at 1,150,503,294 cycles, present at 1,271,841,306, draws=2),
vertex stride 36 B in a structured record stream.

LAYER C — THE WRITER, CAUGHT. Watchpoint run (instrumented tree copy,
armed >= 1.0B cycles). The writer is a J3D-style vertex converter in the
main DOL (text1): source stride 16 B at r25, dest stride 36 B at r26,
count in r31, loop tail 0x80055BD8-0x80055BEC. Position components:
psq_l f0, d(r25), W=1, qr5 -> stfs f0, d'(r26) for d = 0,2,4; byte group
via psq_l qr4 -> stfs at dest +20/+24/+28; sth copies +12/+14/+16;
color word copied verbatim (lwz/stw) at +32.
DEEP capture at the first pattern store (cycle 1,271,782,402):
r25=0x800C30C0 (DOL data12), r26=0x80205BBC, r31=4. GQR5 = 0x00070007
(load type 7 = s16, scale 0); GQR4 = 0x00060006 (type 6 = s8, scale 0).
Source bytes at r25: FF45 0046 0000 ... (s16 positions -187, 70, 0).
f0 at the store = C33B0000_3F800000: ps0 = -187.0f — OUR psq_l
DEQUANTIZATION IS CORRECT (and W=1 ps1 = 1.0f is correct).
THE BUG: the stfs at 0x80055B34 nevertheless wrote D9D80002. Our stfs
(opcode 52; same expression in 53/663/695) was
  f32_bits((float)gekko_f64(g, rt))
— it reinterpreted the FPR's raw 64 bits as a DOUBLE. Our FPR storage
packed a ps pair into one u64 (ps0 high f32, ps1 low f32), so after
psq_l the "double" view of C33B0000_3F800000 is -7,599,825,436,540,928.0
and (float) of it is exactly 0xD9D80002 (verified numerically; also
matches pass 15's FIRSTXF raw -7.59983e+15). Every psq_l -> stfs
conversion in the game manufactured garbage vertex words the same way.

DOLPHIN SEMANTICS (fetched this pass: Interpreter_LoadStore.cpp,
Interpreter_Paired.cpp, Interpreter_FloatingPoint.cpp, PowerPC.h/.cpp).
PairedSingle is { u64 ps0, u64 ps1 } — EACH lane held as DOUBLE bits.
stfs = ConvertToSingle(PS0AsU64()); lfs Fills both lanes; lfd is
SetPS0 only (PS1 untouched); single-precision scalar results Fill
(frsp comment: "PS1 must be set to the value of PS0"); double-precision
results and fctiw/fmr/fabs/fneg/fnabs are SetPS0 only. Our dual-view
packed storage could not satisfy both families at once — that is the
structural defect, with stfs as the game-proven symptom.

FIX (gekko.h / gekko.c, the only files touched): fpr_t is now
{ uint64_t bits; uint64_t ps1; } — bits = PS0 as double bits, ps1 =
PS1 as double bits, Dolphin's exact model. gekko_ps0/ps1 read
(float)(double)lane; gekko_set_ps stores both lanes as doubles;
gekko_set_f64 keeps SetPS0 semantics; new gekko_set_f64_fill used at
the Dolphin-Fill sites only: lfs/lfsu (48/49), lfsx/lfsux (535/567),
single-precision scalar results (op 59 path), frsp (xo 12). stfs/stfd/
lfd code unchanged — under the restored invariant they are now
Dolphin-true by construction (stfd after a ps op also fixed by the
same invariant). No test weakened; M1d psq roundtrip untouched.

LOCKING SELFTESTS (new P16 block in gekko_selftest, after M1f):
psq_l W=1 (GQR 0x00070007, s16 -187/70) -> stfs must store 0xC33B0000
and ps1 == 1.0f; psq_l W=0 -> stfs stores 0xC33B0000 and ps1 == 70.0f;
lfd(1.5) -> stfs stores 0x3FC00000 (double direction locked);
lfs Fill (ps0 == ps1 == 3.14f); fadds Fill (ps0 == ps1 == 3.75f).

PROOF:
- Host suites: 18/18 ALL GREEN (gekko PASS fails=0, incl. the 5 new
  P16 tests; dyn hash unchanged 165F8D7D).
- Rebuilt via the rebuild recipe: dcellphin.self 213,744 B,
  dcellphin.pkg 285,376 B (pass 15: 213,552 / 285,184).
- RPCS3 regression: fresh boot of the new .self — guest selftest
  ALL GREEN (gekko PASS fails=0 on the emulated PS3), min.dol loaded
  (entry 0x80004000) and ran. Swiss regression on the host harness:
  25 cycles, halted, pc=0x002C7F38, 1 exception — byte-identical to
  the passes 1-15 baseline. test.dol untouched (md5
  699351e02e044682c717c718cf61db0a = min.dol).
- Post-fix AC boot (host harness rebuilt against the fixed tree):
  at 1,600,935,534 cycles, draws=72 and the buffer at 0x205BBC holds
  CORRECT f32 records: C33B0000 428C0000 00000000 = (-187.0, 70.0, 0.0)
  — the exact dequantization of the caught source vertex — followed by
  C2AC0000 (-86.0) x3 in the byte-group slots. RAM-wide scan: the
  convicted word D9D80002 occurs 0 times in 24 MB (both checkpoints).
  Full run to 5,502,676,234 cycles: draws=431 (same count as pre-fix),
  buffer transient-cleared by then, as pre-fix.

RUNG REACHED — AND THE HONEST CEILING OF THIS FIX: rast_pix is STILL
0 and the game still parks at pc=0x8007E188 with the same 431 draws.
The stfs bug was real, convicted, and corrupting every converted
vertex buffer — but it was not the last wall. With positions now
correct, the remaining zero-pixel suspects are the ones already on
record: pass 15's second population (the game itself loads zeros into
posmat0 in-stream; the fullscreen quad collapses on the stream's own
terms) and pass 14's framework-event park (main2 still waits on its
private queue; the 431 draws are the boot sequence's, not a scene's).
No first frame yet; no first-frame.png. Nothing installed on the real
PS3. Follow-up note: the JS lab's FPR model should be checked for the
same packed-pair assumption before its next merge.

## Pass 17 — the pair re-run against the fixed CPU: geometry is true, the wall moved to the BP file (Dec 6)

MEASUREMENT ONLY. Merged tree untouched (host-test re-confirmed 18/18
ALL GREEN before the run). Instruments: an instrumented COPY in
/tmp/p17 (gekko.c hooks: every EXI ch0/slot1 transfer + CS edge, every
DI command latch, DSP mail both directions) driven by scratch-style
harness p17-run.c (p13's boot order; pad ch0, fresh card A, NO input,
7.0B cycles; rasterizer captures re-armed at draws 61/201/401, the
pass-15 method), plus a short BP probe on a second copy (/tmp/p17b:
gx_load_bp write log + pixel-stage dump at the first zero branches,
1.7B cycles).

### The census — the transform wall is GONE

Full 7.0B-cycle census vs the pre-fix census (passes 11/15):

  metric        pre-fix (p11/15)   pass 17 (fixed CPU)
  draws         431                431
  verts         2,394              2,394
  rast_tris     862                862
  copies        707                707
  drop trivial  0                  0
  drop cull     0                  0
  drop clip     335                0
  zero bin      527                862
  rast_pix      0                  0

Same stream volume to the triangle; the split inverted completely:
335 + 527 = 862 — every triangle that used to die in the clipper (or
in the zero bin on garbage) now survives transform + clip with true
geometry, and every one of the 862 writes zero pixels.

### The pair, verbatim (draw 1; identical at the draw-63 and draw-202
### re-executions of the same display list)

FIRSTDROP: reason=zero draw=1 tri=1 cull=0 clipdis=0 proj=1 vp=(320,-240,1.67608e+07,662,582,1.67608e+07) pr=(0.00311279,0,0.00379944,0.00189209,-0.5,-0.5) V0:p=(-0.582092,0.267853,-0.5,1) ndc=(-0.58209,0.26785,-0.5) scr=(475.73,517.72,8380407.50) m=0 V1:p=(-0.582092,-0.127289,-0.5,1) ndc=(-0.58209,-0.12729,-0.5) scr=(475.73,612.55,8380407.50) m=0 V2:p=(0.588318,0.267853,-0.5,1) ndc=(0.58832,0.26785,-0.5) scr=(850.26,517.72,8380407.50) m=0
FIRSTXF:   draw=1 tri=1 V0:raw=(-187,70,0) slot=3 V1:raw=(-187,-34,0) slot=3 V2:raw=(189,70,0) slot=3 posmat3=(1,0,0,0,0,1,0,0,0,0,1,0)

Against pass 15's pair (raw = ±1e15 garbage, posmat3 = the 2^-14
scale, pr = (2.4e11, 0, 1.7e12, ...), all-clip): the raw positions
are now the exact s16 source values the pass-16 watchpoint caught
(-187, 70, 0 ...), posmat3 is identity, the projection is a sane
small matrix, and the post-transform positions land in NDC range
with on-screen screen coordinates. Draw 1's population is FIXED.

The final armed capture (draw 402, the fullscreen quad — pass 15's
second population):

FINAL FIRSTDROP: reason=zero draw=402 tri=803 cull=0 clipdis=0 proj=1 vp=(320,-240,1.67772e+07,662,582,1.67772e+07) pr=(0.003125,-1,-0.00416233,1,-0.5,-0.5) V0:p=(-1,1,-0.5,1) ndc=(-1,1,-0.5) scr=(342.00,342.00,8388607.50) m=0 V1:p=(1,1,-0.5,1) ndc=(1,1,-0.5) scr=(982.00,342.00,8388607.50) m=0 V2:p=(1,-0.997919,-0.5,1) ndc=(1,-0.99792,-0.5) scr=(982.00,821.50,8388607.50) m=0
FINAL FIRSTXF:   draw=402 tri=803 V0:raw=(0,0,0) slot=0 V1:raw=(640,0,0) slot=0 V2:raw=(640,480,0) slot=0 posmat0=(1,0,0,0,0,1,0,0,0,0,1,0)

Pass 15 read posmat0 as ALL ZEROS ("the game itself loads zeros into
posmat0 in-stream"). Post-fix, posmat0 is IDENTITY — the zeros were
a downstream symptom of the same float corruption, not a game
behavior. Both populations now carry true data end to end. Both
still write zero pixels.

### The park — byte-for-byte the pass-14 state

Ready mask 0x00000000 at every sample; frame counters in lockstep
(861/862 at 7.0B); pc in the idle trio 85% of quanta, ending
0x8007E18C. main2's queue @0x8021A67C: msgArray=0x8021A69C,
msgCount=10, firstIdx=0, usedCount=0, recvHead=0x80207868 — main2
itself, still enqueued on its own receive queue; it never woke and
no message was ever posted. Card: zero traffic, media untouched
0xFF, formatted=0 — still never addressed.

Device audit from the trace (whole run), against pass 14:
- DI: 6,670 command latches = 1 Inquiry (0x12) + 6,669 Reads (0xA8),
  error 0 throughout; the final read latched at cycle 4,053,224,225
  — the IDENTICAL cycle to pass 14. No new DI traffic.
- EXI: 539 transfers, all ch0/slot1; 167 sessions = 1 SRAM read
  (cycle 736,057, cmd 0x20000100, DMA 64 B -> 0x80207400) + 83 UART
  polls (all results 0) + 83 UART writes. Card (device 0): zero
  transfers. No new EXI traffic.
- DSP: 21 mails (16 CPU->DSP, 5 DSP->CPU consumed), cycles
  768,151-48,748,792: 0x80544348, 0x8071FEED, the task-init exchange,
  0x88881111, 0x80000062, 0x80000064 — pass 14's ledger exactly;
  silence after 48.75M cycles. No new DSP traffic.
- OSReport UART (reassembled, Shift-JIS, 1,101 payload bytes): the
  boot log is IDENTICAL to pass 14 and ends at the same byte:
  "...モジュール(/foresta.rel.szs)の読み込み完了 / module=803701c0 /
  result=00000001 / length=00eea5f8 / どうぶつの森 main2 開始 /
  ホットスタート(80407c70)" — then nothing. The log did NOT advance
  past 'main2 start'. The whole boot is deterministic to the cycle:
  the stfs fix changed only what the GX stream carries, nothing in
  the OS/device timeline.

### The first anomaly NOW — and the next wall, named by the BP probe

The first anomaly is draw 1 tri 1 as a ZERO: sane inputs, sane
transform, screen coverage that overlaps the EFB — and the pixel
stage writes nothing. The /tmp/p17b probe (BP write log + a dump at
the zero branch) shows why, and the mechanism is not in the
rasterizer at all:

- BP 0x59 (scissor offset): the game writes val=0x02ACAB — the
  correct standard value, (342,342) bias halves — at cycle
  26,792,857 and every frame thereafter (54 writes in 1.7B cycles,
  all identical). Our gx_load_bp stores 0x00000000 EVERY time:
  stored = (old & ~bp_mask) | (val & bp_mask) evaluates to zero, so
  the +342 bias cancellation in gx_divide_viewport / gx_build_pctx
  never happens (xoff=yoff=0 instead of 342,342).
- BP 0x20/0x21 (scissor corners): first writes land as
  bp20=0x000000, bp21=0x080000 — a few stray bits of the game's
  values, the rest masked away. BP 0x40 (zmode) first write also
  lands 0x000000.
- Resulting pixel-stage state at draw 1 (probe dump): bp59=000000
  bp20=000000 bp21=080000 bp40=000000 -> scissor (0,0)-(128,0): a
  129x1 strip on row y=0. Every vertex of every triangle sits at
  y >= 342 in biased screen space, so gx_shade_pixel's scissor test
  rejects every pixel of all 862 triangles -> rast_pix = 0 with a
  fully healthy geometry path. With the bias correctly cancelled,
  draw 1's triangle sits at (133.7,175.7)/(133.7,270.6)/(508.3,175.7)
  and the fullscreen quad at (0,0)/(640,479.5)/(640,0) — both
  squarely on-screen.
- Consistency check: everything value-INDEPENDENT in BP works —
  the EFB copy trigger (0x52) and PE finish/token strobes fire
  (707 copies/clears) — while value-dependent BP state (scissor,
  offset, zmode) is broken. One mechanism explains both halves.

NEXT WALL (named, not fixed — measurement pass): the BP register
write path loses the game's values: gx_load_bp's bp_mask semantics
(BP 0xFE) versus Dolphin's LoadBPReg, including what mask the game
stages before the 0x59/0x20/0x21 writes and whether our FIFO BP
routing applies the mask with the right polarity/scope. That is the
next pass's question, with Dolphin's BPMemory as the reference. If
the BP file takes the game's values, the scissor opens to the full
screen and this exact stream should produce pixels.

rast_pix = 0. No first frame; no first-frame.png. The game does
not advance past the pass-14 park. Nothing on the real PS3.
Instruments: /tmp/p17 (trace copy + p17-run.c + trace.log +
final-ram.bin), /tmp/p17b (BP probe copy + probe.err/probe.log).
## Pass 18 — FPR reconciliation + the BP mask fix: the first frame renders (black, and honestly so) (Dec 6)

Two jobs in one merge window: (A) reconcile the GX side's pass-17
FPR bundle (merge-patches-fpr17, filed at scratch/handoff-dec6-fpr17/)
against our pass-16 P16 fix; (B) fix the BP register write path
convicted by pass 17's probe. Then rebuild + the 7B boot.

### Job A — FPR reconciliation (lane-for-lane)

Her bundle restructures fpr_t to { double ps0, ps1 } with new
accessor names (gekko_lane0/gekko_set_lane0/gekko_fill). Our P16
already stores { uint64_t bits; uint64_t ps1; } — each lane's DOUBLE
BITS — with gekko_f64/gekko_set_f64 (SetPS0) and gekko_set_f64_fill
(Fill). Compared hunk by hunk:

- F1/F2 (storage + accessors): semantically identical to P16. Kept
  ours (names/layout unchanged; no tree-wide churn for zero gain).
- F3 (D-form 48-55): identical — lfs/lfsu Fill, lfd/lfdu SetPS0 by
  direct bits store, stfs = (float)lane0, stfd = lane-0 bits. Covered.
- F4a/F4b (scalar operands + writeback): identical — lane-0 double
  view; is_single (op 59, fres incl.) Fills, double (frsqrte incl.)
  SetPS0. Covered.
- F4c fmr group + frsp: identical — fmr/fabs/fneg/fnabs are lane-0 bit
  ops stored SetPS0 (PS1 untouched); frsp Fills. Covered.
- F4c fctiw/z: ONE GAP — hers adds the Dolphin/HW negative-zero rule
  (a zero result from a negative input sets bit 32 of the result
  pattern); ours lacked it. ADOPTED: code fix in the fctiw/z write
  (| ((q==0 && signbit(B)) ? 0x100000000 : 0)) + her F6b test.
- F4d mffs: identical (0xFFF8..|fpscr stored SetPS0). Covered — and
  already locked by our M2n block.
- F4e mtfsf: identical (low 32 bits of lane-0 bits). Covered (M2n).
- F5 indexed (535/567 Fill, 599/631 SetPS0, 663/695 lane-0 stfs,
  727/759 lane-0-bits stfd): identical. Covered.
- F6a/F6d (M1b/M2n test updates): layout adaptations for her storage
  names; our equivalents already assert the same behaviors. Not taken.
- F6c M1f2 tests: hers lock five behaviors P16 did NOT — ADOPTED,
  adapted to our names/layout, one strengthened:
  stfd-lane (stfd stores the lane-0 double bits 0x3FF8000000000000);
  lfd-ps1-untouched (lfd leaves PS1 alone — proven against a PRESET
  PS1 of 7.0f, stronger than her fresh-register ps1==0 check);
  frsp-fill; fadd-ps0only (double fadd preserves dest PS1);
  fmr-ps0only (fmr preserves dest PS1). Her stfs-convicted and
  lfs-fill duplicate P16's psq_l W1->stfs and lfs fill — not doubled.
- Paired-arithmetic judgment (her deliberate keep #1): OUR C tree
  also keeps float-rounded lanes — every paired-single result passes
  through ps_f32() (intermediate madd terms are computed in double,
  then rounded once to float), and the results are test-pinned
  (M1d). So our tree AGREES with her keep, not with Dolphin's
  internal double-lane representation; the divergence from Dolphin
  is noted here, unconvicted by any trace, and NOT changed. Her JS
  twin is likewise float-valued by construction.
- J1-J3 (JS twin): applied in full to src/gc-core.js — the audit
  found the twin never packed lanes but had NO lfs/stfs at all; the
  hunks add both ops with Dolphin lane rules (lfs Fills, stfs stores
  ps0) + CYCLES entries + the 4 mirror tests. JS cpu suite is now
  35/35 (was 31/31). (Standalone gc-core-only node run still shows
  the pre-existing "di register block" failure — it needs GCDISC
  loaded; verified identical with the J-hunks reverted. The full
  16-suite runner is OVERALL PASS, determinism true.)

Host suites after Job A+B: 18/18 ALL GREEN (gekko incl. the 6 new
P18 tests; gx-core incl. the 8 new BP tests below). No test weakened.

### Job B — the BP mask fix

Dolphin reference (fetched this pass: VideoCommon/BPStructs.cpp
LoadBPReg + BPMemory.h): 
  newval = (oldval & ~bpmem.bpMask) | (value & bpmem.bpMask);
  if (reg != BPMEM_BP_MASK) bpmem.bpMask = 0xFFFFFF;
The mask is valid for the NEXT BP write only, then resets itself.
A write to 0xFE is masked by the current mask (the mask register is
its own target: new = value & old_mask) and does not reset. BPInit
sets bpMask = 0xFFFFFF. BPWritten receives the masked newvalue.

Our old gx_load_bp had the same combine formula but NEVER reset the
mask — and special-cased 0xFE as a plain store.

The staged mask in AC's stream (BP write trace on an instrumented
copy of the merged tree, first 40M cycles, all 174 BP writes logged):
exactly ONE mask write in the whole window — cycle 26,792,607:
cmd=FE val=0x080000 (mask_before=0xFFFFFF), staged for the very next
write (cmd=0x00 gen-mode, val=0x000001: clear bit 19, preserve the
rest — the classic SDK field update). On hardware the mask is
consumed by that write; in our old code it persisted, so every
subsequent BP write stored only bit 19 of its value: bp20 =
0x156156 & 0x080000 = 0, bp21 = 0x3D5335 & 0x080000 = 0x080000,
bp59 = 0x02ACAB & 0x080000 = 0, bp40 = 0 — pass 17's stored values,
reproduced arithmetically.

Fix (gx.c gx_load_bp only): Dolphin's lifecycle exactly — combine
with the staged mask, store, reset bp_mask to 0xFFFFFF after every
non-0xFE write; a 0xFE write stores val & bp_mask and does not
reset; side effects (0x45/0x47/0x48/0x52) now receive the masked new
value (Dolphin's BPWritten newvalue; in every real stream the mask
is 0xFFFFFF at those writes, so the 707-copy behavior is preserved
— verified in the run census below).

Locking selftests (gx_core_selftest, new BP block): reset-state
mask == 0xFFFFFF; full-width write stores 0x02ACAB at 0x59; the AC
sequence byte-for-byte (stage 0x080000 -> gen-mode write stores
0xF7FFFF and resets the mask -> 0x59/0x20/0x21 store 0x02ACAB /
0x156156 / 0x3D5335 in full); the partial-mask formula on an
unrelated pair (mask 0x0F0F0F over old 0xAAAAAA with val 0x123456
stores 0xA2A4A6); mask self-masking (FE 0x080000 then FE 0xFF0000
leaves 0x080000) + consumption; and the same 3-write sequence driven
through the FIFO byte stream (routing proof).

### Rebuild + regressions

Rebuilt via the rebuild recipe with the full current object list
(19 objects incl. gx, gx_raster, si_pad, exi_card; LIBS without
-lsysmemory): dcellphin.self 214,656 B, dcellphin.pkg 286,176 B
(pass 16: 213,744 / 285,376). RPCS3: guest selftest ALL GREEN;
min.dol loaded (entry 0x80004000) and ran; Swiss halt identical to
baseline (DSI(load32) @0x10000000, cycles=25, pc=0x002C7F38).
test.dol restored to min.dol (md5 699351e02e044682c717c718cf61db0a).

### The run

### The run

Host harness on the merged tree (7,000,022,093 cycles, AC from its
CISO, pad ch0, fresh card A):

    draws=431 verts=2,394 tris=862 drop=0 (triv 0, cull 0, clip 0)
    zero=0  rast_pix=41,332,310  copies=707 clears=707

Against pass 17: draws/verts/tris/copies identical (the stream is
the same stream); the zero bin went 862 -> 0 and rast_pix 0 ->
41,332,310. Every triangle the game draws now lands pixels. The
FIRSTDROP/FIRSTXF pair never captures this run — the anomaly class
it exists to catch no longer occurs; an empty pair is the result.
Pixels start flowing during the boot draws (~1.27B cycles) and the
total saturates at 4.5B when the draw stream ends; copies continue
to 707 as the display thread keeps presenting the frame.

Stored BP state at end of run (the fix, verified in situ): mask back
at 0xFFFFFF; bp59 = 0x02ACAB (the game's scissor offset, stored in
full); bp20 = 0x156156; bp21 = 0x3D5334 (the game's own last write;
its first write was 0x3D5335); bp40 = 0x000006 (zmode, sane);
bp00 = 0x000010 (gen mode after the masked bit-19 clear and later
full writes). A second identical run reproduced every number.

THE FRAME: the XFB (dst 0x00241460, 640x480, stride 1280) was dumped
and converted to first-frame.png in this tree's root. Its content is
uniformly black — and the black is honest, not a pipeline failure:
a pixel-level probe on the first shaded pixels shows cupd=1 (color
update enabled), blend on, bp41=0x0054AD, and the TEV stage itself
outputting (0,0,0,255). The rasterizer writes exactly what TEV
computes; for this boot population TEV computes black. The boot
draws are textured, and texture upload/fetch remains the deferred
M9b path — that is the named next wall for picture CONTENT. What
pass 18 proves is the frame pipeline end to end: transform, clip,
scissor, shade, write, copy — 41.3M real pixels presented through
707 EFB->XFB copies. The first frame in the project's history is a
black frame, rendered correctly.

Park status: unchanged, byte-for-byte the pass-14 picture (ready
mask 0 at every sample, frame counters 861/862 in lockstep, main2's
queue usedCount=0 with recvHead pointing at main2 itself, card
never addressed, media untouched). As predicted, the BP fix does
not touch that thread — it is a framework-event wait, not a
graphics wait. Next walls, in order: texture content (M9b TMEM/TLUT
upload path), then the park.

## Pass 19 — the texture pass (M9b): five texgen bugs convicted, TLUT/CI/bilinear implemented — and the black is the game's own stream (Dec 7)

Method per the brief: trace first on an instrumented copy
(/tmp/p19/, per-map sample accumulators, per-draw state + sample
summaries, raw stream and XF dumps), build only what the evidence
demanded, Dolphin sources fetched fresh as the semantic reference
(BPMemory.h, XFMemory.h, CPMemory.h, BPStructs.cpp,
TransformUnit.cpp, SWVertexLoader.cpp, TextureCacheBase.cpp).

### The texture inventory (what the boot population actually uses)

- A sampler already existed (M9b v1): tiled fetch for I4/I8/IA4/IA8/
  RGB565/RGB5A3/RGBA8/CMPR, LOD0, NEAREST only. Deferred: CI4/CI8/
  CI14X2 (white fallback), mipmaps, bilinear, TLUT entirely.
- The whole 7B-cycle boot contains exactly TWO alternating draws:
  335x a textured quad (376x104 at (-187..189, 70..-34), vertex
  color (170,170,170,170)) and 95x a fullscreen black fade quad
  (color (0,0,0,248), texen=0), plus one unflushed final draw.
  There are NO J3D/model draws in the boot population at all.
- Exactly ONE texture is ever sampled: map 0 = 376x104, format 0
  (I4), base 0x000BE460, wrap clamp/clamp, mag LINEAR, min
  NearMipLin. 11,902,550 samples in 7B cycles — every one on map 0.
  Maps 1-7 are programmed 8x4 fmt-1 stubs, never sampled.
- The image bytes ARE in guest RAM (uploaded by the game's own
  stream; no upload step of ours was missing them): 7,977/19,552
  nonzero bytes. Decoded offline with an independent I4 decoder,
  the image is the Nintendo logo — white wordmark on black,
  15,339/39,104 nonzero texels, nonzero bbox (10,9)-(366,95).
- TEV stage 0 for the quad: color = TEV-register Color1 + TexColor,
  alpha = TexAlpha. Our combiner field order re-verified against
  Dolphin's TevStageCombiner — matches; no TEV bug.

### Why every sample was black — the game's own stream

The textured quad's vertex format (the game's own DL writes CP
0x50 VCD_LO = 0x00002200, CP 0x60 VCD_HI = 0) carries position +
color ONLY — no texcoord attribute (16 B/vertex, stream stays
coherent). Texgen 0 is Regular, source row 5 = Tex0 — an absent
attribute, which Dolphin's SW loader also leaves at (0,0). A
constant input through any matrix chain is constant: the game's
own stream specifies a constant texcoord for this draw, so it
samples one texel forever — texel (0,0), which is black (the logo
bbox starts at x=10, y=9). The DL itself was decoded from guest
RAM (14 ring copies): it programs SETIMAGE0-3, SSIZE0/TSIZE0,
matindex, identity matrices at pos slot 0, tex slot 60, normals,
the texgen ladder, TREF/TEV/fog/ind state — a deliberate SDK
state setup, not corruption. Interpretation (stated as such): the
two alternating draws are a pre-framework state-init/clear
pattern; the content draws presumably come only after the
framework event that never fires (the pass-14 park). On any
faithful implementation, Dolphin SW included, this exact stream
samples a constant black texel.

### Five real texgen divergences in OUR code — all fixed

Confirmed one by one against the fetched Dolphin sources:

1. SU texcoord scale read from the wrong registers: code read BP
   0x30+k's low half as S scale and its HIGH half as T scale.
   Dolphin: SSIZE_k is BP 0x30+2k, TSIZE_k is BP 0x31+2k, each
   low-16 = scale-1. Effect: every T coordinate was scaled by 1
   instead of the texture height.
2. Matrix-index packing: code extracted tex-matrix indices
   byte-aligned. Dolphin CPMemory packs 6-bit fields back-to-back
   (Pos 0-5, Tex0 6-11, ...). AC's matindex 0x3CF3CF03 means
   Tex0MtxIdx 60 (where the game loaded an identity), not 15.
3. xf_mat24 (AB11) dropped constant terms: Dolphin's
   MultiplyVec2Mat24 is (x, y, 1, 1) — both m[2] and m[3]
   contribute; ours added only m[3]/m[7]. Same class for STQ+AB11
   (Dolphin ignores v[2]; new xf_mat34_ab11 used for that form).
4. Dual-tex post matrix read from the wrong XF region: code read
   position-matrix space; Dolphin reads xfmem.postMatrices at
   XF 0x0500 + index*4.
5. q==0 texgen special case: Dolphin halves and clamps to
   [-1,1] and does NOT scale back up; ours clamped then doubled.

With all five fixed in the instrumented copy, the faithful chain
gives texgen output (0,0,1) -> texel (0,0) constantly: 568,480
samples, all (0,0,0,255). The texture path is now Dolphin-
faithful; the frame stays black because of what the parked game
draws, not because of texture fetch.

### Implemented in the merged tree

- gx_raster.c: the five texgen fixes above.
- TLUT + paletted formats: gx.h gains gx.tmem (1 MB TMEM shadow,
  allocated in gx_init beside the EFB, preserved across gx_reset,
  cleared on reset); gx.c BP 0x64 (LOADTLUT0) latches the source,
  BP 0x65 (LOADTLUT1) copies ((count>>10)&0x7FF)*32 bytes from
  guest RAM at the latched source into the TMEM shadow at
  (value&0x3FF)<<9 — Dolphin BPStructs semantics. gx_tex_fetch
  gains CI4 (8x8 tiles, high nibble first), CI8 (8x4), CI14X2
  (4x4, BE u16, index & 0x3FFF) reading palette entries from the
  TMEM shadow at the TX_SETTLUT offset; gx_tlut_decode implements
  IA8 (I=high byte, A=low byte), RGB565, RGB5A3 (both branches).
  The white fallback (rast_texfb) now fires ONLY for unknown
  formats and CI with invalid TLUT format 3 (which Dolphin
  rejects).
- Bilinear filtering at LOD0 honoring TX_SETMODE0: mag bit picks
  LINEAR/NEAREST when magnifying; min filter picks LINEAR iff in
  {1,3,5} when minifying. 2x2 neighborhood around (s-0.5, t-0.5),
  per-neighbor wrap. Minification is estimated per triangle in
  gx_raster_tri (max texel-distance-per-screen-pixel over the
  three edges, w-divided texcoords) and threaded through a local
  pctx copy into the TEV stage's sampler calls.
- Selftests: T8/T9 setups corrected to the Dolphin register
  layout (bp[0x30]=7 AND bp[0x31]=7 — the tests had encoded the
  buggy combined-half layout; assertions unchanged, identical).
  New locking tests: T19a CI8+RGB565 TLUT exact green; T19b
  CI4+IA8 TLUT exact (128,128,128,64); T19c bilinear blend of an
  I8 column gradient (result strictly between the two NEAREST
  candidates); T19d matindex 6-bit packing + mat24 AB11 constant
  column (three-way distinguishing: correct=224, old-index=0,
  old-mat24=128). One real bug found by the new tests: gx_reset
  memset wiped the tmem pointer (and gx_init, called after the
  first allocation site, wiped it too) — allocation now lives in
  gx_init and gx_reset preserves + clears the shadow.

### Verification

- Host-test: 18/18 ALL GREEN (incl. T19a-d).
- JS suite: OVERALL PASS (cpu 35/35, raster 26/26, determinism
  true). The JS twin was NOT mirrored: its sampleTex implements
  only I8+CMPR, so pass-19 scope (CI/TLUT/bilinear + the five
  texgen fixes) is not a cheap mirror — it is her side's
  follow-up, flagged in the pass-19 note.
- Rebuilt with the rebuild recipe + full 19-object list:
  dcellphin.self 217,760 B, dcellphin.pkg 289,408 B (PKG magic
  7f504b47 verified; staged test.dol = min.dol, md5
  699351e02e044682c717c718cf61db0a). Pass 18: 214,656 / 286,176.
- RPCS3: guest selftest ALL GREEN; Swiss halt identical
  (DSI(load32) @0x10000000, cycles=25, pc=0x002C7F38);
  test.dol restored to min.dol.

### The run

Host harness on the merged tree (7,002,666,544 cycles, AC from
its CISO, pad ch0, fresh card A):

    draws=431 verts=2,394 tris=862 drop=0 (triv 0, cull 0, clip 0)
    zero=0  rast_pix=41,332,310  copies=707 clears=707
    texfb=0 tevcmp=0 errors=0

Identical census to pass 18, rast_pix identical to the pixel.
texfb=0 across 11.9M samples: no format on the boot path falls
back any more. The XFB (0x00241460) was dumped to
first-visible-frame.png and READ: uniformly black — a single
distinct YUYV value, Y=16 (video-range black), U=V=128; the EFB
at dump time holds a single (0,0,0,0) value after the final
fade. The frame is black for the reason established above: the
only textured draw in the parked boot population specifies a
constant texcoord and samples the logo's black corner texel,
and the other draw is a black fade. That is the game's stream
rendered faithfully, not a texture-path failure.

Park status: unchanged (census byte-identical; the trace runs
re-verified main2 blocked on its producerless queue). The
visible frame now waits on the pass-14 framework event, not on
textures. Per Charlize's Dec 7 ruling, the black frame still
does not count for release — no public posting.

Deliberately not done: mip levels beyond LOD0 (the boot texture
is minified in places, but LOD0 with the correct LINEAR base is
what the evidence demanded this pass; full mip chains are a
later wall); JS-twin mirror (above); any change to the
constant-texcoord draw (the game's own stream — "fixing" it
would be faking content).
## Pass 20 — the framework-event hunt: a full producer census from boot — nobody was ever going to send (Dec 7)

Method per the brief, in its order: (1) producer census from cycle 0
on an instrumented copy (hooks at OSInitMessageQueue / OSSendMessage /
OSReceiveMessage / OSJamMessage + the DOL wrapper stubs, store
watchpoints auto-registered on every queue struct + array at
creation, EXI ch0-slot1 transfer log); (2) the hot-start suspect,
checked against Dolphin's fetched Boot_BS2Emu.cpp; (3) alarms +
callbacks; (4) SRAM re-judged only on evidence. Job B: her side's
pass-19 BP bundle reconciled. Merged tree changes ONLY where the
brief sanctioned them (Job B test adoption); no fix was convicted,
so no runtime code changed.

### 1. The census (4,602,682,050 cycles, AC from its CISO)

- 43 message queues created in the whole run; every send/jam/receive
  on every one of them logged with cycle, caller LR and stack
  pointer. The complete send graph is in scratch/p20/census-4p6b.log
  with the harness's per-queue table.
- main2's queue (0x8021A67C, array 0x8021A69C, 10 slots): created at
  cycle 3,985,267,851 by main2 itself (via the DOL wrapper
  0x8005FF74 -> OSInitMessageQueue). Exactly ONE receive ever: the
  blocking one at cycle 4,053,539,445 (flags=1). ZERO sends, ZERO
  jams, in 4.6B cycles. Store-level proof: after the init stores, the
  only writes to the queue struct are main2's own blocking-receive
  bookkeeping (the boot thread linking itself into queueSend/
  queueReceive). No thread, callback, dispatcher or alarm handler
  ever wrote to it, and no code ever loaded its address except
  main2's own registration store (cycle 3,985,271,715, inside the
  REL listener-registry call at 0x80405EC8).
- The "_unresolved" scare from the wiped p19 dump is CLOSED: the
  word at main2's blocking-receive call site (0x80407C48) in the
  fresh final RAM is 0x4BC584D5 -> branches to 0x8006011C, the DOL
  OSReceiveMessage wrapper, exactly as the offline relocation
  simulator predicted. The REL loader patches module-0 imports
  correctly; the _unresolved stub (0x80370354) was executed ZERO
  times in the run (hook count 0). The earlier reading was an
  artifact of the stale dump.
- The chain that feeds main2, fully attributed by stack pointer:
  * boot/main2 thread -> DOL job queue 0x800DE578: 3 sends (msg =
    job struct 0x817FFDBC), from the DOL job-submit helper
    (LR 0x80067E88). prio-8 thread consumed all 3 and is blocked
    for a 4th.
  * prio-8 thread -> 0x800DE408: 205 sends (LR 0x80067668);
    prio-6 thread consumed 205 and is blocked for the 206th.
  * prio-6 thread -> REL queue 0x817F7D48: 205 sends
    (LR 0x80067918); prio-8 thread consumed all 205 (its worker
    loop receives here, LR 0x800676EC) — the 205s are one token
    circulating prio-6 <-> prio-8 at a metronome ~315,258-cycle
    cadence, i.e. timed machinery working, not a data backlog.
  * prio-8 thread -> REL ack queue 0x817FFDE8: 3 sends (job
    results), boot thread consumed all 3. All three synchronous
    jobs main2 submitted COMPLETED with acks.
  * The REL display pipeline is alive at the end of the run: frame
    queue 0x80227618 (565 sends, last at cycle 4,600,801,410) and
    the REL display queues 0x812F508C / 0x812F50AC / 0x812F4CC0
    (154/154/152 sends, last sends within the final 2M cycles).
  * Two more REL framework queues are as dead as main2's: the REL
    heap thread's queue 0x812F35E0 (0 sends, its thread blocked on
    it since creation) and 0x812F50CC (0 sends, 0 receives — never
    used at all).
- EXI census: 539 transfers, ALL ch0 slot 1 (the IPL/MX device):
  1 SRAM DMA read (cycle 736,451, 64B -> 0x80207400) + 538 UART/
  OSReport IMM transfers. ZERO slot-0 transfers: the memory card
  is never addressed, and no RTC read is ever issued — the game
  never asks, so our not answering cannot be the gate.

### The verdict on the producer

main2 did everything right and so did the machine. main2 created
its queue, registered (ctx, queue) with the REL's own listener
registry (REL function 0x80405EC8; the registry's dispatcher posts
event messages — object+0x20 / object+0x40 — to registered queues
via the OSSendMessage wrapper when a registered object's event
state fires), created its threads, ran GX setup, submitted three
jobs through the DOL job system and collected all three acks, then
entered its drain-or-block event loop. NO dispatch to main2's
registration ever occurred. And the REL framework's own worker
(the heap thread) is parked on a queue with zero sends too: the
REL's internal event source never fired for anyone. The missing
producer is not an OS thread, device, callback or alarm on our
side of the line — it is a state transition inside the REL
framework's own state machine (the 0x80405EC8 registry + its
notify path at 0x80405F6C) that on hardware follows from the
framework's per-frame/scene processing, and here never happens.
Per the standing law, nothing was faked: no send was synthesized,
no thread was force-woken. The next suspect is named precisely:
the REL notify path (0x80405F6C) and whatever REL code was
supposed to call it — most plausibly driven from the framework's
scene/process step, which itself appears to wait on the heap
thread's first message. That is a REL-internals reverse-engineering
job for a future pass, not an emulator-behavior fix.

### 2. The hot-start suspect — exonerated

- The "ホットスタート(%08x)" string is DOL data (VA 0x800AFE14,
  in the OSReport string-table region); the printed value
  0x80407C70 is the address of the REL function immediately after
  main2's loop function — a loader log line naming the REL entry
  it is starting, not a boot-mode confession.
- The DOL entry (__start, 0x80003100) reads the standard SDK boot
  halfwords at 0x800030E4 / 0x800030E6. Our M10 handoff leaves
  them zero. Dolphin's HLE boot leaves them zero too: fetched
  Boot_BS2Emu.cpp SetupGCMemory writes 0x20 (boot magic), 0x28
  (RAM size), 0x2C (console type), 0xCC (VI), 0xD0 (ARAM), 0xF8 /
  0xFC (clocks), the timebase preset at 0x30D8 and rfi stubs —
  and NO reset-code word anywhere. Our handoff writes the same
  set (plus the apploader's FST pointers at 0x34/0x38/0x3C and
  the BS2 DiscID drive-state step). There is no reset-code
  divergence from Dolphin to convict.
- And the branch, whichever way it reads, skipped nothing: every
  framework thread was created and ran, the REL loaded and
  linked, GX initialized, jobs submitted and acked — all after
  the print. Hot start is not the gate.

### 3. Alarms + callbacks

- VI retrace: sends to the frame queue continue to cycle
  4,600,801,410 of 4,602,682,050 — the VI/retrace machinery fires
  at the end of the run, not just early. The REL display thread
  consumes them throughout.
- DVD + PAD completion paths: DI's ledger completed in pass 14
  and the DVD queues show their completion traffic in the census;
  the PAD queue shows its sends/jams early and then idles as the
  service it is. Both drivers' callback paths demonstrably work.
- Decrementer/timed machinery: the DOL contains the DEC write
  thunk (0x800786AC) and the exception-restore DEC path
  (0x800A8518); timed waits resolve throughout the run — the
  prio-6/prio-8 token cadence (~315,258 cycles, 205 iterations)
  is itself a timed mechanism firing late. An alarm handler can
  only wake main2 by sending to its queue; the census shows zero
  sends from any site, in any context, in 4.6B cycles. No live
  OSAlarm-shaped structure could be isolated from pointer-table
  noise in the final-RAM scan — stated plainly: if an alarm was
  the intended producer, its handler never ran, and nothing in
  the machine prevented it from running.

### 4. SRAM — pass 14's judgment stands, now with census evidence

The game issued exactly one SRAM read and zero RTC reads in the
entire run. The framework threads were all created and main2's
registration completed; the park is downstream of all of it. The
zero-filled SRAM remains a known inaccuracy of our EXI IPL device
(it discards IMM writes and zero-fills DMA reads), worth a
Dolphin-shaped SRAM on its own merits in some future pass — but
on this evidence it is not the gate, and per the brief it was not
touched.

### Job B — her side's pass-19 BP bundle reconciled

- Bundle filed at scratch/handoff-dec7-bp19/. Function verdict:
  APPLY NOTHING. Her 01-gx-hunks agree with our pass-18 gx_load_bp
  on the agreed sentence (combine, store, reset to all-ones, side
  effects on the masked value, 0xFE stages only). One corner
  differs and OURS is the Dolphin-faithful one: on a 0xFE write,
  Dolphin's LoadBPReg applies the combine formula to the mask
  register itself (a mask write stores value & old_mask); hers
  stores the plain value. Ours is locked by bp-mask-selfmask.
- Tests: of her six, four are covered by our pass-18 set
  (bp-mask-stage/once/ac/combine ≈ bp-mask-staged / bp-ac-sequence
  / bp-partial-mask family). TWO asserted things ours didn't and
  were adopted into the merged tree's gx.c selftest:
  * bp-mask-sidefx — token write 0x47 under mask 0x0000FF with
    value 0x001234 latches pe_token_pending == 0x34 (side effects
    see the masked value), bp[0x47] == 0x34, event armed; pe state
    disarmed after, as hers does.
  * bp-mask-fifo — her variant of the FIFO test: AC's real triple
    (FE <- 0x080000, 0x20 <- 0x080000, 0x59 <- 0x02ACAB) through
    the 0x61 WPAR byte path, asserting bp[0x20] == 0x080000 (a
    fully-masked-in value through the byte path — our
    bp-fifo-sequence checked the gen-mode field update instead).

### Verify + run

- Host-test: 18/18 ALL GREEN (gx-core PASS incl. both adopted
  tests; only the two known style-only GX warnings).
- JS suite: OVERALL PASS, determinism true (cpu 35/35, raster
  26/26, disc 15/15, pad 13/13, card 8/8).
- Rebuild (19-object recipe, LIBS without -lsysmemory):
  dcellphin.self 217,920 B, dcellphin.pkg 289,600 B (PKG magic
  7f504b47 verified; EBOOT.BIN 218,048 B NPDRM). Pass 19:
  217,760 / 289,408 — growth is the two adopted selftests.
- RPCS3 regressions: guest selftest ALL GREEN; Swiss halt
  identical (DSI(load32) @0x10000000, cycles=25, pc=0x002C7F38);
  test.dol restored to min.dol (md5 699351e02e044682c717c718cf61db0a).
- THE RUN (merged tree + census hooks, AC from its CISO,
  7,002,666,544 cycles): draws=431, rast_pix=41,332,310,
  copies=707, halted=0 — byte-for-byte the pass 18/19 stream.
  main2's queue at 7B cycles: sends=0, jams=0, recvs=1 — still
  parked. Frame queue sends reach 861 (last at cycle
  6,998,401,408): the VI/display pipeline is alive at 7B. EXI:
  539 transfers, all ch0 slot 1; the card is never addressed.
  unres_hits=0. No fix landed, so there is no new frame to dump:
  the frame is the same uniformly-black boot frame verified from
  disk in passes 18/19 — the visible frame still waits on the
  framework event, now precisely located inside the REL's own
  event state machine (see the verdict above).
