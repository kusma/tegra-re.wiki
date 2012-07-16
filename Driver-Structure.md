* /usr/lib/libGLESv2.so - entrypoint
* [/usr/lib/libcgdrv.so](Compiler-Interface) - compiler. driver loads these symbols:
 * CgDrv_Create
 * CgDrv_Compile
 * CgDrv_CleanUp
 * CgDrv_Delete
* /usr/lib/libnvrm.so - ???
 * NvRmMemHandleCreate
 * NvRmMemAlloc
 * NvRmMemHandleFree
 * NvRmMemWrite
 * NvRmMemWr08 (calls NvRmMemWrite)
 * NvRmMemWr32 (calls NvRmMemWrite)
 * NvRmMemPin
 * NvRmMemMap
* /usr/lib/libnvrm_graphics.so - ???
 * NvRmStreamInit (calls NvRmMemHandleCreate, NvRmMemAlloc, NvRmMemMap, NvRmChannelGetModuleWaitBase)
 * NvSchedClientInit (calls NvRmStreamInit)
 * NvRmChannelGetModuleSyncPoint
 * NvRmChannelGetModuleWaitBase
 * NvRmChannelSubmit
* /usr/lib/libnvos.so - ???
* /usr/lib/libnvwsi.so - ???
* /usr/lib/libnvddk_2d.so - ???
 * NvDdk2dOpenOld (calls NvRmStreamInit)
* /usr/lib/libnvdispatch_helper.so - ???
* /usr/lib/libnvddk_2d_v2.so - ???
* /usr/lib/libnvdispmgr_d.so - ???