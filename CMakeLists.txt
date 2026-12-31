prepare_source(zlib madler/zlib 99623ef7097352da7993ba614161fd6a311e046e zlib.h)
# The kernel uses the in-memory zlib APIs, without gzip file I/O.
set(ZLIB_SOURCES adler32.c compress.c crc32.c deflate.c infback.c inffast.c
        inflate.c inftrees.c trees.c uncompr.c zutil.c)
list(TRANSFORM ZLIB_SOURCES PREPEND "upstream/")

add_library(zlib OBJECT ${ZLIB_SOURCES})
target_link_libraries(zlib PRIVATE kernel_platform)
target_include_directories(zlib PUBLIC upstream)
set_source_files_properties(upstream/zutil.c PROPERTIES COMPILE_DEFINITIONS
    "$<$<STREQUAL:$<TARGET_PROPERTY:NAME>,zlib>:Z_SOLO>")
add_library(user_zlib ${COMMAND_LINKAGE} ${ZLIB_SOURCES} upstream/gzclose.c upstream/gzlib.c
    upstream/gzread.c upstream/gzwrite.c)
set_target_properties(user_zlib PROPERTIES OUTPUT_NAME z EXPORT_NAME zlib)
add_library(EFI64DOS::zlib ALIAS user_zlib)
target_compile_options(user_zlib PRIVATE -Os -U_MSC_VER -U_WIN32 -U_WIN64)
target_compile_definitions(user_zlib PRIVATE HAVE_UNISTD_H)
add_dependencies(user_zlib host-tcc)
install(TARGETS user_zlib EXPORT efi64dosTargets LIBRARY DESTINATION lib ARCHIVE DESTINATION lib)
install(FILES upstream/zlib.h upstream/zconf.h DESTINATION include)
if(NOT CONFIG_LINK_STATIC)
    target_link_libraries(user_zlib PRIVATE edos_command_runtime)
else()
    target_compile_options(user_zlib PRIVATE "$<TARGET_PROPERTY:efi64dos_musl,INTERFACE_COMPILE_OPTIONS>")
    target_include_directories(user_zlib PRIVATE "$<TARGET_PROPERTY:efi64dos_musl,INTERFACE_INCLUDE_DIRECTORIES>")
endif()
target_include_directories(user_zlib PUBLIC
    "$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/upstream>" "$<INSTALL_INTERFACE:include>")

# The development disk needs an archive even when its own commands use DSOs.
if(CONFIG_GUEST_MCONF AND NOT CONFIG_LINK_STATIC)
    get_target_property(user_sources user_zlib SOURCES)
    add_library(guest_zlib STATIC ${user_sources})
    target_compile_options(guest_zlib PRIVATE -Os -U_MSC_VER -U_WIN32 -U_WIN64
        "$<TARGET_PROPERTY:efi64dos_musl,INTERFACE_COMPILE_OPTIONS>")
    target_compile_definitions(guest_zlib PRIVATE HAVE_UNISTD_H)
    target_include_directories(guest_zlib PRIVATE "$<TARGET_PROPERTY:efi64dos_musl,INTERFACE_INCLUDE_DIRECTORIES>")
    set_target_properties(guest_zlib PROPERTIES OUTPUT_NAME z)
endif()
