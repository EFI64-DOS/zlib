# EFI64-DOS Compression support

Builds the in-memory zlib routines used by the kernel and Avian. The target excludes gzip file I/O. The host type generator uses the host zlib separately.

## Workspace build

This repository is part of the [EFI64-DOS organization](https://github.com/EFI64-DOS). Follow the [workspace clone instructions](https://github.com/EFI64-DOS/system#clone-the-workspace) and [build prerequisites](https://github.com/EFI64-DOS/system#build). Keep `zlib/` alongside `system/` and run the following commands from their parent directory.

```sh
cmake -S system -B cmake-build-debug -G Ninja \
  -DCMAKE_TOOLCHAIN_FILE="$PWD/system/x86_64-efi-toolchain.cmake"
cmake --build cmake-build-debug --target zlib -j4
```

CMake fetches the revision pinned in [CMakeLists.txt](CMakeLists.txt) into the ignored `upstream/` directory. Existing checkouts are preserved.

## License

Original EFI64-DOS contributions use [GPL-2.0-only](LICENSE).

[madler/zlib at 99623ef](https://github.com/madler/zlib/tree/99623ef7097352da7993ba614161fd6a311e046e) · [zlib license](licenses/zlib.txt)

Copyright (C) 1995–2026 Jean-loup Gailly and Mark Adler. The kernel compiles an unmodified subset without gzip file I/O. The host type generator also uses the host zlib.
