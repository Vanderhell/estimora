# Testing

## Build and run

The library test suite is registered with CTest. A strict Release build can be configured and run with:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DESTIMORA_BUILD_TESTS=ON -DESTIMORA_STRICT_WARNINGS=ON
cmake --build build --config Release --parallel
ctest --test-dir build --config Release --output-on-failure
```

Use a separate build directory for Debug builds. With a single-configuration generator, set CMAKE_BUILD_TYPE to Debug or Release at configure time. With a multi-configuration generator, select the configuration with --config for build and -C for CTest.

Test cases are maintained in the tests directory. Optional extended or compiler-specific test targets are controlled by the CMake options documented in the root CMakeLists.txt.

## Verified local matrix

On 2026-12-08, GCC 16.1.0, Clang 22.1.8 using the Windows GNU target, and MSVC 19.42.34444.0 passed Debug and Release builds and all 37 registered CTest entries per configuration. Test targets explicitly undefine `NDEBUG`, so `assert()` checks remain active in Release.

## Direct-call coverage and sanitizer validation ? 2026-12-08

- Direct API call scan: 19/19 public callable functions are called from test source compiled into a CTest-registered executable. This records direct call coverage; it is not branch or exhaustive correctness coverage.
- Sanitizers: MSYS2 Clang 22.1.7, Debug, `-fsanitize=address,undefined` ? configure, build and all registered CTest tests passed.

## ESP32-S3 validation (2026-12-08)

The Arduino ESP32 core 3.3.10 harness reported `ESTIMORA_ALL19_PASS` on ESP32-S3 at 240 MHz. It called all 19 functions against fixed expected results using the current product sources. A timing value was collected for each function over 1,000 repetitions; these are single-sample averages from the harness and do not subtract a matched loop baseline. They are indicative only, not isolated cycle costs or median measurements. The harness did not record compiler optimization flags, isolated flash/RAM contribution or stack use.
