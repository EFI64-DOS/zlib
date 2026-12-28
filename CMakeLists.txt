prepare_source(zlib madler/zlib 99623ef7097352da7993ba614161fd6a311e046e zlib.h)
# EFI64-DOS uses the in-memory zlib APIs, without gzip file I/O.
set(ZLIB_SOURCES adler32.c compress.c crc32.c deflate.c infback.c inffast.c
        inflate.c inftrees.c trees.c uncompr.c zutil.c)
list(TRANSFORM ZLIB_SOURCES PREPEND "upstream/")

add_library(zlib OBJECT ${ZLIB_SOURCES})
target_link_libraries(zlib PRIVATE kernel_platform)
target_include_directories(zlib PUBLIC upstream)
set_source_files_properties(upstream/zutil.c PROPERTIES COMPILE_DEFINITIONS Z_SOLO)
add_library(user_zlib OBJECT ${ZLIB_SOURCES})
target_link_libraries(user_zlib PRIVATE EFI64DOS::runtime)
target_include_directories(user_zlib PUBLIC upstream)
