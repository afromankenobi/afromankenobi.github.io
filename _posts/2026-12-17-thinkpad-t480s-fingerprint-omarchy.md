---
layout: post
title: "Getting Omarchy to recognize the fingerprint reader on my ThinkPad T480s"
tags: [linux, omarchy, thinkpad, libfprint]
---

The last paragraph of my draft said that an Omarchy update could replace my patched fingerprint driver. I got to test that theory before I even published the post.

I had the same symptom twice on my ThinkPad T480s. `lsusb` could tell me the exact model of the fingerprint reader. Ask Omarchy to enroll a finger, though, and apparently I didn’t have a reader.

```console
$ lsusb -d 06cb:009a
Bus 001 Device 005: ID 06cb:009a Synaptics, Inc. Metallica MIS Touch Fingerprint Reader

$ fprintd-list "$USER"
No devices available
```

Those commands ask different questions. A USB device can identify itself as soon as the computer discovers it. Fingerprint enrollment takes more work. This Synaptics reader compares prints on the chip, and the host has to pair with it and establish an encrypted session to ask for a match. Omarchy had both the fingerprint service (`fprintd`) and its driver library (`libfprint`) installed. In the library’s own hardware database, my exact reader appeared under “Known unsupported devices.” [libfprint supported devices](https://fprint.freedesktop.org/supported-devices.html)

## Finding a driver that worked with Omarchy

The first promising lead was `python-validity`. It understands this family of sensors and works with `open-fprintd`, a replacement for the usual fingerprint service. One detail changed my mind about using it for `sudo`. The `open-fprintd` maintainers say their service doesn’t check authorization on requests it receives over D-Bus. Since the point was to let a fingerprint approve administrative actions, I kept looking. [python-validity](https://github.com/uunicorn/python-validity) · [open-fprintd’s warning](https://github.com/uunicorn/open-fprintd#warning)

I nearly stopped at the official device list. What I’d missed was an open libfprint merge request, **!626**, adding a native Validity driver. A tester had already tried an earlier build on a ThinkPad X280 with USB ID `06cb:009a`. That was the first lead with both the right chip and the software stack I wanted to keep. I used revision `5db7da9` and its companion data package at `687c5ea`. [Native driver proposal and hardware test notes](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/626) · [Driver data](https://gitlab.freedesktop.org/ggiesen/libfprint-validity-data)

## Eight scans and a surprising rejection

For the first trial, I built only the Validity driver in a temporary directory. Its 203 unit tests passed. I ran it against the physical reader in a temporary service, with my regular login configuration still in place. The driver opened the sensor and accepted all eight enrollment scans from my right index finger. Then verification returned `NO MATCH`.

The diagnostic run explained it. Twice, the chip recognized my finger and returned the ID of a *different* stored record. The driver checked that ID against the specific enrollment I’d asked it to verify and rejected it. A successful scan and a failed identity check can happen on the same touch.

I chose to erase the enrolled prints on this particular machine. The reader reported two records before the erase and zero after I closed and reopened it. Clearing the database permanently removes every enrollment on the chip, including any used by another operating system. It was a separate decision about my old records, and you can install the driver without doing it.

## Installing the patch through pacman

Omarchy’s setup wizard talks to the system `fprintd`, so my temporary build was invisible to it. For the permanent install, I started with Omarchy’s `libfprint-git` package recipe and compared its pinned source with the proposed driver. I kept the full driver set and package name, bundled the required sensor data, and gave the local build release `5.1`. That let pacman track the upgrade and left Omarchy’s enrollment script using its usual dependency. [Omarchy package recipe used for the build](https://github.com/omacom/omarchy-pkgs/blob/912ae2497980fd9610920b758dc2ba597de82959/pkgbuilds/libfprint-git/PKGBUILD)

Before installing, I checked that the new library retained all 92 symbols exported by the stock build. All six unit-test suites passed, and the data package verified all 38 generated files. These commands show how to install and check the original November build. The updated recipe below uses a different name.

```bash
sudo pacman -U './libfprint-git-1:1.94.100.r10.g6f9479c-5.1-x86_64.pkg.tar.zst'
pacman -Qkk libfprint-git
fprintd-list "$USER"
```

Pacman reported 122 files checked and zero altered. The more satisfying result came from repeating the command that started the investigation. This time `fprintd-list` found one device, named it `Validity VCSFW Fingerprint Sensor`, and reported that my account had no fingers enrolled. I also asked the system service to claim and release the reader under my account. Both calls succeeded.

## Enrolling a fingerprint on Omarchy

Once the system service could open the reader, Omarchy’s built-in enrollment wizard was available.

```bash
omarchy setup security fingerprint
```

I enrolled my fingerprint and it worked systemwide on my T480s. Omarchy’s wizard configures the lock screen, `sudo` and graphical administrator prompts after a successful verification scan.

## December 7, according to pacman

On December 17 I was back to `No devices available`. I wanted to know when I’d lost the driver, so I checked the package history.

```console
$ grep 'upgraded libfprint-git' /var/log/pacman.log
[2026-11-19T02:20:01-0300] [ALPM] upgraded libfprint-git (1:1.94.100.r10.g6f9479c-5 -> 1:1.94.100.r10.g6f9479c-5.1)
[2026-12-07T10:20:57-0300] [ALPM] upgraded libfprint-git (1:1.94.100.r10.g6f9479c-5.1 -> 1:1.94.100.r10.g6f9479c-7)
```

That little `.1` was mine. I’d given my build the same name as the distribution package so Omarchy would find it. Pacman found it too. Release `7` replaced my `5.1`, and there was `06cb:009a` again, under “Known unsupported devices” in `/usr/lib/udev/hwdb.d/60-autosuspend-libfprint-2.hwdb`.

## Giving the package its own name

I checked the enrollment script again. The terminal version on my machine asks pacman which package owns `/usr/lib/libfprint-2.so.2`. If another package already supplies the library, the script keeps it. That gave me a way to leave both the wizard and `fprintd` alone.

I rebuilt the driver at [revision `fa2892d`](https://gitlab.freedesktop.org/ggiesen/libfprint/-/commit/fa2892d9f854a811b1f160c832831858469a01fc) with the same data revision as before. These are the three lines I care about in my [PKGBUILD](https://jorgevargas.io/assets/files/libfprint-validity-t480s.PKGBUILD.txt).

```bash
pkgname=libfprint-validity-t480s
provides=('libfprint=1.94.100' libfprint-2.so)
conflicts=(libfprint libfprint-git)
```

The [`provides` and `conflicts` entries](https://man.archlinux.org/man/PKGBUILD.5.en) let pacman satisfy `fprintd`’s dependency and keep two packages from installing the same library. The new name keeps a routine update to `libfprint-git` from replacing my build. The catch is that I now have to follow upstream fixes and rebuild it myself. Once Omarchy ships support for this USB ID, I can switch back with `sudo pacman -S libfprint-git`.

The comments at the top of the recipe show how to prepare the sources and build the package. It’s a snapshot for x86_64 and uses the exact Omarchy release `7` from my pacman cache for the documentation and introspection files. If you have a different version, check the files and the library interface before adapting it. The six test suites passed again, including 208 Validity tests, and all 38 data files verified.

After installing the new package I got `No devices available` one more time. The copy of `fprintd` that was running had started nine seconds before the package changed. I waited for it to exit on its own and tried again.

```bash
pacman -Qo /usr/lib/libfprint-2.so.2
fprintd-list "$USER"
fprintd-verify -f any
```

The library belonged to `libfprint-validity-t480s`. My right index finger was still listed. I put it on the reader.

```console
Verify result: verify-match (done)
```

Turns out I’d spent more time trying to remember how I’d installed the driver than the ThinkPad needed to remember my finger.
