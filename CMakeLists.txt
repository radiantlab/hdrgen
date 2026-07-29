cmake_minimum_required(VERSION 3.16)

# --- settings that must precede project() -------------------------------------
# project() probes the compiler and bakes in the target ABI, so anything that
# decides *what machine we are building for* has to be set before it.

# CMAKE_OSX_ARCHITECTURES is deliberately NOT set here, so it stays under the
# caller's control and defaults to the host arch. Do not be tempted to force a
# universal build: OpenJPH (pulled in by OpenEXR 3.4 for HTJ2K) resolves its SIMD
# support once against the host, so the second slice of an "arm64;x86_64" tree
# links against AVX symbols that were never compiled. Release CI builds each arch
# in its own tree and lipo's the results together. See doc/WASM.md.

project(hdrgen_tools VERSION 1.0 LANGUAGES C CXX)

# Set C++ standard
set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

cmake_policy(SET CMP0079 NEW)
cmake_policy(SET CMP0077 NEW)
cmake_policy(SET CMP0091 NEW)   # honour CMAKE_MSVC_RUNTIME_LIBRARY

# Static CRT on Windows so the binaries do not require the VC++ redistributable.
# This must come *after* project(): MSVC is one of the variables project() sets,
# so an if(MSVC) above it is silently always false. It only has to precede the
# first add_library/add_executable, since it seeds the MSVC_RUNTIME_LIBRARY
# property of each target as that target is created.
if(MSVC)
    set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
endif()

# Build type
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type")
endif()

# Ensure all dependencies are built as static libraries
set(BUILD_SHARED_LIBS OFF CACHE BOOL "Build static libraries only")

# Force static build for panlib dependencies if available
set(PANLIB_BUILD_SHARED OFF CACHE BOOL "Panlib static build")
set(OPENEXR_BUILD_SHARED_LIBS OFF CACHE BOOL "OpenEXR static build")
set(JPEG_TURBO_BUILD_SHARED OFF CACHE BOOL "libjpeg-turbo static build")

# OpenEXR resolves libdeflate and OpenJPH with find_package() first, which on a
# dev machine silently binds Homebrew's *shared* arm64 libdeflate into a build
# that is supposed to be self-contained -- the exact "missing shared library on
# every platform" failure the upstream release binaries have. Always build them
# internally and statically.
set(OPENEXR_FORCE_INTERNAL_DEFLATE ON CACHE BOOL "" FORCE)
set(OPENEXR_FORCE_INTERNAL_OPENJPH ON CACHE BOOL "" FORCE)
set(OPENEXR_FORCE_INTERNAL_IMATH ON CACHE BOOL "" FORCE)

if(EMSCRIPTEN)
    option(HDRGEN_WASM_MEMORY64
           "Build for wasm64. UNTESTED -- see doc/WASM.md before relying on it." OFF)
    option(HDRGEN_WASM_NODERAWFS
           "Use the real filesystem via NODERAWFS (node only, keeps argv/paths native)" ON)

    # OpenEXR is the only source of threads in the tree; disabling it keeps the
    # build single-threaded, which avoids SharedArrayBuffer and therefore avoids
    # requiring COOP/COEP headers from whatever hosts the wasm.
    set(OPENEXR_ENABLE_THREADING OFF CACHE BOOL "" FORCE)

    # Use the integer JPEG IDCT, so decoding is bit-identical everywhere this
    # runs. panlib substitutes its own floating point IDCT by default
    # (readjpeg.cpp sets JDCT_FLOAT), and a float IDCT's output depends on the
    # compiler's code generation -- which is why doc/WASM.md measured an
    # unbiased ~1.7% spread between native and wasm on the JPEG path, while the
    # TIFF path, which has no IDCT at all, was exact to 1e-8.
    #
    # Off upstream because it stops matching historical native output. That
    # cost does not apply here: radiantlab/HDRICalibrationTool#233 removes the
    # native pipeline entirely, and for a tool whose numbers feed photometric
    # research, every user getting the same answer on every browser and CPU is
    # worth more than agreeing with a binary that will no longer exist.
    #
    # Note this alone does not make wasm match an existing *native* build --
    # that build would need the same flag. It makes wasm agree with itself
    # everywhere, which is the property that outlives the cutover.
    set(PANLIB_JPEG_REPRODUCIBLE_DCT ON CACHE BOOL "" FORCE)
    # OpenEXR and Imath throw; exceptions must be on at compile *and* link time.
    add_compile_options(-fexceptions)
    add_link_options(-fexceptions)

    if(HDRGEN_WASM_MEMORY64)
        # Memory64 changes the pointer ABI, so it has to apply to every object
        # in the link -- OpenEXR, libtiff, rtrad and libjpeg included. Setting it
        # per-target would produce a wasm32/wasm64 mismatch at link time. It goes
        # in the flags variables (not add_compile_options) so that panlib forwards
        # it into the libjpeg-turbo ExternalProject sub-build too.
        string(APPEND CMAKE_C_FLAGS " -sMEMORY64=1")
        string(APPEND CMAKE_CXX_FLAGS " -sMEMORY64=1")
        add_link_options(-sMEMORY64=1)
    endif()
endif()

add_subdirectory(external/panlib)

