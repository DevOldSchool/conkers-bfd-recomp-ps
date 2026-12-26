# Building for the PS5 (experimental)

The game builds as a native PS5 homebrew title, for a console that runs homebrew (a jailbroken one;
tested firmware for the toolchain: 13.60). It is rendered by RT64 on Vulkan through Mihawk's PS5 port of
Mesa's RADV driver ([PS5_Vulkan](https://github.com/mihawk-99/PS5_Vulkan)).

Tested on a console on firmware 13.60, online with a Mac included.

## Build

Needs Docker (Linux, or macOS with Docker Desktop; Apple silicon works) and the recompiled code from
`tools/regenerate.sh`.

```sh
tools/ps5/build.sh            # deps (first time: RADV, SDK, PacBrew), configure, build, package
```

The steps can also be run one at a time: `tools/ps5/build.sh deps|configure|build|package`.

- **deps**, once per dependency volume: Mihawk's [PS5_Vulkan](https://github.com/mihawk-99/PS5_Vulkan),
  [PS5_Mesa](https://github.com/mihawk-99/PS5_Mesa) and
  [PS5_PayloadSDK](https://github.com/mihawk-99/PS5_PayloadSDK) at the commits `tools/ps5/build.sh`
  pins, and by PS5_Vulkan's own tools the payload SDK, the release build of RADV, `ps5-native-tool`
  and `runtime/libc.prx`; then PacBrew's prebuilt ports (v0.40.2, SDL2 among them). Building RADV
  takes the longest, the first time only.
- **configure**: RT64's `file_to_c` for the build machine, then CMake with `tools/ps5/toolchain.cmake`.
- **build**: the game, linked into the signed title by `tools/ps5/link-title.sh`.
- **package**: `dist/PPSA92064` (below).

The image is `conker-ps5-build` (`tools/ps5/Dockerfile`). `CONKER_GENERATED=<dir>` uses another
checkout's `build/us`. The dependencies (and the compiler cache) and the build folder are Docker
volumes, `conker-ps5-deps` and `conker-ps5-build`; `CONKER_PS5_DEPS_VOLUME` and
`CONKER_PS5_BUILD_VOLUME` name others, for CI or a build from scratch. `CONKER_BUILD_ARGS` is passed on to
Ninja. The title folder is `dist/PPSA92064`; `build/ps5/ConkersBadFurDayRecompiled.elf` in the build
volume is the title unsigned and with its symbols, for reading a crash report.

## Updating from the main project

This repository is the main project ([conkers-bfd-recomp](https://github.com/DevOldSchool/conkers-bfd-recomp))
with the PS5 port on top, and tracks it as the remote `upstream`. `tools/ps5/merge-main.sh` takes in
its changes and records which version of it this repository is level with:

```sh
tools/ps5/merge-main.sh v1.2.0     # the main project's release v1.2.0 (before a PS5 release)
tools/ps5/merge-main.sh            # its main, between releases
git submodule update --init --recursive
```

The title plays online as that version: `tools/ps5/main-version` holds it (and the commit), and
`tools/ps5/build.sh` builds with it as `CONKER_NET_VERSION`. Online play lets in only machines on
the same version, so the title plays with the desktop builds of that version: a PS5 release merges
the main project's release tag, and plays with that release. A merge that stops on conflicts is
finished by hand, then recorded with `tools/ps5/merge-main.sh --record <the same tag or main>`. The
build refuses a `main-version` whose commit is not merged.

The PS5 port changes the main project's files only in a few places, each behind `CONKER_PS5` (or
`if(PS5)` in CMake), so merges rarely conflict. Three files differ on purpose, and a conflict in them
keeps this repository's side:

* `README.md` is this repository's own (`git checkout --ours README.md`).
* `.github/workflows/release.yml` and `rom-build.yml` (the desktop releases and the regression
  build) are removed here: `git rm` them again. `.github/workflows/ps5.yml` builds the title instead.

A fresh clone adds the remote once:
`git remote add upstream git@github.com:DevOldSchool/conkers-bfd-recomp.git`.

## CI and releases

`.github/workflows/ps5.yml` regenerates the code from the ROM (from the private repository the
`rom` environment names, as in the main project) and runs `tools/ps5/build.sh all` on every push to
main, keeping the zipped title for three days. Nothing is cached between runs: the build's volumes
hold code made from the ROM.

A tag `NN.NNN.NNN` makes a draft release. The tag must be `contentVersion` in
`tools/ps5/sce_sys/param.json` (the version the console shows, and the one the homebrew catalog
takes), so a release raises that first, after merging the main project's release it goes with
(above). The draft carries:

* `PPSA92064.zip`: the title folder, `PPSA92064/` at its top,
  licenses included;
* `…-symbols.zip`: the unsigned program with its symbols, for reading a crash report's addresses;
* the complete source, submodules included, and the PS5 libraries' source at the pinned revisions;
* `SHA256SUMS.txt`.

The draft's text starts from `tools/ps5/release-notes.md`: fill in its first lines (what the version
brings) before publishing. The homebrew catalog shows a release's text as the app's notes, on its
page and in ProsperoStore, as plain text and cut after about 1,800 characters, so what changed comes
first and the install steps (where the ROM goes) last.

## Licenses

The package step writes `licenses/` into the title folder (`tools/ps5/package_notices.py`): this
project's MIT license, the GPL-3.0 (N64ModernRuntime, PS5_Vulkan, the payload SDK and `libc.prx`
make the title GPL-3.0 as a whole), every library's notice, and `SOURCE.txt` with the exact commit
and dependency revisions. Licenses the build does not keep are in `tools/ps5/licenses`; a library
added to the title needs an entry in `tools/ps5/package_notices.py`.

UNCENSORED's generated words (`assets/uncensored`: `fills.cuf`, `samples.cup` and their
`NOTICE.md`, non-commercial use only) go in the title folder's `uncensored/`, beside `eboot.bin`,
as the desktop packages put them beside the executable. Without them UNCENSORED says it is
unavailable in `conker.log`.

