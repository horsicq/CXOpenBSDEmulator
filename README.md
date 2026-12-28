# CXOpenBSDEmulator

Run OpenBSD programs (ELF) for i386 and amd64 on another system, with modeled user-space services: threads, signals, time, files, sockets and kqueue. Static programs run by themselves. Dynamically linked programs use the loader and the libraries of a real OpenBSD system, which you supply.

## Run

```sh
CXOpenBSDEmulator program
CXOpenBSDEmulator --root DIR program arguments
```

`DIR` is a folder with the unpacked OpenBSD system files (`usr/libexec`, `usr/lib`). They are in the set `baseXX.tgz` of an OpenBSD release, one for amd64 and another for i386; unpack them into two folders. The files are not part of this project.

Use `CXOpenBSDEmulatorTUI` for the terminal interface or `CXOpenBSDEmulatorGUI` for the desktop interface. Use `--workdir` to set the host directory available to guest file operations. The program sees it as `/workdir`. A program can start others, for example a shell with pipelines: `--root DIR DIR/bin/sh`.

Job control works in such a shell: Ctrl+Z stops the program in front, `jobs` lists the stopped ones, `fg` and `bg` let them go on, and Ctrl+C ends the program in front, not the emulator. Close the window or type `exit` to leave the shell; in the terminal interface, Ctrl+] closes the emulator.

## Limits

- At most 64 processes run at once. The machine state cannot be saved while there is more than one.
- Sockets connect only the processes of one emulator run; `socketpair` is not there.
- `pledge`, `unveil` and the like are accepted but restrict nothing.
- Only x86 and x86-64 programs run.
- `long double` arithmetic has the precision of `double`.

## Build and package

Initialize the pinned dependencies under `dep/`. The Linux GUI requires GTK 3 development headers.

```sh
git submodule update --init --recursive
cmake -S . -B build -DBUILD_TESTING=OFF
cmake --build build --config Release
```

The maintained layout also works with a sibling `_mylibs/` directory and CXEmulator beside this checkout.

Run `bash packaging/linux.sh` on Linux or `packaging\windows.cmd` on Windows. The archive is written to `release/`.
