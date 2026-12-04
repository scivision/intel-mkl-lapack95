# Build Intel MKL LAPACK 95

Build and Install LAPACK95 for MKL-compatible compilers using
[CMake](https://www.intel.com/content/www/us/en/docs/dpcpp-cpp-compiler/developer-guide-reference/2026-0/use-cmake-with-the-compiler.html).

```sh
cmake -Bbuild --install-prefix=/path/for/lapack95

cmake --build build

# optional
cmake --test-dir build
```

The Linux oneMKL LAPACK95 makefile may leave `mod95` undefined, which we correct in our CMakeLists.txt.
The Linux makefile installs the library under `lib/intel64` and the modules
under `include/mkl/intel64/[i]lp64`.

## Dev notes

In recent releases with
[Unified Directory Layout](https://www.intel.com/content/www/us/en/developer/articles/technical/how-to-use-cmake-with-intel-oneapi-toolkits.html)
oneAPI environment variable `MKLROOT` points to the root of the oneAPI install like

```
$Env:ProgramFiles(x86)/Intel/oneAPI/latest
```

instead of a subdirectory under that root where MKL resides.
