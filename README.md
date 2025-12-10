# Assignment 2 – Cross-Compilation and C Writer Utility
This project extends the previous assignment by introducing an ARM aarch64 cross-compilation workflow and replacing the shell-based writer.sh script with a C implementation.

## Cross-Compilation Setup

An aarch64 toolchain (aarch64-none-linux-gnu) was installed and configured.
A validation file (assignment2/cross-compile.txt) documents the compiler version, configuration details, and sysroot path obtained using -v and -print-sysroot.

## C Writer Utility

A new writer application (finder-app/writer.c) was implemented to replace the shell script from Assignment 1.
The program:

- Writes a given text string to a specified file

- Assumes the directory already exists

- Uses syslog with the LOG_USER facility

  - Logs write actions with LOG_DEBUG

  - Logs unexpected errors with LOG_ERR

## Makefile with Cross-Compilation Support

A Makefile was added to:

- Build the writer utility natively by default

- Support cross-compilation when CROSS_COMPILE=aarch64-none-linux-gnu- is provided

- Include a clean target for removing build artifacts

## Executable Type Verification

The cross-compiled binary was analyzed using the file utility, and the output confirming the aarch64 executable type was saved in assignment2/fileresult.txt.
