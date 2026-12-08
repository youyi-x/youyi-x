# Youyi Xiong

I work on AArch64 systems, virtual graphics, and Linux userspace compatibility.

## Upstream Contributions

- **QEMU · submitted to qemu-devel.** Sent a two-patch series for EGL framebuffer readback. It fixes stride, rectangle offsets, and pixel byte order on desktop GL and adds an OpenGL ES readback path. The series includes a readback test exercised with GLES 2.0, GLES 3.2, and desktop GL 4.5 Core. [Patch series](https://lore-kernel.gnuweeb.org/qemu-devel/20261207113106.1929-1-youyixbear%40gmail.com/T/)
- **openKylin x-kernel · merged.** Implemented Linux-compatible DRM/KMS interfaces for legacy modesetting and cursor control, property updates, and GEM handle and framebuffer lifetime. [Legacy KMS](https://gitee.com/openkylin/x-kernel/commit/1614cdf29e70eba6d341251be8508de6a826d999) · [Property updates](https://gitee.com/openkylin/x-kernel/commit/8fd7a457e972f5b91300a23b8706d3ee3c34c398) · [GEM and framebuffer lifetime](https://gitee.com/openkylin/x-kernel/commit/731fe7cc7fd1c0eeeea2c623443840d92c540fef)
- **openKylin x-kernel · merged.** Fixed virtio-gpu capability queries with larger userspace buffers and extended the AArch64 ELF loader to accept high-address load segments below the heap. [Virtio-gpu GET_CAPS](https://gitee.com/openkylin/x-kernel/commit/d6033d6bad707da3af33a38bd97eec6a3766689d) · [AArch64 ELF loading](https://gitee.com/openkylin/x-kernel/commit/79c3ca6727ba7d417d1327d3e83a5c5a70abaf29) · [Contribution archive](https://github.com/youyi-x/x-kernel-contributions)

## Performance Investigations

- **Mesa VirGL resource-cache expiry.** In a Debian 13 AArch64 QEMU/TCG guest, a trace attributed 472.324 ms of a 478.05 ms `glBufferData()` call to synchronous release of 480 expired mapped resources. An experimental worker reduced allocation time and shifted a comparable stall to context teardown. [Mesa resource cache](https://gitlab.freedesktop.org/mesa/mesa/-/blob/mesa-26.3.1/src/gallium/winsys/virgl/common/virgl_resource_cache.c)

## Projects

- **x-kernel Chromium Runtime.** Reproducible Chromium startup, rendering, and memory measurements on AArch64 x-kernel, with a published QEMU/KVM runtime and raw benchmark results. [Project](https://github.com/youyi-x/x-kernel-chromium) · [T26 release](https://github.com/youyi-x/x-kernel-chromium/releases/tag/t26-watchdog-off-v2)
