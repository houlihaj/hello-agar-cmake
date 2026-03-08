## Dependencies

- [libagar](https://libagar.org/docs/inst/win-mingw64.html)
- [Cygwin](https://www.cygwin.com/index.html)
- [apt-cyg](https://github.com/kou1okada/apt-cyg)

``` bash
apt-cyg install cmake
```

## Build

### Option 1 - mingw32-gcc

Using [x86_64-w64-mingw32-gcc](https://www.cygwin.com/packages/summary/mingw64-x86_64-gcc-core.html) and [Cygwin](https://www.cygwin.com/index.html)

[Installing Agar on Windows XP, 7 and Earlier (MinGW-w64) - LibAgar](https://libagar.org/docs/inst/win-mingw64.html)

``` bash
x86_64-w64-mingw32-gcc -o hello_agar \
      `$MINGWROOT/bin/agar-config --cflags` hello_agar.c \
      `$MINGWROOT/bin/agar-config --libs`
```

### Option 2 - CMake

```
cmake -G"Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug -DCMAKE_TOOLCHAIN_FILE:PATH=".\cmake\gcc-arm-none-eabi.cmake"  ..
```

In the Cygwin64 terminal:

``` bash
mkdir build
cd build
cmake .. -G"Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug -DCMAKE_VERBOSE_MAKEFILE=ON
make -j4
```

On CMakeLists.txt update, remain in the Build directory and execute:

``` bash
rm -rf *
cmake .. -G"Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug -DCMAKE_VERBOSE_MAKEFILE=ON
make -j4
```
