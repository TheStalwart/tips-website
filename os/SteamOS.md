# SteamOS

[SteamOS](https://store.steampowered.com/steamos) is a highly opinionated immutable [ArchLinux](https://archlinux.org/)-based OS developed by Valve, aiming for great Handheld/Livingroom Gaming Console-like experience.

## Installing on non-Valve hardware

You need a motherboard with UEFI,
and a GPU that supports Vulkan and Wayland with no extra steps.
Oldest compliant as of 2026:

- AMD:
  - Theoretical: [GCN 1.0](https://www.techpowerup.com/gpu-specs/?architecture=GCN%201.0):
    - Desktop: 2012 Radeon HD 7000 series
    - Mobile: 2013 Radeon HD 8000M series (8000D and 8000G not supported)
  - Practical: [2016 RX 4xx Series](https://www.techpowerup.com/gpu-specs/?generation=AMD%20Arctic%20Islands)
- Intel: [2015 6th generation Core "Skylake" iGPU](https://www.techpowerup.com/gpu-specs/?architecture=Generation%209.0)

AMD GCN 1.0 _should_ work,
but late December build of 3.11 Preview
crashes when updating games in Game Mode,
and earlier builds can't boot into GUI at all.
Since Bazzite works fine in Game Mode on the same GPU -
i assume SteamOS will also eventually work on GCN 1.0,
as more patches are upstreamed to vanilla kernel.

If you have NVIDIA GTX 9xx or newer - [Bazzite](/os/Bazzite.md) is an option, but most games [i tested on GTX 1660 SUPER](https://docs.google.com/spreadsheets/d/1EZjM2UEp4BOFrTgkoYpacxS94z0WwJI-eyRh6DAf14E/edit?gid=63506070#gid=63506070) performed worse than on a regular non-debloated Windows 11 25H2. [RTX cards have the same issue](https://www.youtube.com/watch?v=URbW3j_GYKg). To improve Windows experience on handheld and TV setups, try [Xbox Full Screen Experience Tool](https://github.com/8bit2qubit/XboxFullScreenExperienceTool).

NVIDIA GPUs older than GTX 9xx don't support Wayland (so no "Game Mode") and require kernel downgrade and heavy customization to even have chance of performing at half the framerate of regular install of Windows 11.

When installing on non-NVMe storage, [a customized installation script](https://github.com/louij2/steamos_custom_install) is required.
[Versions older than 3.8 will fail to update on non-NVMe](https://github.com/ValveSoftware/SteamOS/issues/2055),
so use the following workaround to jump to 3.9:

```sh
umount /run/media/deck/var
steamos-select-branch main
steamos-update check
steamos-update
```

Since stable release of 3.8, to install on compatible hardware - follow [the official Installation and Repair instructions](https://help.steampowered.com/en/faqs/view/65B4-2AA3-5F37-4227).

If stable install media fails, try looking for newer nightly build.
Some of the [folders on Valve mirror](https://steamdeck-images.steamos.cloud/steamdeck/)
contain `steamdeck-repair-*.img.zip` files.

Recovery Live Image does not boot via Ventoy. You need a dedicated USB drive to run it.

As of November 2026, SteamOS OOBE will fail to recognize Ethernet if no compatible Wi-Fi adapter is detected.
Plug in a compatible Wi-Fi adapter,
or try [other workarounds documented by the community](https://github.com/ValveSoftware/SteamOS/issues/2514#issuecomment-5520879762).
After the OOBE, the SteamOS will work fine with just the Ethernet.

## Chainloader for non-UEFI motherboards

After a bootable instance of SteamOS was created in the previous step, the drive can be installed in some late non-UEFI systems and booted using Clover.
This was confirmed to work on 3rd gen Core i7, but failed on strictly legacy 1st gen Core i7.

Download `Clover-*-X64.iso.7z` from [Clover Release list](https://github.com/CloverHackyColor/CloverBootloader/releases), extract ISO file, and write it to USB drive using [Rufus](https://rufus.ie/en/). Make sure to select `Partition scheme: MBR`.

It's also theoretically possible to deploy Clover to a secondary HDD/SSD, which can also be used for Game Library storage.

## Updating from CLI

Check current version:

```sh
cat /etc/os-release
```

Check current update branch:

```sh
steamos-select-branch -c
```

List available update branches:

```sh
steamos-select-branch -l
```

Select a branch containing a newer build:

```sh
steamos-select-branch main
```

Check newer build availability:

```sh
steamos-update check
```

Install update (may get stuck at 0.0% for a while, let it cook):

```sh
steamos-update
```

## Button mapping in Game Mode

Short answer:

- STEAM: Shift+Tab or Ctrl+1
- OOO: Ctrl+Shift+Tab or Ctrl+2

Long answer: you really want to use a game controller,
because [the rest of the keybinds](https://blog.jadaml.website/2025/06/02/control-steam-deck-with-the-keyboard/)
are more of a workaround than intended control scheme.

## sudo in Desktop Mode

By default, "deck" user has no password set. To escalate privileges with `sudo`, you need to use `passwd` command first, to set a known password.

## Gaming performance inconsistency

It's a good problem to have, but the amount of [games that run _well_ on Linux](https://www.protondb.com/) in recent years outpaced the effort put into GPU drivers and other components of GUI pipeline. For some reason, things like [VSync toggle are still work in progress](https://wayland.app/protocols/tearing-control-v1) for some desktop environments.

[Testing Windows 11 vs Bazzite on the same build](https://docs.google.com/spreadsheets/d/1EZjM2UEp4BOFrTgkoYpacxS94z0WwJI-eyRh6DAf14E/edit?gid=63506070#gid=63506070) is disappointing, unless you're willing to trade some performance for better handheld or console-like experience.

With AMD GPUs, SteamOS and Bazzite in Game Mode use ~400MB less VRAM than clean Windows 11 instance. Ironically - NVIDIA GPUs, most affected by lower VRAM capacity, utilize the same amount of VRAM on Windows and Linux, and have worse Linux driver than AMD overall.

The unfortunate reality is, [more money does not mean more FPS](https://www.youtube.com/watch?v=ovOx4_8ajZ8).

## Steam UI and/or games are blurry

Because [Google can't fix Wayland support in Chrome for 7 years now](https://github.com/chromiumembedded/cef/issues/2804),
both Steam UI and games ran via Proton are output via X11,
and therefore don't do fractional scaling well.
Set desktop scaling to 100%/200%
or try forcing Wayland output for specific games
(but expect issues with overlays and Steam Input).

## Terminal access while in Game Mode

One option is to switch to `tty4` by pressing `Ctrl+Alt+F4`.
To get back - press `Ctrl+Alt+F1`.

The other option is to connect to the machine via SSH.

To run SSHd until next reboot:

```sh
sudo systemctl start sshd
```

To enable SSHd on every boot (not recommended):

```sh    # if you haven't set one
sudo systemctl enable --now sshd
```

## Debugging direct scanout

Since RDNA1,
Gamescope should be able to render games via direct scanout
if performance overlay and color grading are disabled.

To debug the options that force the game rendering through the compositor,
enable compositor debug marks:

```sh
gamescopectl composite_debug 1   # marks on
gamescopectl composite_debug 0   # off again
```

## Security Issues

SteamOS uses a single UNIX user for all Steam accounts.

As far as i see, saved passwords, sessions, cookies etc. are not encrypted by default, with no convenient way to enable storage encryption. If you log into e.g. Discord, your session can be stolen by _any other Steam account_ logging into Gaming Mode and switching to Desktop Mode.

## RAID-0 for Game Library

This guide assumes SteamOS is installed on `/dev/sda`,
and the drives to be used for RAID-0 volume are `/dev/sdb` and `/dev/sdc`.

Make sure the password for user `deck` is set and `sudo` is ready to use.

Clean out existing partitions from the hard drives,
then create a new btrfs volume spanning multiple drives:

```sh
sudo mkfs.btrfs -d raid0 -m raid0 -f /dev/sdb /dev/sdc
```

SteamOS will only automount ext4 volumes,
so the newly created RAID-0 array needs to be mounted manually.

Create a mount point:

```sh
mkdir -p ~/raid0-hdd
```

Discover the UUID of the created RAID-0 array:

```sh
sudo blkid -s UUID
```

Edit the `/etc/fstab` file,
e.g. with `sudo nano /etc/fstab`,
and add the a entry
to mount the array on system startup:

```fstab
UUID=00000000-0000-0000-0000-000000000000 /home/deck/raid0-hdd btrfs defaults,nofail,x-systemd.device-timeout=5s,compress=zstd:3,noatime 0 0
```

When updating, SteamOS sometimes resets the `/etc/fstab`,
so keep a backup in the home directory:

```sh
cp /etc/fstab ~/fstab
```

Mount the array and change root ownership
for SteamOS Game Mode to have write access:

```sh
sudo mount -a
sudo chown deck:deck ~/raid0-hdd
```

Open `Steam Settings -> Storage -> Add Drive`.
Steam should suggest `/home/deck/raid0-hdd` as a new Steam library folder,
select this path.
Optionally, `Rename Library` and `Make Default`.
