# 眸绽 · PICO Vibe Lab 提交前验证

本目录是 Unity 6000.6.3f1 导出的 Android Gradle 工程，供 Vibe Lab 云端打包。包名 `com.ShiliuStudio.EyeBloom`，版本 `0.19.1 (23)`，仅 ARM64，compileSdk / targetSdk / minSdk 为 36 / 36 / 29。保留现有 PICO Unity SDK 和 `UnityPlayerActivity` 入口。

- 使用 Unity 原配 Gradle 9.3.1、AGP 9.1.1、NDK 27.2.12479018 执行 `:unityLibrary:buildIl2Cpp --rerun`，编译真实 ARM64 ELF，验证 `il2cpp_init` 和 `il2cpp_runtime_invoke` 导出符号及 NDK 标识 `r27c / 12479018`。`libil2cpp.so` 共 58,104,160 字节；GitHub 会提示超过 50 MiB，但低于 100 MiB 单文件上限。
- 清空两个 Unity 源工程路径，禁用 IL2CPP 构建任务并移除其生成源码、符号及 `local.properties`，保留 Unity 安装路径、`gradle/` 和标准签名配置。`.vibelab-prebuilt.json` 绑定预编译库、配套 metadata 和本地原生库的 SHA-256。
- 在干净副本执行 `:launcher:assembleRelease`，得到唯一完整 APK，日志确认 `:unityLibrary:buildIl2Cpp SKIPPED`。PICO APK 校验器通过；转换前后 15 个原生库与 11 个 APK 资源字节一致。APK ZIP CRC、ZIP 对齐和默认 Android Debug 证书校验通过。云端会另行签名。
- 保留眸绽自己的启动图标及两组图层/SDF 引用。前景 SDF 的非零区域比源图最多外扩 31 像素，与该 Unity SDK 使用的 32 像素距离场范围相符。

最终本地验证 APK 的 SHA-256：`f77f5bd256c48c354be06e1d8b8f2481bcc69fe2ddf7f8078f35939701a1e8ea`。

默认页大小策略为 `warn`。以下 9 个插件库的 ELF LOAD 对齐低于 16 KiB；它们以压缩形式进入 APK，ZIP 对齐通过不能证明 16 KiB 页设备兼容：

- `libCameraRenderingPlugin.so`：`0x1000`
- `libPICO_TOBAPI.so`：`0x1000`
- `libPicoAmbisonicDecoder.so`：`0x1000`
- `libPicoAudioRouter.so`：`0x1000`
- `libPicoAudioSDKUnityNativePlugin.so`：`0x1000`
- `libpvrcapturelib.so`：`0x1000`
- `libpxrplatformloader.so`：`0x1000`
- `libpxrplatformloader4j.so`：`0x1000`
- `libtobservice.so`：`0x1000`

下次导出，请先导出到新的空目录，用同版本 Unity 工具链预编译并重新生成清单，再进行干净 Release 验证；不要混用旧 `libil2cpp.so` 与新 metadata。

发布时提交此工程的 GitHub 仓库地址和完整 40 位 Commit ID；平台从仓库打包，不直接接收 APK。私有仓库需配置 Vibe Lab 提供的只读 Deploy Key。作品名称、版本说明、海报和详情页截图等需在发布流程中补齐。本地检查未验证 GitHub 云端检出、Vibe Lab 云端构建、审核或头显运行。

[PICO Vibe Lab 官方提交要求](https://developer-cn.picoxr.com/document/distribute/pico-vibelab-requirements/)
