# PrBoom core

These notes describe the PrBoom shared library in the Fluid U1 USB release.

- Source revision [ab781e69a8bdb1e8b086df960b09a786f69850f1](https://github.com/libretro/libretro-prboom/tree/ab781e69a8bdb1e8b086df960b09a786f69850f1)
- License [GNU GPL version 2](https://github.com/libretro/libretro-prboom/blob/ab781e69a8bdb1e8b086df960b09a786f69850f1/COPYING)
- Target Linux AArch64, glibc 2.38, Cortex-A53

The release includes a separate ZIP with the corresponding, unmodified PrBoom source. Extract it and run this command from the source directory with GNU Make and Zig available.

```sh
make -j4 platform=unix CC="zig cc -target aarch64-linux-gnu.2.38 -mcpu=cortex_a53" CXX="zig c++ -target aarch64-linux-gnu.2.38 -mcpu=cortex_a53"
```

The result is `prboom_libretro.so`, placed under `cores/` in the USB package. The package carries PrBoom’s COPYING and AUTHORS files.