## Install

1. Copy `dist/PPSA92064` to `/data/homebrew/` on the console (FTP).
2. Put your own US ROM in that folder, as a `.z64` file (lower case). On the first
   start the game keeps its own copy; the file you added can then be removed.
3. Register the title (ShadowMountPlus or etaHEN) and start it from the home screen.

`tools/ps5/upload.sh` does the first two steps over etaHEN's FTP server:

```sh
PS5_HOST=<console's address> PS5_ROM=<your ROM> tools/ps5/upload.sh   # the whole title folder
PS5_HOST=<console's address> tools/ps5/upload.sh eboot.bin             # only what changed
```

The port is 2121 unless `PS5_HOST` names another (`<address>:<port>`); `PS5_DIR` changes
`/data/homebrew`.

`conker.log` in the title folder is the log, new each start; the last three runs' are kept as
`conker.1.log` (the latest) to `conker.3.log`. A line a minute gives the time and the memory left, so a
run the console ended without a crash report still says when. Crash reports are included: the signal, the
address and the return addresses found from the frame pointers. Its first lines say how much memory
the console gives the title and name any function the title imports that the console does not have
(a call to one would end the game). Saves and settings are in `conker-recomp-data` there.

The console starts the title with no environment variables, so the diagnostic switches a desktop
build takes from them ([diagnostics.md](diagnostics.md)) go in `conker-env.txt` in the title folder,
one `NAME=value` a line (`#` starts a comment). The title reads it at start-up and the log names each
one it set:

```sh
printf 'CONKER_MY_VIEW_ZOOM_LOG=1\n' > conker-env.txt
curl -T conker-env.txt ftp://<console's address>:2121/data/homebrew/PPSA92064/conker-env.txt
```

Delete it to turn them off again.

## Home screen

The package step writes the title's home-screen background (`sce_sys/pic0.dds` and `pic1.dds`,
3840x2160 BC7) from the project's background, `assets/background.webp`
(`tools/ps5/make_home_art.py`). `CONKER_PS5_BACKGROUND=<picture>` uses a 16:9 picture of your own
instead. The game's own art is
never used.

