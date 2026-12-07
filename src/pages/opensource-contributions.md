---
layout: ../layouts/AboutLayout.astro
title: "Open Source Contributions"
---

## Landed

- [Linux kernel — Fix an IEEE 802.15.4 scan teardown race](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=f89a03c1e1db40791665512cf0262fcae6f52560): Waited for pending scan work to stop before freeing the device.
- [libzim — Faster checksum verification](https://github.com/openzim/libzim/pull/861): Made verification about 2.6× faster in benchmarks.
- [FreeBSD — Fix a kboot buffer under-read](https://github.com/freebsd/freebsd-src/pull/2359): Fixed handling of empty and whitespace-only files.
- [libkiwix — IPv6 support](https://github.com/kiwix/libkiwix/pull/1074): Enabled IPv6 clients for the HTTP daemon.
- [MariaDB — Case-insensitive option names](https://github.com/MariaDB/server/pull/3841): Fixed mixed-case option names being rejected by `my_getopt`.
- [Wikimedia Commons Android — Upload progress dialog](https://github.com/commons-app/apps-android-commons/pull/5322): Showed progress while marking or unmarking photos for upload.
- [Containers From Scratch — First-run fixes](https://github.com/lizrice/containers-from-scratch/pull/13): Fixed directory creation and cgroup setup order.
- [OSTEP — Example command fix](https://github.com/remzi-arpacidusseau/ostep-typos/pull/49): Corrected a shell command in the book.

## In review

- [LLVM — Eliminate masked unsigned remainders](https://github.com/llvm/llvm-project/pull/248521): Skipped the remainder operation when the mask selects only low bits that the remainder preserves.
- [LLVM — Simplify a `select` condition](https://github.com/llvm/llvm-project/pull/249336): Removed a redundant comparison from an LLVM IR `select` condition.
- [GCC Rust (gccrs) — Check enum discriminant bounds](https://github.com/Rust-GCC/gccrs/pull/5098/changes/938ea49902e2233d7588fe507849e9bf31817cbf): Checked discriminants against the enum’s explicit `repr` bounds and added an overflow regression test.
- [FreeBSD — HTTP client for kboot](https://github.com/freebsd/freebsd-src/pull/2411): Adding HTTP and HTTPS downloads to the bootloader.
