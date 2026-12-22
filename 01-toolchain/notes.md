# Notes l1-homework

## Toolchain used

```aarch64--glibc--stable-2026.08-1``` is the toolchain used. It's a Bootlin GCC for ARM64 Linux version 15.3.0 

## Build Command

```
$ source ./build.sh
```

This sets PATH and CROSS_COMPILE variables, source allows them to make them persistent in the terminal session.

## Runtime-loader choice

Dynamic runtime loading

## Questions

- Which compiler option produces position-independent code, and why is it used for shared-library objects?

```-fPIC```. It actually stands for Position Independent Code. Allows placing shared library at different addresses.

- Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?

Because a cross-compile toolchain was used, the target architecture has ARM64 machine code.
