# 眸绽 · EyeBloom

在自己的房间里，看一朵花随呼吸舒展。注视蝴蝶，轻捏指尖邀它停驻，慢慢移动手，更多蝴蝶会跟着你起舞。

**PICO 混合现实体验** · Unity 6000.6.3f1 · Android ARM64 · 0.22.1

## 体验

- **呼吸之花**：跟着花瓣舒展与回落，按自己舒适的节奏呼吸。
- **指尖蝶舞**：注视一只蝴蝶，捏合拇指和食指后松开。蝴蝶停稳后，可以轻轻画圈带动蝶群；再注视并捏合一次即可放飞。
- **空间花瀑**：花枝会沿已扫描到的桌面、窗沿和墙面逐步生长。扫描范围有限时，仍可体验主花与蝴蝶。

## 工程画面

以下画面来自 Unity 模拟房间中的实时渲染。

| 呼吸之花 | 蝶翼近景 |
| :---: | :---: |
| ![淡紫花瓣与花蕊的实时光影](docs/images/unity-breathing-flower.jpg) | ![蓝蝶翅膀与桌面的投影](docs/images/unity-butterfly.jpg) |
| **沿空间表面生长的花瀑** | **蝶群与桌面花带** |
| ![Unity 模拟房间中的窗沿和墙面花瀑](docs/images/unity-flower-cascade.jpg) | ![不同颜色的蝴蝶从桌面花带上飞过](docs/images/unity-butterfly-flock.jpg) |

## 应用宣传效果图

以下是用于展示体验构想的视觉效果图。

| 指尖停蝶 | 花间客厅 |
| :---: | :---: |
| ![蓝蝶停在食指，呼吸之花在桌面上绽放](docs/images/preview-fingertip.jpg) | ![夕阳照进客厅，蓝蝶掠过桌面花园](docs/images/preview-living-room.jpg) |
| **群蝶起舞** | **花心近景** |
| ![一群蝴蝶穿过客厅](docs/images/preview-butterfly-dance.jpg) | ![呼吸之花的花瓣、花蕊与蓝蝶近景](docs/images/preview-flower-closeup.jpg) |

## 构建说明

此仓库包含供 PICO Vibe Lab 云端构建的 Android Gradle 导出工程。`launcher/` 是应用模块，`unityLibrary/` 包含 Unity 运行时和预编译的 ARM64 IL2CPP 库；可编辑的 Unity 场景与原始 C# 工程未包含在此仓库中。

使用 Unity Hub 中与导出版本匹配的 **Unity 6000.6.3f1 Android Build Support**（含 JDK、SDK 和 NDK）。将 `UNITY_ANDROID` 指向该版本的 `PlaybackEngines/AndroidPlayer` 目录，然后在仓库根目录运行：

```sh
export JAVA_HOME="$UNITY_ANDROID/OpenJDK"
export ANDROID_HOME="$UNITY_ANDROID/SDK"
export ANDROID_SDK_ROOT="$ANDROID_HOME"
"$JAVA_HOME/bin/java" \
  -cp "$UNITY_ANDROID/Tools/gradle/lib/gradle-launcher-9.3.1.jar" \
  org.gradle.launcher.GradleMain :launcher:assembleRelease
```

包名为 `com.ShiliuStudio.EyeBloom`，应用入口为 `UnityPlayerActivity`。参见 [Vibe Lab 构建验证记录](PICO_VIBELAB_CHECK.md)和 [PICO 官方提交要求](https://developer-cn.picoxr.com/document/distribute/pico-vibelab-requirements/)。

## 授权提示

本仓库公开供查看，未附通用开源许可证。公开可访问不代表获得修改、再分发或商用授权。

导出工程包含 Unity 运行时、PICO SDK 二进制文件及其他第三方组件。各组件的权利归原权利人，仍适用各自的许可条款。使用、复制或再分发前，请查阅 [PICO SDK 许可条款](https://developer-cn.picoxr.com/document/distribute/sdk-license-terms/)及相关组件的许可，并按要求取得授权。
