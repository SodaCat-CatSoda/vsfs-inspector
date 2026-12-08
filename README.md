# Read-only VSFS inspector

A C11 tool that reads a 64 KiB Very Simple File System image, walks its directory tree, prints reachable entries, and reports metadata corruption without modifying the image.

## What was implemented

The course starter supplied `vsfs.h`, the Makefile, eight test images, and `statimg.c` scaffolding for image loading and orchestration. The implementation completes block-reference checks, direct and indirect pointer expansion, recursive directory traversal, inode/link-count checks, and bitmap cross-checks in `statimg.c`.

The implementation was developed with AI assistance.

## Build and run

Requires a C11 compiler and Make. The supplied Makefile uses GCC.

```sh
make
./statimg test_imgs/clean.img
./statimg test_imgs/leak_block.img
make test
```

The clean image exits 0 with `STATUS clean`. The leaked-block image reports `ERROR leaked_block block=25`, exits 1, and ends with `STATUS corrupt errors=1`.

## Design notes

- The inspector opens images in read-only mode and validates the superblock before traversal.
- Directory traversal counts `.` and `..` toward link references but does not recurse through them.
- A visited-directory table prevents a corrupt directory cycle from causing infinite recursion.
- A block-owner table detects duplicate claims; a final bitmap scan detects allocated blocks with no owner.
- Direct and single-indirect pointers are checked for range, bitmap state, and ownership.

## Verification status

The completed source compiled as C11 with warnings treated as errors under MSVC. All eight supplied images produced the expected clean or corrupt exit status in the earlier project session and were rerun during portfolio preparation. Valgrind was unavailable in this environment.
