# Radioddity DB25-D / DB25-D PRO Multimode Firmware

**A community-developed firmware fork focused on one radio: the Radioddity DB25-D and DB25-D PRO.**

Maintained by **KE5EUA** · Based on RadioFoundry and the DM32-NXDN-P25 project.

[Releases](https://github.com/ke5eua/Radioddity-DB25-D-PRO-NXDN-P25-M17-YSF-D-STAR/releases) · [Source code](https://github.com/ke5eua/Radioddity-DB25-D-PRO-NXDN-P25-M17-YSF-D-STAR) · [Report an issue](https://github.com/ke5eua/Radioddity-DB25-D-PRO-NXDN-P25-M17-YSF-D-STAR/issues)

## About this fork

This project focuses development on the Radioddity DB25-D platform, with the goal of getting the most out of its mobile-radio hardware. Rather than attempting to support every radio model, the fork prioritizes DB25-D-specific improvements, practical controls, audio routing and digital-mode experimentation.

The project builds on the existing RadioFoundry firmware architecture and the upstream multimode work. This fork is independent community firmware; it is not an official Radioddity firmware release.

## Project goals

- Make firmware development and testing accessible to DB25-D owners.
- Improve the radio's usability and leverage the hand-microphone and built-in speaker outputs.
- Develop and validate additional analog and digital radio modes on the DB25-D hardware.
- Maintain reproducible source-based builds and publish clearly identified firmware releases.
- Preserve existing codeplug and calibration data wherever possible.

## Modes and features

The current full DB25-D build compiles the following modes. Software compilation and host tests are not proof of complete on-air operation.

| Mode | Description | DB25-D status |
| --- | --- | --- |
| **FM** | Analog frequency modulation | Compiled; physical testing of this fork pending |
| **DMR** | Digital Mobile Radio | Compiled; compatible codec and radio validation required |
| **NXDN** | Narrowband digital radio | Experimental; hardware validation pending |
| **P25 Phase 1** | Digital voice | Experimental; hardware validation pending |
| **M17** | Open digital voice protocol | Experimental; hardware validation pending |
| **YSF** | Yaesu System Fusion | Experimental; hardware validation pending |
| **D-STAR** | Digital Smart Technologies for Amateur Radio | Experimental; hardware validation pending |

Actual availability depends on the board, selected build configuration, radio capabilities and codec support. The DM-32-specific P25 Phase 2 and 1.25 m bench profiles are not supported by this DB25-D build.

### DB25-D-specific speaker selection

The speaker-output modification allows the operator to choose between the hand microphone and the internal speaker.

Navigate to **Settings > Sound > Audio output**.

| Setting | Description |
| --- | --- |
| **Hand mic** | Routes audio to the hand-microphone speaker; default selection. |
| **Built-in** | Routes audio to the radio's internal speaker. |

The selection is saved across restarts. The hand-microphone amplifier is released when playback stops; existing audio-path switching and transmit muting are maintained.

The LCD backlight may darken during hand-microphone speaker playback because of the radio's hardware wiring. Actual audio and backlight behavior on the physical radio remain to be verified.

## Download firmware

### December 17, 2026 — Speaker Output Test Build

**Release tag:** `v2026.12.17-db25d-speaker`  
**Firmware version:** `537e7869-spk`  
**Source commit:** `15dab29`  
**Status:** Experimental pre-release

[View release notes and downloads](https://github.com/ke5eua/Radioddity-DB25-D-PRO-NXDN-P25-M17-YSF-D-STAR/releases/tag/v2026.12.17-db25d-speaker)

| Download | Contents |
| --- | --- |
| [Installation BIN](https://github.com/ke5eua/Radioddity-DB25-D-PRO-NXDN-P25-M17-YSF-D-STAR/releases/download/v2026.12.17-db25d-speaker/rfoundry_db25d-537e7869-spk_install.bin) | DB25-D first-stage loader and application (793,412 bytes). |
| [Complete build ZIP](https://github.com/ke5eua/Radioddity-DB25-D-PRO-NXDN-P25-M17-YSF-D-STAR/releases/download/v2026.12.17-db25d-speaker/DB25D-Speaker-Output-537e7869-spk.zip) | Both firmware images, source merge patch, build instructions, licenses and test logs. |
| [SHA-256 checksums](https://github.com/ke5eua/Radioddity-DB25-D-PRO-NXDN-P25-M17-YSF-D-STAR/releases/download/v2026.12.17-db25d-speaker/SHA256SUMS) | Verify download integrity. |

> [!IMPORTANT]
> This is experimental firmware. No physical radio was connected or flashed during this release's validation. Back up the original firmware, codeplug and calibration data before experimenting. Do not flash a DM-32 firmware image on a DB25-D.

The installation BIN contains the first stage and is the appropriate image format for the DB25-D vendor IAP route. The application-only BIN in the ZIP is not a substitute for that image.

### Codec requirements

Proprietary vendor AMBE codec code and tables are **not included** in this repository or the distributed binaries. A radio without a valid compatible codec slot requires an owner-supplied supported stock firmware for local codec merging. Without the required codec, codec-dependent digital voice is unavailable.

See the prepared RadioFoundry source tree's `codecs/README.md` for instructions. Keep stock material and codec-merged firmware out of Git and public releases.

## Build from source

The recommended build environment is Linux or WSL, using the C-SKY cross-compiler for the HR_C7000 / CK803S processor.

```bash
git clone https://github.com/ke5eua/Radioddity-DB25-D-PRO-NXDN-P25-M17-YSF-D-STAR.git
cd Radioddity-DB25-D-PRO-NXDN-P25-M17-YSF-D-STAR
```

For the source corresponding to the December 17, 2026 pre-release:

```bash
git checkout v2026.12.17-db25d-speaker
```

Install the Linux host dependencies (example for Debian/Ubuntu):

```bash
sudo apt update
sudo apt install -y git curl ca-certificates python3 build-essential \
  bison flex texinfo zlib1g-dev libgmp-dev libmpfr-dev libmpc-dev \
  xz-utils bzip2 patch unzip
```

Bootstrap the pinned C-SKY toolchain if it is not already installed:

```bash
SOURCES_ONLY=research/toolchain JOBS=8 sh tools/bootstrap_toolchain.sh
JOBS=8 sh tools/bootstrap_newlib.sh
```

Build the firmware and run the static stack check:

```bash
python3 tools/build_current.py --board db25d --jobs 8
```

> Always specify `--board db25d`. For compatibility with the upstream fork, the builder's default target remains `dm32`.

The build outputs are written to:

```text
build/current/build/db25d/
```

The generated installation and application BINs are `rfoundry_db25d_install.bin` and `rfoundry_db25d.bin`.

The release BIN was built with GCC 14.3.0, binutils 2.45.1 and newlib 4.5.0.20241231. Clean builds of the release tag use the matching source tree, but embedded version/build metadata may differ from the published BIN. See the build package README for detailed instructions and the optional local codec merge command.

The builder prepares the pinned upstream RadioFoundry tree, applies the fork's patch stack and does not flash or operate a radio. It resets that generated tree on rebuild; keep your own assets, backups and work outside it.

## Development and testing

| Verification — December 17, 2026 | Result |
| --- | --- |
| DB25-D compile and link | Passed |
| Speaker setting defaults and persistence | Passed |
| UI simulator | Passed — 3,380 flows |
| Radio core | Passed — 7,372 checks |
| Static startup and runtime task-stack budgets | Passed |
| Codec tool synthetic self-test | Passed |
| Application flash usage | 87.99% |
| RadioFoundry RAM usage | 79.61% |
| Physical radio and on-air verification | Pending |

To rerun the primary host tests after building:

```bash
make -C build/current/tests/host -j4 settingsTest uiFlowTest radioCoreTest
cd build/current/tests/host
./settingsTest
./uiFlowTest
./radioCoreTest
```

Results above refer to the specific published speaker-output pre-release, not arbitrary future commits. The static stack check is not a substitute for measuring live task stack high-water marks.

## Roadmap

- Validate both speaker outputs and audio levels on physical DB25-D hardware.
- Verify speaker behavior, backlight interaction and retained selection after reboot.
- Verify analog receive/transmit, codeplug and calibration retention.
- Validate digital-mode receive, transmit, audio quality and timing using appropriate test equipment.
- Improve DB25-D-specific controls, stability and usability.
- Publish reproducible builds with clear test results and known limitations.

## Contributing

Testing reports, bug fixes and improvements are welcome. When filing an issue, please include:

- Exact radio model and hardware revision, if known.
- Firmware version and build tag.
- Mode, active speaker output and steps to reproduce.
- Expected behavior, actual behavior and relevant non-sensitive logs.

Avoid posting proprietary firmware, codec data, private keys, personal codeplugs, calibration dumps or other protected information. Only transmit on frequencies and modes for which you have authorization.

## Credits and licensing

This fork stands on the work of the original developers and contributors:

- **KE5EUA** — DB25-D-focused fork maintenance and development.
- **[RadioFoundry](https://github.com/RadioFoundry/RadioFoundry)** — underlying firmware architecture and original authors.
- **[DM32-NXDN-P25](https://github.com/donttellmeimcute/DM32-nxdn-p25)** — multimode fork and development led by lyra XE1POC.
- **[Open25-DM32](https://github.com/tylerwatt12/Open25-DM32)** — earlier development by Tyler Watt and contributors.
- All contributors across the upstream projects whose work makes this firmware possible.

The fork's [LICENSE](https://github.com/ke5eua/Radioddity-DB25-D-PRO-NXDN-P25-M17-YSF-D-STAR/blob/main/LICENSE) is GPL-3.0-or-later. RadioFoundry's MIT license, original authorship and copyright notices, and applicable third-party licenses must be retained. See the source and release package's license notices for details. Proprietary vendor firmware and codec material are not distributed.

This is an independent amateur-radio development project and is not endorsed by or affiliated with Radioddity.