set(PANLIB_SOURCE_DIR ${CMAKE_CURRENT_SOURCE_DIR}/external/panlib/src)
set(RAD_COMMON_DIR ${CMAKE_CURRENT_SOURCE_DIR}/external/panlib/external/radiance/src/common)

add_executable(hdrgen src/hdrgenmain.cpp)
target_include_directories(hdrgen PRIVATE ${PANLIB_SOURCE_DIR} ${RAD_COMMON_DIR})
target_link_libraries(hdrgen PRIVATE pan)
install(TARGETS hdrgen
    RUNTIME DESTINATION bin
)

add_executable(hdrcvt src/hdrcvtmain.cpp)
target_include_directories(hdrcvt PRIVATE ${PANLIB_SOURCE_DIR} ${RAD_COMMON_DIR})
target_link_libraries(hdrcvt PRIVATE pan)
install(TARGETS hdrcvt
    RUNTIME DESTINATION bin
)

add_executable(PQconvert src/PQconvert.cpp src/pq2.h)
target_include_directories(PQconvert PRIVATE ${PANLIB_SOURCE_DIR} ${RAD_COMMON_DIR})
target_link_libraries(PQconvert PRIVATE pan)
install(TARGETS PQconvert
    RUNTIME DESTINATION bin
)

add_executable(expose2range src/expose2range.c)
target_include_directories(expose2range PRIVATE ${PANLIB_SOURCE_DIR} ${RAD_COMMON_DIR})
target_link_libraries(expose2range PRIVATE pan)
install(TARGETS expose2range
    RUNTIME DESTINATION bin
)

add_executable(warpimage src/warpimage.c)
target_include_directories(warpimage PRIVATE ${PANLIB_SOURCE_DIR} ${RAD_COMMON_DIR})
target_link_libraries(warpimage PRIVATE pan)
install(TARGETS warpimage
    RUNTIME DESTINATION bin
)

add_executable(bitmapop src/bitmapop.cpp)
target_include_directories(bitmapop PRIVATE ${PANLIB_SOURCE_DIR} ${RAD_COMMON_DIR})
target_link_libraries(bitmapop PRIVATE pan)
install(TARGETS bitmapop
    RUNTIME DESTINATION bin
)

# --- per-platform settings common to every tool -------------------------------
set(HDRGEN_TOOLS hdrgen hdrcvt PQconvert expose2range warpimage bitmapop)

if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
    # Without this the binaries carry a runtime dependency on the builder's
    # libstdc++/libgcc, which is the usual reason a "standalone" Linux release
    # fails to start on an older distro.
    foreach(_tool ${HDRGEN_TOOLS})
        target_link_options(${_tool} PRIVATE -static-libgcc -static-libstdc++)
    endforeach()
endif()

if(EMSCRIPTEN)
    foreach(_tool ${HDRGEN_TOOLS})
        target_link_options(${_tool} PRIVATE
            # The default 64 KB stack is far too small for panlib's recursive
            # image ops; this is the usual cause of an unexplained early abort.
            -sSTACK_SIZE=5MB
            -sALLOW_MEMORY_GROWTH=1
            # Propagate the process exit code instead of exiting 0 regardless.
            # Verified in radiantlab/Radiance not to cost filesystem access:
            # FS stays usable after callMain returns, and callMain still
            # reports a nonzero exit code, so both properties are available.
            -sEXIT_RUNTIME=1
        )

        if(NOT HDRGEN_WASM_MEMORY64)
            # wasm32 hard ceiling. hdrgen's cache is out-of-core, so this is a
            # budget to stay under, not a per-image limit -- but it is a real one.
            target_link_options(${_tool} PRIVATE -sMAXIMUM_MEMORY=4GB)
        endif()

        if(HDRGEN_WASM_NODERAWFS)
            # Same argv and same real file paths as the native binary, which is
            # what makes native-vs-wasm output a direct A/B comparison.
            # INVOKE_RUN is fine here: argv already names real paths, so there
            # is nothing for JS to stage before main() runs.
            target_link_options(${_tool} PRIVATE
                -sNODERAWFS=1 -sENVIRONMENT=node -sINVOKE_RUN=1)
        else()
            # Browser build. Three things this previously got wrong, all of
            # which made it non-functional rather than merely untested:
            #
            #  - INVOKE_RUN must be 0. With it on, main() runs at instantiation,
            #    before JS has any chance to write inputs into the filesystem.
            #    Call Module.callMain(args) explicitly once inputs are staged.
            #  - FS and callMain must be exported, or FORCE_FILESYSTEM compiles
            #    a filesystem in that JS cannot reach.
            #  - ENVIRONMENT must name the browser targets.
            #
            # HEAPU8 is exported so callers can read the wasm linear memory
            # size. With ALLOW_MEMORY_GROWTH the heap only grows, so
            # HEAPU8.length after a run is that run's high-water mark -- which
            # is the only practical way to measure against the wasm32 ceiling,
            # since callMain blocks its thread and cannot be polled.
            target_link_options(${_tool} PRIVATE
                -sFORCE_FILESYSTEM=1
                -sMODULARIZE=1 -sEXPORT_ES6=1
                -sENVIRONMENT=web,worker
                -sINVOKE_RUN=0
                "-sEXPORTED_RUNTIME_METHODS=['FS','callMain','HEAPU8']")
        endif()

        set_target_properties(${_tool} PROPERTIES SUFFIX ".js")
    endforeach()
endif()
