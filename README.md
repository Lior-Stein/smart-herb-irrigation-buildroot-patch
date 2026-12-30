# Smart Herb Irrigation — Buildroot integration

This patch integrates the Smart Herb Irrigation application into the Raspberry Pi 5 Buildroot image used in the course.

## Buildroot base and application source

- Course archive: `rpi-buildroot-2026.08.tar.gz`
- Archive SHA-256: `ac5813e8a37d790b133d99f26436c975494b2689a2a8b97deb5a8b9d719325a1`
- [Application source repository](https://github.com/Lior-Stein/smart-herb-irrigation)
- Application commit: `cd585b74cdb694c1d8efbdae835ac77f82aa2539`

Buildroot fetches this commit from the application repository during the build. The build environment needs read access to that repository.

## Apply the patch and build

Extract a fresh copy of the course archive. Place this patch repository next to the extracted `rpi-buildroot-2026.08` directory, then run:

```sh
cd rpi-buildroot-2026.08
patch_file=../smart-herb-irrigation-buildroot-patch/0001-add-smart-herb-irrigation.patch

git apply --check "$patch_file" &&
git apply "$patch_file" &&
make BR2_EXTERNAL= raspberrypi5_irrigation_defconfig &&
make BR2_EXTERNAL=
```

The SD card image is generated at `output/images/sdcard.img`.

## Startup

The package installs `/usr/bin/irrigation`, `/etc/irrigation.conf`,
and `/etc/init.d/S99irrigation`. At boot, the script starts the application
with `--auto /etc/irrigation.conf`. The live Open-Meteo forecast requires
network access and uses the system CA certificate bundle.

## Verification

The package and full SD image built successfully. `git apply --check`
passed on a fresh extraction of the course archive. Boot verification of
the newly built SD image is pending.