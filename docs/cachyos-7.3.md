# Arch / CachyOS Linux 7.3.6 build notes

The tested system used minimal Arch with the CachyOS RT-BORE packaging, not a complete CachyOS installation. Reference source: [cachyos-7.3.6-1](https://github.com/CachyOS/linux/tree/cachyos-7.3.6-1). Packaging: [CachyOS/linux-cachyos](https://github.com/CachyOS/linux-cachyos).

## Build a separate kernel

1. Install Arch build prerequisites (`base-devel`, Git, Python, etc.) and the dependencies in the matching PKGBUILD. Verify signatures and checksums.
2. Select the matching packaging revision for 7.3.6, use the `linux-cachyos-rt-bore` recipe, select an appropriate CPU architecture and a distinct package/release name (local build: `linux-audio-rt`).
3. Run `makepkg -so` as a normal user to prepare sources. Apply both patches as described in [the README](../README.md) to the prepared kernel tree. Verify changes to `sound/usb/{quirks.c,quirks.h,endpoint.c,format.c}`.
4. Run `makepkg -esL` from the packaging directory. Do not clean or prepare the tree again after manually patching. For automated builds, integrate both patches into the PKGBUILD's verified source list and patch application step.
5. Install the custom kernel and any matching headers needed using `pacman -U`. Verify the generated kernel, initramfs and bootloader entries using your distribution's hooks or corresponding mkinitcpio preset.
6. Keep the LTS kernel installed and default. With systemd-boot, test the custom kernel using `bootctl set-oneshot <entry-id>`. Verify network access, running kernel and ALSA before making it permanent. Roll back by booting the known-good LTS entry.

The exact local PKGBUILD revision and full .config have not been published or independently reproduced. These are build notes, not a turnkey recipe.

## Tested kernel configuration excerpt

```ini
CONFIG_PREEMPT_RT=y
CONFIG_SCHED_BORE=y
CONFIG_MZEN4=y
CONFIG_HZ=1000
CONFIG_NO_HZ_FULL=y
CONFIG_CGROUPS=y
CONFIG_SND_USB_AUDIO=m
CONFIG_R8169=m
CONFIG_BLK_DEV_NVME=m
CONFIG_EXT4_FS=y
```

Optional boot arguments used on the 8-core/16-thread Ryzen test host:

```text
isolcpus=domain,managed_irq,6-7,14-15 nohz_full=6-7,14-15 irqaffinity=0-5,8-13
```

Isolation is optional, not necessary for the DAC fix. CPU numbers depend on the host's topology. Keep cgroups for systemd and container workloads that require them.

A 60-second cyclictest observed maximum scheduling latency of 152 µs on stock Arch LTS and 33 µs on the custom RT kernel (multiple settings differed). In a separate isolated 96 kHz PCM silence test, the audio CPUs received 8.55 interrupt events/s, mostly rescheduling, and zero observed softirqs. These short measurements are not proof of better sound or guaranteed latency. The proposed 100 Hz kernel has not been validated and is not included.
