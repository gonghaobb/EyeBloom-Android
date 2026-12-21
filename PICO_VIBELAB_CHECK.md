# 眸绽 · PICO Vibe Lab 提交前验证

本目录为 Unity 6000.6.3f1 导出的 Android Gradle 工程。包名 `com.ShiliuStudio.EyeBloom`，版本 `0.22.1 (28)`，仅 ARM64，compileSdk / targetSdk / minSdk 为 36 / 36 / 29。保留 PICO Unity SDK、原启动入口和应用图标。

- 使用 Unity 原配 Gradle 9.3.1、NDK 27.2.12479018 重新编译本次导出的 IL2CPP 源码。移除生成源码、本地 SDK 配置和构建缓存，清空 Unity 工程路径，并禁用云端 IL2CPP 任务。
- 在处理前后分别执行 `:launcher:assembleRelease`；处理后日志确认 `:unityLibrary:buildIl2Cpp SKIPPED`。PICO APK 校验通过，15 个原生库与 11 个打包资源内容一致。
- 最终 APK 的包名、版本、启动入口、启动图标及图层/SDF 引用均已校验。APK 使用 Unity 默认 Android Debug 证书，仅供本地验证；云端另行签名。

最终本地验证 APK SHA-256：`4b6756b6472c0e7f753392e8f84ec7c614b86992e2e319d2b94079032258dc78`。

以下 9 个第三方库的 ELF LOAD 对齐低于 16 KiB。PICO 校验器按警告处理；ZIP 对齐结果不能证明这些库支持 16 KiB 页设备。

- `libCameraRenderingPlugin.so`：`0x1000`
- `libPICO_TOBAPI.so`：`0x1000`
- `libPicoAmbisonicDecoder.so`：`0x1000`
- `libPicoAudioRouter.so`：`0x1000`
- `libPicoAudioSDKUnityNativePlugin.so`：`0x1000`
- `libpvrcapturelib.so`：`0x1000`
- `libpxrplatformloader.so`：`0x1000`
- `libpxrplatformloader4j.so`：`0x1000`
- `libtobservice.so`：`0x1000`

本轮未验证 Vibe Lab 云端构建或头显运行。
