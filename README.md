# TEAC UD-701N Linux 7.3 USB audio fixes

**Experimental two-patch series for Linux 7.3.6, based on CachyOS `cachyos-7.3.6-1`.** The original Debian 6.12 fix and UmbrelOS documentation remain on [main](https://github.com/kodxana/linux-teac-ud701n-usb-audio-fix/tree/main).

Device: TEAC UD-701N, USB ID `0644:806b`. Test platform: MINISFORUM UM890 Pro (AMD Ryzen 9 8945HS / Zen 4), Arch Linux, custom kernel `7.3.6-1-audio-rt`.

## Why two patches?

1. [Use the selected PCM format for the USB mode switch](patches/linux-7.3.6-01-teac-mode-switch.patch). The ITF USB DSD DAC quirk selects DSD based on the alternate setting's advertised format mask, not the format selected for playback. Pass `ep->cur_format` to `snd_usb_select_mode_quirk()` and select native DSD only when it equals `SNDRV_PCM_FORMAT_DSD_U32_BE`. This ports the existing 6.12 fix; it modifies the shared ITF quirk, not only this TEAC device.
2. [Preserve 32-bit PCM for the TEAC](patches/linux-7.3.6-02-teac-restore-s32le.patch). The newer USB audio parser removes PCM formats from native-DSD alternate settings. The UD-701N uses the same alternate setting for native DSD and 32-bit PCM, with a vendor mode switch. Preserve the originally detected `S32_LE` bit for USB ID `0644:806b` without changing other DACs. Apply both patches in order.

Source: [CachyOS 7.3.6 tree](https://github.com/CachyOS/linux/tree/cachyos-7.3.6-1/sound/usb). These patch hunks were reconstructed from that source and the locally tested modifications, not copied from the test host. Other kernel versions may need adaptation.

## Test results (2026-11-28)

| Test | Result |
| --- | --- |
| Custom 7.3.6 RT kernel boots, SSH available | Pass |
| First patch only: S24_3LE / 96 kHz | DAC displays PCM 96 kHz |
| First patch only: S32_LE / 96 kHz | ALSA rejects format; altset 3 only exposes DSD_U32_BE |
| Both patches: S32_LE / 96 kHz, digital silence | Tester reports DAC displays PCM 96 kHz |
| Native DSD playback on 7.3.6 | Not yet verified |
| Full PCM/DSD transitions and sample-rate suite | Pending |
| Other DACs / vanilla Linux 7.3.x | Not tested |

The 96 kHz test verifies mode selection and the DAC display, not analog bit-perfect output or full playback stability. Earlier 6.12 native DSD512 results do not establish DSD playback on 7.3.6.

## Apply and build

Keep a working LTS kernel installed. Mute/disconnect your amplifier or headphones before testing: incorrect PCM/DSD switching can produce loud digital noise.

Obtain the matching kernel source and use your distribution's kernel build procedure. For Arch/CachyOS, see [build notes](docs/cachyos-7.3.md).

From the prepared kernel source root:

```bash
PATCH_DIR=/absolute/path/to/linux-teac-ud701n-usb-audio-fix/patches
patch --dry-run --fuzz=0 -p1 < "$PATCH_DIR/linux-7.3.6-01-teac-mode-switch.patch" &&
patch --fuzz=0 -p1 < "$PATCH_DIR/linux-7.3.6-01-teac-mode-switch.patch" &&
patch --dry-run --fuzz=0 -p1 < "$PATCH_DIR/linux-7.3.6-02-teac-restore-s32le.patch" &&
patch --fuzz=0 -p1 < "$PATCH_DIR/linux-7.3.6-02-teac-restore-s32le.patch"
```

Stop if any command fails. Do not reuse the 6.12 UmbrelOS deployment script for this build without adaptation.

## Verify

```bash
uname -r
modinfo -n snd_usb_audio
aplay -l
cat /proc/asound/UD701N/stream0
```

Altset 3 should advertise both `S32_LE` and `DSD_U32_BE`. With the amplifier muted:

```bash
sudo aplay -D hw:CARD=UD701N,DEV=0 -t raw -f S32_LE -c 2 -r 96000 -d 10 /dev/zero
```

The DAC should indicate PCM 96 kHz, not DSD 3.0M. Verify actual PCM and native DSD recordings using an appropriate player at safe volume. During playback, inspect `/proc/asound/UD701N/pcm0p/sub0/hw_params`; `DSD_U32_BE` confirms native DSD transport. Check PCM → DSD → PCM transitions, kernel logs and underruns. Do not use all-zero raw data as native DSD test material.

## Scope and licensing

These are experimental, version-specific Linux driver patches, not an official TEAC fix. No prebuilt modules or kernels are distributed. Linux-derived patch content follows the applicable Linux kernel licensing terms. No upstream acceptance or broad regression testing is claimed.
