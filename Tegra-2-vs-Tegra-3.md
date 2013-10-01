diff drivers/video/tegra/host/gr3d/gr3d_t20.c drivers/video/tegra/host/gr3d/gr3d_t20.c reveals that some additional 3d-registers are context-switched for Tegra 3:

ctxsave_regs_3d_global:
* HWCTX_REGINFO(0xe30,   16, DIRECT)
* HWCTX_REGINFO(0x412,    1, DIRECT)
* HWCTX_REGINFO(0x750,   16, DIRECT)
* HWCTX_REGINFO(0x90a,    1, DIRECT)
* HWCTX_REGINFO(0xb04,    1, DIRECT)
* HWCTX_REGINFO(0xb06,   13, DIRECT)

ctxsave_regs_3d_perset:
* HWCTX_REGINFO(0x413,    1, DIRECT)
* HWCTX_REGINFO(0x90b,    1, DIRECT)
* HWCTX_REGINFO(0xe41,    1, DIRECT)

---

Queries supported on Tegra3:
* 0x88bf -- GL_TIME_ELAPSED_EXT (introduced by GL_NV_timer_query)
* 0x8914 -- GL_SAMPLES_PASSED_NV (introduced by GL_NV_occlusion_query_samples)
* 0x8c2f -- GL_ANY_SAMPLES_PASSED_EXT (introduced by EXT_occlusion_query_boolean)
* 0x8d6a -- GL_ANY_SAMPLES_PASSED_CONSERVATIVE_EXT (introduced by EXT_occlusion_query_boolean)