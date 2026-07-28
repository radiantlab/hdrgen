# hdrgen on WebAssembly — Phase 0 spike

Answers to the three exit criteria in
[radiantlab/HDRICalibrationTool#228](https://github.com/radiantlab/HDRICalibrationTool/issues/228),
plus the build changes that were needed to get there.

**Summary: go. All three criteria clear at the resolutions this project uses.**
Memory — the blocking question — passes with ~1.8 GB of headroom under wasm32 and
no need for Memory64. The one caveat is numerical parity on **JPEG** input, which
is unbiased but not exact; the RAW/TIFF path matches native to 1e-8.

| Criterion | Verdict |
|---|---|
| 1. Memory | **Pass.** The real 10-frame CR2 bracket at 5796x3870 peaks at 2.12 GB under wasm32, below native's 2.35 GB. No Memory64. |
| 2. Threads | **Pass.** Single-threaded. No SharedArrayBuffer, no COOP/COEP requirement. |
| 3. Numerical parity | **Pass on CR2/TIFF** — 128 of 67M channels differ, ratio 1.000000. **Not exact on JPEG** — unbiased, ~1.7% relative spread, traced to the read path. |

Two things to carry into later phases rather than treat as settled: the memory
headroom is a function of frame *area*, not of the `-m` budget (see below), and
the JPEG-path divergence needs a decision on acceptability.

## Building it

```sh
emcmake cmake -S . -B build-wasm -DCMAKE_BUILD_TYPE=Release
cmake --build build-wasm -j8 --target hdrgen
node build-wasm/hdrgen.js -m 1000 -o out.hdr -s 500 a.jpg -s 125 b.jpg ...
```

Validated with **emcc 6.0.4** (`emscripten/emsdk` docker image). Produces
`hdrgen.js` (88 KB) + `hdrgen.wasm` (2.6 MB).

The default build sets `-sNODERAWFS=1`, so the wasm binary takes the same argv
and the same real filesystem paths as the native one. That is what makes
native-vs-wasm a direct A/B rather than a filesystem-plumbing exercise. Configure
with `-DHDRGEN_WASM_NODERAWFS=OFF` for a MEMFS + ES-module build instead; that
path is wired but has not been exercised.

## Criterion 1 — memory

`-m N` sets `gCacheSize`, which is `CacheObject::tab.memoryBudget`
(`panlib/src/cache.h:167`). `CacheTab::CheckBudget` (`cache.cpp:348`) does real
cost-sorted LRU eviction via `FreeMemory()`, so hdrgen is genuinely out-of-core
rather than mapping whole frames in. All runs used `-m 1000`:

| bracket | | peak RSS | wall clock |
|---|---|---|---|
| **10 frames, 5796x3870** (real, `inputs/CR2` via dcraw_emu) | native arm64 | 2.06-2.20 GB | 4.7 s |
| | wasm32 / node | 2.11 GB | 11.6 s |
| **18 frames, 5616x3744** (real, `inputs/JPEG`) | native arm64 | 1.86 GB | 12.0 s |
| | wasm32 / node | 1.77 GB | 26.9 s |

**wasm32's 4 GB ceiling is not a constraint**, including on the exact bracket the
issue names as the real memory test. The naive figure the issue worried about
(10 x 5796x3870 x 3 floats = 2.7 GB resident) never materialises, because the
cache evicts.

wasm tracks native within a few percent in both directions — there is no wasm
memory penalty to budget for. Peak RSS varies by around 7% run to run, so treat
these as approximate. Expect roughly **2-2.5x the native wall clock**.

### How the budget actually behaves — read this before scaling up

`-m` does not control peak memory linearly. Sweeping it on the CR2 bracket
(native, 10 frames at 5796x3870):

| `-m` | peak RSS |
|---|---|
| 200 | 1.765 GB |
| 1000 | 2.204 GB |
| 2000 | 2.204 GB |

Two things follow. The cache **does** respond to the budget when squeezed, which
confirms it is genuinely out-of-core. But peak **saturates** — this bracket never
demands the full 1 GB, so raising the budget past ~1000 changes nothing.

More importantly there is a **~1.6 GB floor that `-m` does not govern**: the
merge holds several full-resolution float buffers live at once. That floor scales
with frame *area*, not with the cache budget. At 22.4 MP it works out to roughly
70 bytes per pixel, so the wasm32 ceiling is reached somewhere around 55-60 MP
(about 9000x6500) regardless of what `-m` is set to.

**So criterion 1 passes at the resolutions this project actually uses, with about
1.8 GB of headroom — but the headroom is a function of frame size, not of the
cache setting.** If input resolution roughly doubles, re-measure before assuming
wasm32 still holds; lowering `-m` will not rescue it.

Two caveats:

- **`USE_MMAP` had to be disabled.** `cache.cpp:23-30` enables mmap on every
  non-Windows platform, Emscripten included. Emscripten emulates file `mmap` by
  reading the whole object into the heap and never releasing it, which would have
  silently destroyed the out-of-core property. The build now sets `USE_MMAP=0`
  under Emscripten. **If you ever see wasm memory scale with total input size
  rather than with `-m`, this is the first thing to check.**
- **wasm32 is ~2x slower than native.** Expect roughly double the native wall
  clock; set user expectations accordingly at Phase 5.

`HDRGEN_WASM_MEMORY64` exists as a CMake option and is wired globally (it has to
be — the pointer ABI must match across OpenEXR, libtiff, rtrad and libjpeg), but
**it is untested**, because the measurement above means nothing currently needs
it. Treat enabling it as its own spike.

## Criterion 2 — threads

No `pthread`, `std::thread` or `<thread>` anywhere in `panlib/src`. OpenEXR was
the only thread source in the tree and the build sets
`OPENEXR_ENABLE_THREADING=OFF`. The resulting binary runs single-threaded under
node.

**No SharedArrayBuffer, therefore no COOP/COEP response headers required.** The
static-export hosting constraint the issue was worried about does not apply.

## Criterion 3 — numerical parity: depends on the input format

Both brackets were run with the exact argument list the HDRICalibrationTool
pipeline builds (`src-tauri/src/pipeline/merge_exposures.rs`). **Control: native
hdrgen is bit-identical run to run**, so any difference below is a genuine
native-vs-wasm divergence, not nondeterminism in hdrgen.

### CR2 / TIFF path — parity holds

10 frames at 5796x3870, converted with `dcraw_emu` and merged against the square
response the pipeline writes for RAW input:

| metric | value |
|---|---|
| channels differing at all | **128 of 67,291,560 (0.0002%)** |
| mean value ratio (wasm / native) | **1.000000** |
| mean relative difference | 1.5e-08 |
| max absolute difference | 7.6e-06 |

**This is parity for any practical purpose.** The 128 differing channels are
last-bit effects. For the RAW workflow, the wasm build is a drop-in substitute.

### JPEG path — a small, unbiased divergence

18 frames at 5616x3744 with the supplied `Response_function.rsp`. Outputs landed
within 17 bytes of each other (the difference is the program path recorded in
the Radiance header):

| metric | value |
|---|---|
| mean value ratio (wasm / native) | 1.000181 |
| mean log2 ratio | 2.4e-4 (unbiased) |
| std of log2 ratio | 2.4e-2 (**~1.7% relative spread**) |
| channels differing > 1% rel | 30.6% |
| channels differing > 5% rel | 0.98% |
| channels differing > 25% rel | 0.022% |

Radiance RGBE carries an 8-bit mantissa, so one quantization step is 0.39%-0.78%
relative — but this exceeds that: 17.6% of channels differ by more than 2
mantissa LSB. The bulk agreement is excellent and unbiased; there is a small
heavy tail.

### Ruled out, by experiment

| hypothesis | test | result |
|---|---|---|
| FMA contraction (arm64 fuses `a*b+c`, wasm MVP cannot) | native rebuilt `-ffp-contract=off`, flag confirmed forwarded into the libjpeg sub-build | output unchanged |
| libjpeg-turbo SIMD vs C float IDCT | native rebuilt `-DPANLIB_JPEG_SIMD=OFF` (cache confirmed `WITH_SIMD:BOOL=OFF`) | output unchanged |
| alignment / exposure / flare / ghost passes | ran with and without `-a -e -f -g` | divergence slightly *worse* without them |
| `long double` (128-bit under Emscripten, 64-bit on arm64) | grep | does not appear in panlib |
| camera-response recovery | compare recovered vs supplied `-r` | **a real amplifier, see below** |

Response recovery is not the root cause but it does magnify whatever is:

| bracket | response | mean rel diff | mean value ratio |
|---|---|---|---|
| synthetic 800x600, 9 frames | recovered | 5.68% | 1.0039 |
| synthetic 5796x3870, 10 frames | recovered | 4.76% | 1.0207 |
| real 5616x3744, 18 frames | `-r` supplied | 0.79% | 1.000181 |
| **real 5796x3870, 10 frames (TIFF)** | **`-r` supplied** | **1.5e-8** | **1.000000** |

Supplying an explicit `.rsp` cuts the divergence ~6x and the scale bias ~100x.
On a badly conditioned synthetic bracket the wasm build alone emitted
`phdrimg.cpp@476>warning: Poor convergence for order 5 fit`, which is what a
least-squares fit settling on a different solution looks like.

### Root cause: the floating point JPEG IDCT

**Found and confirmed.** `readjpeg.cpp:293` sets `dct_method = JDCT_FLOAT`, and
panlib substitutes its own floating point IDCT (`jsfidctflt.cpp`, which replaces
libjpeg's `jpeg_idct_float`). A float IDCT's output depends on the compiler's
floating point code generation, so clang-arm64 and Emscripten do not agree.

Isolating it, with hdrgen out of the loop entirely and dequantization avoided by
writing 8-bit output (`-output sRGB`, which skips the float conversion path):

```sh
hdrcvt        -output sRGB IMG_6960.JPG native.tif
node hdrcvt.js -output sRGB IMG_6960.JPG wasm.tif
```

| IDCT | channels differing (of 63,078,912) | max difference |
|---|---|---|
| `JDCT_FLOAT` (default) | 21,910,789 (34.7%) | 3 levels of 255 |
| `JDCT_ISLOW` (integer) | **0** | **0** |

Distribution under `JDCT_FLOAT`: 21,237,509 channels off by one level, 670,885
by two, 2,395 by three. Switching to the integer IDCT makes the two builds decode
**bit-identically**, which closes the chain:

> `JDCT_FLOAT` → ±1-3 levels of 255 at decode → ~1.7% unbiased spread in merged
> HDR output.

It also explains two earlier null results. The TIFF path has no IDCT at all,
which is why it was exact to 1e-8. And `WITH_SIMD=OFF` changed nothing because
panlib replaces libjpeg's IDCT wholesale, so libjpeg's SIMD IDCT was never
running in the first place.

**The dequantizer is not involved.** It was the initial suspect, but hdrgen never
calls it — `Dequantizing 8-bit input` comes from `hdrcvtmain.cpp:1410` and fires
only when converting 8-bit input to float output, which is an hdrcvt path. There
are no `Pdequantize` call sites in `phdrimg.cpp`, `phdalign.cpp`, `pireader.cpp`
or `readjpeg.cpp`.

### Getting exact JPEG parity, if you want it

panlib exposes `PANLIB_JPEG_REPRODUCIBLE_DCT` (default **OFF**, so existing
output is unchanged):

```sh
cmake -S . -B build -DPANLIB_JPEG_REPRODUCIBLE_DCT=ON
```

This selects `JDCT_ISLOW` and makes JPEG decoding bit-identical across
architectures. The trade-off is a small decode speed cost and, more importantly,
**output that no longer matches historical native results** — so it is a
deliberate choice, not a default. Note `JDCT_ISLOW` is libjpeg's accurate integer
IDCT, not a fast approximation; "slow" refers to speed, not precision.

Whether the default matters is a judgement call for the epic: an unbiased 1.7%
spread with the mean agreeing to 0.02% may be entirely acceptable for evalglare
and photometric work, and the RAW workflow is exact either way.

Note the archived `inputs/CR2/output.hdr` is **not** a usable reference for this:
it was produced with `dcraw v9.28` and a different TIFF conversion, so both our
builds differ from it by ~4.7% in the mean, equally.

## Build changes this required

### In this repo

- **Do not force a macOS universal build.** OpenJPH (pulled in by OpenEXR 3.4 for
  HTJ2K) resolves SIMD once against the host, so a single `arm64;x86_64` tree
  links its second slice against AVX symbols that were never compiled. CI builds
  each arch in its own tree and `lipo`s them. `OJPH_DISABLE_SIMD=ON` would also
  work; **the code takes the per-arch route, not that one.**
- **`OPENEXR_FORCE_INTERNAL_DEFLATE`/`_OPENJPH`/`_IMATH` are forced ON.** OpenEXR
  otherwise `find_package`s them, which on a dev Mac silently bound Homebrew's
  *shared* arm64 libdeflate into a supposedly self-contained binary — the exact
  "missing shared library on every platform" failure the issue cites for the
  upstream releases.
- Static CRT on MSVC, `-static-libgcc -static-libstdc++` on Linux.

### In panlib (`adulbrich/panlib`, branch `wasm-and-crossbuild-fixes`)

The submodule now points at a fork because these cannot be overridden from the
superproject — they are `FORCE`d inside panlib. **They should be upstreamed to
`radiance-org/panlib`;** none of them are wasm-specific hacks.

- `ExternalProject_Add(libjpeg-turbo)` forwarded nothing from the parent cache,
  so libjpeg was always built for the host. Now forwards
  `CMAKE_TOOLCHAIN_FILE`, `CMAKE_BUILD_TYPE`, the `CMAKE_OSX_*` variables,
  `CMAKE_MSVC_RUNTIME_LIBRARY` and the flags variables.
- `set(CMAKE_CROSSCOMPILING OFF ... FORCE)` is now scoped to non-Emscripten
  builds. It is a legitimate workaround for libtiff misreading a macOS universal
  build, but Emscripten genuinely *is* cross-compiling, and forcing it OFF made
  libtiff try to run wasm test binaries on the host.
- `rmdirectory.c` used `d_namlen`, a BSD extension musl lacks. Now `strlen(d_name)`.
- `USE_MMAP=0` under Emscripten, as above.

## Reproducing the measurements

Test data lives in the shared drive, under
`radiantlab HDRICalibrationTool/examples/inputs`.

**JPEG bracket** (`inputs/JPEG`, 18 frames, response in
`inputs/response_function_files/Response_function.rsp`):

```sh
cd inputs/JPEG
hdrgen -m 1000 IMG_*.JPG -o native.hdr -r Response_function.rsp -a -e -f -g -F
node hdrgen.js -m 1000 IMG_*.JPG -o wasm.hdr -r Response_function.rsp -a -e -f -g -F
```

**CR2 bracket** (`inputs/CR2`, 10 frames). hdrgen does not read CR2; the pipeline
converts with LibRaw first and then supplies a square response, because RAW is
already linear and that is a better assumption than a recovered one:

```sh
dcraw_emu -T -o 1 -W -j -q 3 -g 2 0 -t 0 -b 1.1 -Z inputN.tiff captN.CR2
printf '2 1 0 0\n2 1 0 0\n2 1 0 0\n' > sqr.rsp
hdrgen -m 1000 input*.tiff -o out.hdr -r sqr.rsp -a -e -f -g -F
```

Comparison: decode both `.hdr` files with
`cv2.imread(p, cv2.IMREAD_ANYDEPTH|cv2.IMREAD_ANYCOLOR)` and take relative
differences. Express the result in RGBE mantissa LSBs as well as percentages —
the format only carries 8 mantissa bits, so sub-1% differences are near the
noise floor of the container itself.

For the determinism control, run native twice and check for bit-identity; it is
bit-reproducible, which is what makes the wasm comparison meaningful.

The synthetic-bracket generator used for the memory tests is not checked in: it
renders a high-dynamic-range radial scene, clips at `scene * t` for `t` in 1-stop
steps, gamma-encodes at 2.2 and saves JPEG q92, with exposures passed via `-s 1/t`
rather than EXIF.
