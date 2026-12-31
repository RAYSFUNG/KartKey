# KartKeyV1.0

**Windows 按键显示覆盖层 · 第一版最终版**

> **重要提示：如果要使用小键盘，请关闭 NumLock（Num Lock 指示灯熄灭）后再使用。**

> **运行权限：程序默认以管理员身份启动，启动时 Windows 会弹出 UAC 确认，请选择“是”。**

KartKeyV1.0 是一个轻量、透明、可置顶的 Windows 按键显示工具。启动后，屏幕上会显示一个按键覆盖层，实时高亮当前按下的按键。本版为第一版最终版（First Final Release），作者为 **RAYS**。本软件借助 AI 工具辅助开发，部分代码、调试与文档由 AI 工具生成或协助整理，并非完全由作者独立编写。

> 本仓库是 **KartKeyV1.0 成品发布页**，发布编译后的程序、使用说明和著作权声明，不包含源代码。  
> 著作权人：**RAYS**。详见 [LICENSE](LICENSE)。

![KartKeyV1.0 默认按键覆盖层](docs/overlay.png)

## 下载

前往 [Releases · KartKeyV1.0](https://github.com/RAYSFUNG/KartKey/releases/tag/KartKeyV1.0) 下载：

- `KartKeyV1.0.zip`：发布包，内含 `KartKeyV1.0.exe`、`使用说明.txt`、`版权声明.txt`
- `KartKeyV1.0.exe`：单独的成品程序
- `KartKeyV1.0-Manual-zh-CN.txt`：完整中文使用手册
- `KartKeyV1.0-Copyright-zh-CN.txt`：著作权与使用许可声明
- `SHA256SUMS.txt`：发布文件校验值

本程序为单文件、免安装程序，不需要安装 .NET 或任何运行库（Windows 10/11 自带 .NET Framework 4.x）。程序默认以管理员权限启动，启动时 Windows 会弹出 UAC 提示，请选择“是”。

配置与日志保存在 `%LOCALAPPDATA%\KeyOverlayLite\`：`settings.xml` 为设置，`KartKeyError.log` 为诊断与错误日志。**每次启动都会先删除旧的 `KartKeyError.log`**，只保留本次运行的记录；运行中超过 512 KB 也会自动清空。删除 `settings.xml` 即可恢复默认设置；软件所在目录不会生成日志文件。若该目录不可写，日志会退到 `%TEMP%\KeyOverlayLite\KartKeyError.log`；旧版遗留的 `lite.log` / `lite-error.log` 会在启动时清理。

## 功能总览

### 1. 实时按键显示与多键同时高亮

- 固定使用 **RAYSMade3** 覆盖层布局：`Shift`、`Ctrl`、`←`、`↓`、`→`、`↑`、`空格`；可开启上键右侧的附加空白按钮。
- 每个按键独立维护状态，支持多个键同时按下、同时高亮；松开其中一个不会影响其它按键。
- 覆盖层为透明分层窗口，按键按下时切换为高亮图，松开后恢复普通图。
- 小键盘按物理扫描码识别为小键盘键；**使用小键盘时请关闭 NumLock（Num Lock 指示灯熄灭）**；方向键、Ctrl、Shift 等区分左右物理键。
- 输入状态由三路合并判断：**物理位图 OR Raw Input 实时状态 OR GetAsyncKeyState 同刻快照**，不会因某个通道的瞬时漏报而误熄另外的按键。

![多键同时高亮](docs/multi-key.png)

### 2. K70 MAX FlashTap / SOCD 物理按键位图

针对 CORSAIR K70 MAX 磁轴键盘，KartKeyV1.0 直接读取键盘厂商 HID 接口 `MI_02` 的**原始物理按键位图**：

- 接口：Usage Page `0xFF42` / Usage `0x02`，输入报告 65 字节。
- 报告偏移 3 开始的 16 字节是 128 位 HID Keyboard/Keypad Usage 位图；`A` = Usage `0x04`，`NumPad5` = Usage `0x5D`。
- 该位图由键盘固件在 FlashTap/SOCD 处理**之前**生成，因此即使固件的“后覆盖（LastPriority）”把旧键从系统键盘报告里屏蔽，覆盖层仍能同时看到两个物理按键。
- 例如配对键为 `NumPad5 + A` 时：两键同时按住会同时亮；只松开 A 则 A 熄灭、NumPad5 保持；只松开 NumPad5 则 NumPad5 熄灭、A 保持；两键都松开后全部熄灭。
- **不读取 iCUE 配置文件，不读取驱动配置，不做状态机推断，不向键盘写入任何数据，不安装驱动。**
- 仅只读打开该接口；找不到 K70 MAX、接口不可用或其它键盘时，自动退回普通系统输入通道。
- Shift/Ctrl/Alt 等修饰键的 HID Usage 不在 0–127 位图内，继续使用系统输入通道判断，不影响 Shift 时长条。

诊断日志会记录三路状态，例如：

```text
highlight idx=7 key=A down=True raw=False snap=False phys=True
```

启动时若通道启用，日志会出现：

```text
physical keyboard bitmap attached: K70 MAX MI_02
physical keyboard bitmap ready: MI_02
```

### 3. Shift 按住时长条

- 按住 Shift（或按住被绑定到 Shift 项的键）时，Shift 键正上方出现一条与 Shift 等宽的橙色时长条。
- 按住时从左侧匀速向右变长，约 1.5 秒长满；松开后长度定格，整条继续向右滑出。
- 多次按压会像“火车”一样一节接一节出现，开出轨道后自动消失。
- 条内显示最近一次按住的时长（单位秒，保留两位小数）；全部开走后读数再停留约 0.7 秒。
- 高帧刷新为 144 Hz，**仅在橙条可见时开启**；空闲时关闭。采用整数像素绘制，边缘为硬边，适配透明底色。
- 作者本机实测：空闲约 0.4% CPU（单核），橙条动画期间约 3.5% CPU（单核）。

![Shift 按住时长条](docs/shift-timer.png)

### 4. 按键改绑

- 覆盖层的 8 个位置（含可选附加空白按钮）都可以改绑到其它按键。
- 改键窗口会列出当前布局和键位；点“改成其他键…”后按下目标键即可绑定。
- `Esc` 取消改键，`F12` 保留为鼠标穿透快捷键。
- 支持“恢复此键”和“全部恢复为默认”；改键结果立即生效并保存。

![改键窗口](docs/key-binding.png)

### 5. 按钮样式与自定义文字

- 全局默认样式可选：
  - **默认样式**：显示按钮原图及原字样。
  - **空白样式**：无字样，可自定义文字。
- 每个按钮可单独选择“跟随全局 / 默认样式 / 空白样式”。
- 空白样式最多支持 16 个字符的自定义文字（中文、英文、数字、符号），自动缩放并绘制白色字、黑色描边。
- 可开启“上键右侧的附加空白按钮”：固定为空白样式，可单独绑键并填写文字。
- 样式修改立即生效并保存。

![按钮样式与文字](docs/button-style.png)

### 6. 窗口操作、托盘与控制面板

- 鼠标左键拖动覆盖层可移动位置，位置会自动记住。
- 右键覆盖层可以打开菜单：更改按键、按钮样式与文字、显示/隐藏、鼠标穿透、锁定位置、始终置顶、退出。
- `F12` 切换鼠标穿透；穿透后仍可通过控制面板或托盘操作。
- “锁定位置”防止误拖动；“始终置顶”开启后每秒重新压一次 Z 序，防止被其它置顶窗口抢到前面。
- 任务栏中显示覆盖层本身；托盘图标双击打开控制面板，右键提供常用操作。
- 控制面板可更改按键、更改样式、显示/隐藏覆盖层、切换鼠标穿透/锁定/置顶、退出程序。
- 关闭控制面板只是收起面板；要退出请点“退出程序”或关闭任务栏/托盘中的主程序。

### 7. 单文件、资源内嵌与配置

- 只有一个 `KartKeyV1.0.exe`，布局和按键图片全部内嵌，不依赖外部图片或 XML 文件。
- 文件版本信息：`ProductName = KartKeyV1.0`、`FileVersion = 1.0.0.0`、作者署名 `RAYS`。
- 设置保存在 `%LOCALAPPDATA%\KeyOverlayLite\settings.xml`；删除即恢复默认。
- 诊断与错误日志统一在 `%LOCALAPPDATA%\KeyOverlayLite\KartKeyError.log`（该目录不可写时退到 `%TEMP%\KeyOverlayLite\KartKeyError.log`）；每次启动先删除旧日志，运行中超过 512 KB 也会自动清空，不会无限增长。软件所在目录不会生成日志文件。

### 8. 性能与输入安全

- 不使用全局鼠标钩子，不拦截、不修改、不注入键盘输入。
- 按键读取采用被动 Raw Input（`RIDEV_INPUTSINK`）和 16 ms 定时轮询；状态没有变化时不重绘。
- 144 Hz 定时器只在 Shift 橙条可见期间运行；图片和字体位图按需缓存并在关闭时释放。
- 没有网络功能、没有遥测、没有自动更新；程序只读取按键状态与本地设置，K70 MAX 物理通道也只读不写。

### 9. 自检与诊断命令

成品程序内置以下命令行模式，便于排查问题（普通用户不需要使用）：

```text
KartKeyV1.0.exe --selftest-keys              # 键位映射、多键状态、K70 物理位图等逻辑自检
KartKeyV1.0.exe --selftest-style <目录>       # 按钮样式/文字/附加按钮自检并输出截图
KartKeyV1.0.exe --selftest-multihl <图片>     # 多键同时高亮渲染自检
KartKeyV1.0.exe --selftest-main <图片>        # 渲染控制面板
KartKeyV1.0.exe --selftest-ui <图片>          # 渲染改键窗口
KartKeyV1.0.exe --selftest-shift <图片>       # 渲染 Shift 时长条
KartKeyV1.0.exe --audit                       # 综合审计
```

## 快速开始

> **如果要使用小键盘，请先关闭 NumLock（Num Lock 指示灯熄灭）。**

1. 从 [Releases](https://github.com/RAYSFUNG/KartKey/releases/tag/KartKeyV1.0) 下载 `KartKeyV1.0.zip` 并解压到任意文件夹。
2. 双击 `KartKeyV1.0.exe`，在 Windows 弹出的 UAC 提示中点击“是”。
3. 按住键盘上的键，屏幕上对应的按键会亮起；按 `F12` 可让覆盖层鼠标穿透。
4. 右键覆盖层或托盘图标可打开控制面板、改键、设置样式。
5. 退出请用托盘/控制面板的“退出”，或关闭任务栏里的 `KartKeyV1.0` 窗口。

## 系统要求

- Windows 10 或 Windows 11。
- 系统自带的 .NET Framework 4.x（Windows 10/11 已内置，无需额外安装）。
- 默认以管理员权限启动（启动时确认 UAC）；无需安装驱动、无需联网。

## 已知限制

- 覆盖层可能无法显示在“独占全屏”游戏之上；请把游戏改为“无边框窗口 / 窗口化”，或开启“始终置顶”。
- K70 MAX 物理位图通道仅适用于具备该厂商接口的 K70 MAX 键盘；其它键盘自动使用系统输入通道，无法从系统层面恢复被固件屏蔽的按键。
- 修饰键（Shift/Ctrl/Alt 等）使用系统输入通道；K70 MAX 物理通道覆盖的是普通键与键盘 Usage 0–127 的按键。
- 本仓库不包含源码；只发布 KartKeyV1.0 成品及文档。

## 问题反馈

请在 [Issues](https://github.com/RAYSFUNG/KartKey/issues) 中反馈，并尽量附上：

- Windows 版本和键盘型号；
- 重现步骤（按下了哪些键、期望显示什么）；
- `%LOCALAPPDATA%\KeyOverlayLite\KartKeyError.log` 中相关几行（日志可能包含按键记录，请只粘贴必要片段，不要上传包含隐私输入的完整日志）。

## 版本信息

- **产品名称**：KartKeyV1.0
- **版本**：1.0（第一版最终版 / First Final Release）
- **作者署名**：RAYS
- **著作权人**：RAYS
- **开发方式**：借助 AI 工具辅助开发（部分代码、调试与文档由 AI 工具生成或协助整理）
- **发布日期**：2026-12-31
- **最近修复**：2026-12-31 修复 K70 MAX 物理键盘读取线程在垃圾回收后可能导致的偶发闪退
- **运行权限**：默认以管理员身份启动（`requireAdministrator`，启动时 UAC 确认）
- **日志位置**：`%LOCALAPPDATA%\KeyOverlayLite\KartKeyError.log`；不可写时退到 `%TEMP%\KeyOverlayLite\KartKeyError.log`（每次启动删除旧日志，始终不在软件所在目录生成）

## 著作权与许可

Copyright © 2026 RAYS. All rights reserved.

KartKeyV1.0 的程序实现、中文界面、文档、图片与发布包的著作权归 **RAYS** 所有，除非另有说明。允许个人免费下载、安装和使用本发布包；未经著作权人书面许可，不得修改、再分发、出售、出租、反编译或用于商业产品。

完整条款见 [LICENSE](LICENSE)。
