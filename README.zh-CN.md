[English](README.md) | [简体中文](README.zh-CN.md)

# 霓虹路网 · NIGHTFALL

**在同一个盲区路口，体验三种不同的「看见」。** 《霓虹路网》是一款 Godot 驾驶演示。车载模式用暗区标出车载传感器看不到的部分；普通 V2X 补入路侧信息；AI-V2X 模式突出优先目标和驾驶建议。三种模式可以在同一场景切换。

[**下载 Windows x64 可玩包 · R2.0.2 4K**](https://github.com/Cher1shovo/neon-road/releases/download/v2.0.2-4k/NeonRoad-R2.0.2-4K-Windows-x64.zip) · [版本说明](https://github.com/Cher1shovo/neon-road/releases/tag/v2.0.2-4k)

## 怎么玩

1. 下载上方的 Windows ZIP，不要下载 GitHub 自动生成的 **Source code** 压缩包。
2. 完整解压后双击 `NeonRoad.exe`。把 `NeonRoad.pck` 留在同一文件夹，不需要安装 Godot 编辑器。
3. 在标题页按 **B** 选择场景。建议先体验广场关卡，用 **Tab** 切换三种模式；跑完后用回放比较同一趟实验中，各策略第一次发出预警的时刻。

| 操作 | 键盘 | 手柄 |
| --- | --- | --- |
| 转向 | A / D | 左摇杆 |
| 加速／制动 | W / S | RT / LT |
| 切换感知模式 | Tab | 方向键上 |
| 切换视角 | C | RB |
| 暂停 | Esc | Start |

## 版本说明与边界

- Godot 4.5，Windows x64。本版本固定以 **3840 × 2160** 做内部渲染，缩小窗口不会降低渲染分辨率。最低硬件要求尚未测定。
- 游戏内可用触觉测试调节手柄振动强度，未逐一验证不同手柄型号。
- 这是可玩的仿真演示，不是实车驾驶辅助系统。公开版提供可玩包及随包许可说明，不包含 Godot 项目源码。