The console reads the title's home-screen files, music and age level once, when ShadowMount registers
the title: copies in `/user/app/PPSA92064/sce_sys/` and `/user/appmeta/PPSA92064/`, and rows in
`/system_data/priv/mms/app.db` (`tbl_contentinfo`: `snd0Info`, `pic0Info`, `pprAgeLevel`) and
`appinfo.db` (`tbl_appinfo` keys `AGE_LEVEL`, `_path_pic0_info`, `_path_pic0_info_time_stamp`,
`_path_snd0_info_time_stamp`). The shell rebuilds the `app.db` row from `appinfo.db` when the game
exits, so both must agree. A title registered before these files existed keeps empty
fields: register it again, or fill them in and restart the console. `tools/ps5/upload.sh` keeps the
`/user/appmeta` copy in step.

The title has no age restriction (`ageLevel` in `param.json` is 0 for every region), so the console's
parental controls do not hold it back. A title registered with an older version (00.001.003 or before)
keeps its old age level until it is registered again.

The home screen's music is the port's own: `tools/ps5/make_home_music.py` renders it (a low
drone and wind, soft rain and drips, two distant rolls of thunder; 42 s, 48 kHz stereo
WAV; needs NumPy). The console wants it as `sce_sys/snd0.at9`, 48 kHz stereo ATRAC9, and no
open-source encoder exists for that. The encoded file is in `tools/ps5/sce_sys/snd0.at9` (at9tool,
`-e -br 144 -wholeloop`: the console wants the loop chunk), and every package includes it;
`CONKER_PS5_SND0=<file.at9>` uses another. Never put music made from your ROM in the repository or a release.

## What differs on the console

| | |
| --- | --- |
| Memory | N64 memory is a kernel reservation backed by direct memory (`tools/patches/n64modernruntime-ps5.patch`); the RDRAM aliases are one direct allocation mapped three times (`src/runtime/memory.cpp`). |
| Display | plume presents through `VK_KHR_display` (`tools/patches/plume-ps5.patch`); SDL uses its offscreen video driver. |
| Shaders | RT64 compiles its ubershader pipelines on the calling thread: a thread that compiled with RADV crashes as it ends (`tools/patches/rt64-ps5.patch`). |
| Thread-locals | Emulated by the toolchain; a destructor registered before anything else keeps their C++ destructors ahead of their memory being freed as a thread ends (`src/platform/ps5_platform.cpp`). |
| Files | No working directory: relative paths are resolved against one the title keeps, starting at the title folder (`tools/ps5/ps5_paths.c`). No file dialog: `nfd` is a stub (`tools/ps5/nfd_stub.c`) and the ROM is found in the title folder. A save file put there over FTP belongs to root, so copying the new save over it fails; the save is then deleted and copied again (`tools/patches/n64modernruntime-ps5-save-copy.patch`). |
| Linking | RADV is linked into the title (PS5_Vulkan's recipe, `tools/ps5/link-title.sh`), with C library functions the SDK lacks (`tools/ps5/ps5_libc.c`) and a table of every import, so the start-up can name the missing ones. |
| DualSense | Adaptive triggers through `scePadSetTriggerEffect`; haptics and rumble synthesised as sound on the pad's vibration port (`src/platform/dualsense_ps5.cpp`). The `ps5.` lines of `feel.cfg` shape them: pitch, punch, the thud's roughness and length. |
| Debug menu | The console keeps the Create button for itself: L3 and R3 pressed together open the debug menu. |
| Players | The console lists every signed-in user as a controller: one whose pad is off holds no port, so players follow the order pads are switched on. |
| Mods | Code mods load as on a desktop: `.nrm` files in the title folder's `conker-recomp-data/mods` (copied there over FTP), and the built-in speedrun mod, which the build makes in the container. LiveRecomp's code goes in direct memory made executable with `sceKernelMprotect` (`src/platform/ps5_sljit`); the console refuses a title its JIT interface. A title cannot start itself again, so after a change the MODS page says APPLY AT NEXT START: close the game and start it again. |
| Not on the console | Router port mapping. |
