# Compiling

Since the binaries include a C compiler and a linker, it's possible to compile either on the system itself, or another development Linux machine.
With a working directory in the repo root, run the python script `python/genmake/genmk.py`
It will scan the source directories and create a single Makefile that has targets for libraries (in lib/) and executables (in bin/)

## Bootstrapping

A script to build the build tools is TBD

## Making

Run bin/make with the target (e.g.   `make bin/turbo`), or just `make` for everything.


# Debugging

Currently, it's unclear if there will be a debugger on the system.
For now, the best option to debug is on a development Linux system.
Either running directly on hardware, or using a virtual machine (like VirtualBox)
WSL cannot be used since it doesn't support input devices.

When running on a Linux system, the keyboard device is available by default, but the framebuffer is not.
For this purpose, the virtfb program is there.  It's a separate program that needs to be built using native Linux tools and when run, creates a shared memory virtual framebuffer and shows it using the OpenCV library.

In order to make the system apps use the virtual framebuffer, it is necessary to add the `-DDEV` option to the build.
This is done by placing that string into a file in the repo root called `cflags.cfg`
Existence of this flag will switch the build to using gcc with debug symbols.

