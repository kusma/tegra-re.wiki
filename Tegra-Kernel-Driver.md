Basic overview of the Tegra Kernel Driver:

# nodes:
1. /dev/nvmap - memory management. ioctls:
 * NVMAP_IOC_CREATE
 * NVMAP_IOC_CLAIM
 * NVMAP_IOC_FROM_ID
 * NVMAP_IOC_ALLOC
 * NVMAP_IOC_FREE
 * NVMAP_IOC_MMAP
 * NVMAP_IOC_WRITE
 * NVMAP_IOC_READ
 * NVMAP_IOC_PARAM
 * NVMAP_IOC_PIN_MULT
 * NVMAP_IOC_UNPIN_MULT
 * NVMAP_IOC_CACHE
 * NVMAP_IOC_GET_ID
2. /dev/nvhost-ctrl
3. /dev/nvhost-display
4. /dev/nvhost-gr3d
5. /dev/nvhost-gr2d
6. /dev/nvhost-isp
7. /dev/nvhost-vi
8. /dev/nvhost-mpe
9. /dev/nvhost-dsi
10. /dev/tegra_sema