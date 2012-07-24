Basic overview of the Tegra Kernel Driver:

# nodes:
1. /dev/nvmap - memory management
2. /dev/nvhost-ctrl
3. /dev/nvhost-display
4. /dev/nvhost-gr3d
5. /dev/nvhost-gr2d
6. /dev/nvhost-isp
7. /dev/nvhost-vi
8. /dev/nvhost-mpe
9. /dev/nvhost-dsi
10. /dev/tegra_sema

# /dev/nvmap ioctls:
Taken from ["video: tegra: add GPU memory management driver (nvmap)"](http://nv-tegra.nvidia.com/gitweb/?p=linux-2.6.git;a=commit;h=c4462d163bd4bec7c70478efd8b925ad75bc6834)

* NVMAP_IOC_CREATE = 0xc0084e00
* NVMAP_IOC_CLAIM = 0xc0084e01
* NVMAP_IOC_FROM_ID = 0xc0084e02
* NVMAP_IOC_ALLOC = 0x40104e03
* NVMAP_IOC_FREE = 0x4e04
* NVMAP_IOC_MMAP = 0xc0184e05
* NVMAP_IOC_WRITE = 0x40204e06
* NVMAP_IOC_READ = 0x40204e07
* NVMAP_IOC_PARAM = 0xc0104e08
* NVMAP_IOC_PIN_MULT = 0xc0184e0a
* NVMAP_IOC_UNPIN_MULT = 0x40184e0b
* NVMAP_IOC_CACHE = 0x40184e0c
* NVMAP_IOC_GET_ID = 0xc0084e0d

["video: tegra: host1x driver"](http://nv-tegra.nvidia.com/gitweb/?p=linux-2.6.git;a=commit;h=e5bc8c86174f909e5323167bbe9605c667d31b1a)