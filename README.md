# EFI64-DOS Compression support

The userland target produces `/usr/lib64/libz.dynll` with the upstream
compression, decompression and gzip file APIs. It imports libc functions
from `/usr/lib64/libcommands1.dynll`. Install both files together. The
kernel has its own freestanding in-memory subset for use before the
userland dynamic loader is available.

On a development disk use `tcc input.c -lz -o example.exe`. With the
installed CMake SDK link to `EFI64DOS::runtime` and `EFI64DOS::zlib`.
The guest pkg-config module is called `zlib`.

## Workspace build

This repository is part of the [EFI64-DOS organization](https://github.com/EFI64-DOS). Follow the [workspace clone instructions](https://github.com/EFI64-DOS/system#clone-the-workspace) and [build prerequisites](https://github.com/EFI64-DOS/system#build). Keep `zlib/` alongside `system/` and run the following commands from their parent directory.

```sh
cmake -S system -B cmake-build-debug -G Ninja \
  -DCMAKE_TOOLCHAIN_FILE="$PWD/system/x86_64-efi-toolchain.cmake"
cmake --build cmake-build-debug --target zlib user_zlib -j4
```

CMake fetches the revision pinned in [CMakeLists.txt](CMakeLists.txt) into the ignored `upstream/` directory. Existing checkouts are preserved.

## License

Original EFI64-DOS contributions use [GPL-2.0-only OR GPL-3.0-or-later](LICENSE).

[madler/zlib at 99623ef](https://github.com/madler/zlib/tree/99623ef7097352da7993ba614161fd6a311e046e) · [zlib license](licenses/zlib.txt)

Copyright (C) 1995–2026 Jean-loup Gailly and Mark Adler. The kernel compiles an unmodified subset without gzip file I/O. The host type generator also uses the host zlib.
