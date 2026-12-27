# TWRP source patches

Fixes for `bootable/recovery` (twrp-11). Apply them from the root of the TWRP source before building:

    for p in device/lenovo/YTX705/patches/*.patch; do git -C bootable/recovery apply "$PWD/$p"; done

- `0001` fixes a random crash right after the PIN is accepted.
- `0002` stops `twrp sideload` from installing the zip a second time and crashing.
- `0003` keeps SIGPIPE ignored after a sideload, so TWRP is not killed when USB reconnects.

The files in `recovery/root/system/bin` must be executable (mode 755).
For incremental builds, run `mka installclean` and delete `out/soong/build.ninja` first.
Otherwise old libraries or missing GUI files can end up in the image.