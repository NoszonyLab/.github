# NoszonyLab

Apps for [AsteroidOS](https://asteroidos.org), and tools for the Samsung Galaxy Watch 4. Made with the help of an LLM.
Unofficial: not affiliated with AsteroidOS, Samsung, Google, Spotify, Telegram or Home Assistant.

All of it was made for and tried on one watch only, a Galaxy Watch 4 44 mm (SM-R870) with AsteroidOS from meta-fresh.
What is *coming* is still being tested there. *Not tested* says what is known not to have been tried.

## Apps for AsteroidOS

**They need a nightly of AsteroidOS with Qt 6.11** on a 32-bit ARM watch (`armv7vehf-neon`). Nothing here runs on the
release 2.1, which has Qt 5 and is what AsteroidOS recommends: nightlies may be broken while it moves to Qt 6.

*Feed* is in [opkg-feed](https://github.com/NoszonyLab/opkg-feed) and in the releases of the repository, *coming* has no
released package yet, *build* has to be built.

| | What | Needs | Packages | Not tested |
|---|---|---|---|---|
| [asteroid-resources](https://github.com/NoszonyLab/asteroid-resources) | CPU, memory, processes, temperatures | | feed | |
| [asteroid-files](https://github.com/NoszonyLab/asteroid-files) | file browser | a round screen | feed | |
| [asteroid-ride](https://github.com/NoszonyLab/asteroid-ride) | cycling computer | a position source (meta-fresh, or geoclue in the image), see its README | coming | a ride outdoors, any other watch |
| [asteroid-heart](https://github.com/NoszonyLab/asteroid-heart) | heart rate over the day, not a medical device | heart rate sensor in sensorfw as in meta-fresh | coming | |
| [asteroid-assist](https://github.com/NoszonyLab/asteroid-assist) | Home Assistant Assist | microphone, Home Assistant at an `https://` address | coming | |
| [asteroid-charge-control](https://github.com/NoszonyLab/asteroid-charge-control) | charge limit | `batt_full_capacity` in the kernel | feed | |
| [asteroid-jukebox](https://github.com/NoszonyLab/asteroid-jukebox) | Spotify player | Wi-Fi, Spotify Premium, a Soloist key, iptables in the kernel | coming | headphones |
| [asteroid-perigram](https://github.com/NoszonyLab/asteroid-perigram) | Telegram client | a network connection | coming | |
| [asteroid-glide](https://github.com/NoszonyLab/asteroid-glide) | gesture keyboard | replaces a system library | coming | |
| [asteroid-phone-link](https://github.com/NoszonyLab/asteroid-phone-link) | internet through the phone | TUN in the kernel, the fork of AsteroidOS Sync | build | other phones |
| [asteroid-watch-manager](https://github.com/NoszonyLab/asteroid-watch-manager) | settings, faces and apps from the phone | the fork of AsteroidOS Sync; a paired phone is root | coming | other phones |
| [asteroid-gw4-aod-offload](https://github.com/NoszonyLab/asteroid-gw4-aod-offload) | always-on display of the sensor hub | Galaxy Watch 4 with meta-fresh only | build | battery use |

For the computer and the phone:

| | What | Needs |
|---|---|---|
| [asteroid-wff](https://github.com/NoszonyLab/asteroid-wff) | converts Wear OS watch faces to AsteroidOS | Python 3.11 |
| [AsteroidOSSync](https://github.com/NoszonyLab/AsteroidOSSync/tree/watch-manager) | fork of AsteroidOS Sync: Compose screens, internet, watch manager | Android |

## Galaxy Watch 4

| | What |
|---|---|
| [galaxy-watch-wireless-root](https://github.com/NoszonyLab/galaxy-watch-wireless-root) | root on One UI 8 |
| [galaxy-watch-wifi-recovery](https://github.com/NoszonyLab/galaxy-watch-wifi-recovery) | recovery with ADB over Wi-Fi: the way back |
| [gw4-oneui6-downgrade](https://github.com/NoszonyLab/gw4-oneui6-downgrade) | One UI 6 on the bootloader of One UI 8 |
| [gw4-kernel-4.19](https://github.com/NoszonyLab/gw4-kernel-4.19) | the kernel for it |
| [meta-fresh](https://github.com/NoszonyLab/meta-fresh) | AsteroidOS next to One UI 6 (SM-R870) |
| [gw4-boot-menu](https://github.com/NoszonyLab/gw4-boot-menu) | menu at power-on (SM-R870) |
| [wear-charge-control](https://github.com/NoszonyLab/wear-charge-control), [wear-magisk-modules](https://github.com/NoszonyLab/wear-magisk-modules), [modular-watchface](https://github.com/NoszonyLab/modular-watchface) | for Wear OS |

## How to try it

**Another AsteroidOS watch.** Start with asteroid-resources or asteroid-files, which need nothing special: the two lines
in [opkg-feed](https://github.com/NoszonyLab/opkg-feed). Read there first what trusting a feed means.

**A Galaxy Watch 4 (SM-R870).** In the order of the table above: root, then the recovery, One UI 6 with the kernel, and
meta-fresh, which starts from a DSU slot and leaves One UI in place. It needs an unlocked bootloader and can end in a
watch that does not start. Keep the stock firmware and the recovery.

## Disclaimer

No warranty. Flashing, rooting and running packages as root can break a watch or lose its data. Each repository has its
own license.
