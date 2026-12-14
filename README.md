# Youyi Xiong

I work on AArch64 systems, virtual graphics, and Linux userspace compatibility.

## Upstream Contributions

10 merged upstream pull requests across openKylin x-kernel and DuxShell, plus a reviewed patch series for QEMU and merge requests for Mesa and KDE Rocs.

- **openKylin x-kernel — 9 merged PRs.**
  - Implemented Linux-compatible DRM/KMS interfaces for legacy modesetting and cursor control, property updates, and GEM handle and framebuffer lifetime. [Legacy KMS](https://gitee.com/openkylin/x-kernel/commit/1614cdf29e70eba6d341251be8508de6a826d999) · [Property updates](https://gitee.com/openkylin/x-kernel/commit/8fd7a457e972f5b91300a23b8706d3ee3c34c398) · [GEM and framebuffer lifetime](https://gitee.com/openkylin/x-kernel/commit/731fe7cc7fd1c0eeeea2c623443840d92c540fef)
  - Fixed virtio-gpu capability queries with larger userspace buffers and extended the AArch64 ELF loader to accept high-address load segments below the heap. [Virtio-gpu GET_CAPS](https://gitee.com/openkylin/x-kernel/commit/d6033d6bad707da3af33a38bd97eec6a3766689d) · [AArch64 ELF loading](https://gitee.com/openkylin/x-kernel/commit/79c3ca6727ba7d417d1327d3e83a5c5a70abaf29)
  - Added counts for user mappings of physical pages, a single-block ext4/JBD2 journal-write fallback on allocation failure, and support for updating `TCP_KEEPIDLE` before connecting on sockets with keepalive enabled. [Memory management (!1583)](https://gitee.com/openkylin/x-kernel/pulls/1583) · [ext4/JBD2 (!1580)](https://gitee.com/openkylin/x-kernel/pulls/1580) · [TCP keepalive (!1585)](https://gitee.com/openkylin/x-kernel/pulls/1585)
  - Exposed supplementary group IDs in procfs task status and mapped them into the reader's user namespace. [Procfs Groups (!1582)](https://gitee.com/openkylin/x-kernel/pulls/1582) · [Contribution archive](https://github.com/youyi-x/x-kernel-contributions)
- **DuxShell — merged.** The clipboard popout now shows an unavailable state and stays dismissible when the connected backend lacks clipboard support. [Upstream PR #4554](https://github.com/duxlabs-dev/dux-shell/pull/4554)
- **x-kernel procfs memory reporting · open PR.** [!1587](https://gitee.com/openkylin/x-kernel/pulls/1587) reports resident memory in `/proc/<pid>/stat` and `/proc/<pid>/status`, including pages that remain resident under `PROT_NONE`. [Jenkins tests](https://gitee.com/openkylin/x-kernel/pulls/1587#note_52790644) passed on x86-64, AArch64, and 64-bit RISC-V. [Automated review](https://gitee.com/openkylin/x-kernel/pulls/1587#note_52654634) found no blocking issues.
- **QEMU · v2 submitted and reviewed.** A two-patch series fixes stride handling, rectangle offsets, and pixel byte order in desktop GL framebuffer readback and adds OpenGL ES readback. Both patches received Marc-André Lureau’s `Reviewed-by`. In v2, GLES 2.0 readback restores the caller’s framebuffer binding, and the readback test explicitly covers GLES 3. Verified on Mesa with GLES 2.0, GLES 3.2, and desktop GL 4.5 Core. [v2 patch series](https://lore-kernel.gnuweeb.org/qemu-devel/20261209152135.1958-1-youyixbear%40gmail.com/T/) · [Review of the OpenGL ES patch](https://lists.nongnu.org/archive/html/qemu-devel/2026-12/msg02289.html) · [v1](https://lore-kernel.gnuweeb.org/qemu-devel/20261207113106.1929-1-youyixbear%40gmail.com/T/)

## Performance Investigations

- **KDE Rocs · force-directed graph layouts.** I benchmarked two changes on a Ryzen 7 5700X under WSL2 using eight matched seeds per graph size.
  - [Pairwise repulsion (!75, open)](https://invent.kde.org/education/rocs/-/merge_requests/75) reuses distances and reduces container access overhead in the repulsion loop. Median layout time on a 500-node cycle fell by 26.1%, from 518.95 to 383.57 ms.
  - [Single-precision iterations (!76, draft)](https://invent.kde.org/education/rocs/-/merge_requests/76) reduced median layout time on a 1,000-node cycle by 10.1% relative to !75, from 2.933 to 2.637 s. Final coordinates changed. Both builds had zero node overlaps across 684 layouts each, but edge crossings increased on some graphs and decreased on others.

- **Mesa VirGL resource-cache expiry · MR submitted.** In a Debian 13 AArch64 QEMU/TCG guest, a trace attributed 472.324 ms of a 478.05 ms `glBufferData()` call to synchronous release of 480 expired mapped resources. The submitted patch batches adjacent `munmap()` calls during expired-buffer eviction. In the 480-buffer reproducer on ARM64 QEMU/TCG, median `glBufferData()` latency fell from 522.98 to 416.27 ms across 16 trials per setting. [Mesa MR !47312](https://gitlab.freedesktop.org/mesa/mesa/-/merge_requests/47312) · [Mesa issue #17165](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/17165) · [Mesa resource cache](https://gitlab.freedesktop.org/mesa/mesa/-/blob/mesa-26.3.1/src/gallium/winsys/virgl/common/virgl_resource_cache.c)

## Projects

- **x-kernel Chromium Runtime.** Reproducible Chromium startup, rendering, and memory measurements on AArch64 x-kernel, with a published QEMU/KVM runtime and raw benchmark results. [Project](https://github.com/youyi-x/x-kernel-chromium) · [T26 release](https://github.com/youyi-x/x-kernel-chromium/releases/tag/t26-watchdog-off-v2)
