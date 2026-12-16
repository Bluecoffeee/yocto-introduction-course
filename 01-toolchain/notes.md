# `file` output
Running `file` on build artifacts (`hello` and `libmessage.so`):
```
serg@R2D2:~/workspace/embedded/embed_course_iomico/yocto-introduction-course/hello-shared$ file hello
hello: ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 3.7.0, not stripped
serg@R2D2:~/workspace/embedded/embed_course_iomico/yocto-introduction-course/hello-shared$ file libmessage.so 
libmessage.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, not stripped
```

# `readelf` output
Running `aarch64-linux-readelf -d` on `hello` executable:
```
serg@R2D2:~/workspace/embedded/embed_course_iomico/yocto-introduction-course/hello-shared$ aarch64-linux-readelf -d hello 

Dynamic section at offset 0xd70 contains 30 entries:
  Tag        Type                         Name/Value
 0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
 0x000000000000000f (RPATH)              Library rpath: [$ORIGIN]
 ...
```

# Toolchain
Bootlin `aarch64--glibc--stable-2026.08-1`

# Build commands
`make` - to build `hello`  
`make clean` - to delete all build artifacts

## Build steps:
1. Set `CROSS_COMPILE` prefix variable
2. > cd hello-shared
3. > make

## Notes on cross compiled executable
As expected when `hello` is cross-compiled for arm64, attempting to run it on the host machine leads to error:
```
serg@R2D2:~/workspace/embedded/embed_course_iomico/yocto-introduction-course/hello-shared$ ./hello 
bash: ./hello: cannot execute binary file: Exec format error
```

# Runtime-loader choice
I chose using `$ORIGIN` to let the **runtime dynamic loader** find `libmessage.so`, as it allows to avoid extra step of setting `LD_LIBRARY_PATH` to point to the directory where `libmessage.so` is located.