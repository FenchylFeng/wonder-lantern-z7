# Z7 实验项目（旧版）

[English](README.en.md)

该仓库新功能的实现方式是**直接修改固件本身**，而不是更安全的侧载方案（固件中只写加载器，新增功能写在卡上模块，开机后再注入系统），请自行判断风险。

后续将在 https://github.com/WonderLantern/wonder-lantern-z7 更新侧载版。本仓库将不再更新

**实验性固件可能存在数据丢失、死机、失去官方质保等风险。如果您选择接受并使用了我的固件，则出现的任何问题，本人不负任何责任。目前尚无经过验证的应急恢复方案。** [风险说明](RISK_NOTICE.md)

本仓库是面向**初代尼康 Z7 C 3.80** 的独立研究分支。项目来源和各组件的提交记录见 [上游清单](UPSTREAMS.json)。

另外也可以尝试项目 https://github.com/tylermcm/nikon-z7-extensions

## 当前版本 · v1.6

v1.6 新功能及修复

- **镜头焦距显示**（`d12`）适用于 PZ 和非 PZ 镜头，可选「全部取景页面」「仅详细参数页」或「关」。
- **副选择器操作菜单**（`f10`）在 MENU 菜单和照片回放中用摇杆代替方向键，按下中央等同于 OK。回放时 OK 的行为由 `f3`「OK按钮」的「播放模式」设定决定。
- 修复菜单 d9 页面偶发的字符显示错误

V1.5 已有功能

- **更多取景网格**：可选 4×4（官方）、3×3 和 2×2，可在自定义设定 `d9` 控制。
- **新版电子水平仪**：实现类似 Z8 C 3.12 的 Type A 型电子水平仪。
- **直方图与水平仪同框**：可选直方图、直方图与水平仪同框、仅水平仪三种显示设置，通过 Disp 按键切换。
- **电量百分比**：在取景页的电池图标内显示电量百分比。电量在 20% 及以下时显示红色。
- **ISO AUTO 快捷切换**：双击 ISO 按钮可开启/关闭自动 ISO，可在自定义设定 `f8` 开启该功能。
- **后键 AF-C 对焦**：对焦设定为 AF-S（单次对焦）时，可以使用 AF-ON 键进行 AF-C（连续对焦），可在自定义设定 `f9` 开启该功能。

v1.6 所有功能已通过尼康 Z7 实机验证，包括照片回放中的摇杆操作。

## Windows 免安装工具（v1.6 回放摇杆修订版）

`Z7_FirmwarePatch_V1.6.exe` 是面向 Windows x64 的单文件工具，双击即可运行，无需安装 Python 或 LLVM。可按打包说明从源码生成 EXE。 [GitHub 发布页](https://github.com/FenchylFeng/wonder-lantern-z7/releases) · [使用与打包说明](docs/DISPLAY_V4.md#standalone-windows-patcher)

1. 下载初代 Z7 C 3.80 的原厂固件 `Z_7_0380.bin`。 [尼康下载中心](https://downloadcenter.nikonimglib.com/zh-cn/download/fw/558.html)
2. 打开工具，点击「选择文件」选中原厂固件，再点击「选择位置」指定保存目录。若目录中已有 `EG161080.BIN`，请选择其他目录。
3. 点击「生成V1.6固件」，阅读风险提示后选择「同意并生成固件」。程序会校验原厂固件的 SHA-256，并在生成的完整 EG 通过 SHA-256 和 CRC 校验后保存为 `EG161080.BIN`。

## 刷写步骤

刷写实验性固件可能导致数据丢失或相机永久无法启动。目前尚无经过验证的应急恢复方案。 [风险说明](RISK_NOTICE.md)

1. 确认机身为初代尼康 Z7，当前固件为 C 3.80，且未安装付费 RAW 视频升级。
2. 用 v1.6 免安装工具生成 `EG161080.BIN`，或从源码构建并将完整 EG 文件 `display.emulator.eg.bin` 重命名为 `EG161080.BIN`。确认 SHA-256 与下方的 v1.6 参考值一致。
3. 备份相机设定和卡内数据。准备一张已在相机中格式化的兼容存储卡，将 `EG161080.BIN` 复制到卡的根目录，确保根目录中只有这一份固件文件。核对卡上文件的 SHA-256 后，安全弹出存储卡。
4. 在相机关机时插卡，使用充满电的电池开机，并且**确保相机安装着尼康原厂镜头或未安装镜头，严禁安装着副厂镜头或转接环进行升级**。进入「设定菜单 → 固件版本 → 更新」。新版本号仍为 C 3.80。若没有「更新」项、相机提示不兼容，或确认画面显示的目标版本并非 3.80，说明固件存在问题，请不要更新固件。
5. 确认开始更新后，保持供电并保留存储卡在机内，直至相机明确提示完成。按屏幕指示关机、取卡并重启。 [尼康原厂固件更新参考](https://downloadcenter.nikonimglib.com/zh-cn/download/fw/558.html)
6. 重启后，在照片模式后屏检查自定义设定 d9 的 3×3 和 2×2 网格、DISP 切换的水平仪与直方图画面，以及电池图标中的电量百分比。

v1.6 回放摇杆修订版完整 EG（`EG161080.BIN`）的 SHA-256 如下。

```text
b2266dafb9544f8dc9c6dfd2202a98b4166d9f0d7cb015dc663d4477aae46ff6
```

## 由源代码构建

### 在 Linux 或 WSL 构建 v1.6

准备 Python 3.12 或更新版本、Clang 和 LLD，并安装项目的 `type-a` 构建依赖。在仓库根目录运行以下命令，将 `/path/to/Z_7_0380.bin` 替换为原厂固件的本地路径。

```sh
python tools/build_display_type_a.py --source /path/to/Z_7_0380.bin --output .private/build/display-v1.6-playback --af-on-af-c --focal-length --playback-joystick
```

构建完成后，`.private/build/display-v1.6-playback/` 中会生成三个文件。每次构建需指定一个尚不存在的输出目录。

- `display.emulator.eg.bin` 是包含 CRC 的完整固件。用于机身更新时，将它重命名为 `EG161080.BIN`，并按上面的步骤核对 v1.6 的 SHA-256。
- `display.emulator.main.bin` 是供 QEMU 加载的 MAIN 固件映像。
- `display.json` 是构建清单，记录启用的功能、文件大小和 SHA-256，供核对产物和 QEMU 验证使用。

### 在原生 Windows 构建 V1.6 版

在 64 位 Windows 上使用 PowerShell。下载原版固件 `Z_7_0380.bin`，然后在仓库目录执行下列命令。 [尼康官网下载](https://downloadcenter.nikonimglib.com/zh-cn/download/fw/558.html)

```powershell
.\Setup-Z7.ps1 -SourceFirmware 'C:\path\to\Z_7_0380.bin'
```

脚本默认构建 V1.6 回放摇杆修订版，包含 d12 镜头焦距显示、f10 菜单及照片回放摇杆操作和 d9 字符显示修复，并保留 f8 和 f9。它使用 Python 3.12+，按需在私有工作目录准备 Python、依赖包和 LLVM 23.1.5。可用 `-PythonPath` 为新建虚拟环境指定解释器，或用 `-LlvmBin` 指定已有的 Clang 和 LLD。

产物默认写入 `.private/builds/display-v1.6-playback-<时间戳>/`，也可以用 `-BuildDirectory` 指定新目录。目录内包含完整 EG（`display.emulator.eg.bin`）、供 QEMU 使用的 MAIN（`display.emulator.main.bin`）和构建清单（`display.json`）。脚本会读取磁盘上的 EG 和 MAIN，两者的 SHA-256 均符合参考值后才保存本地构建配置。 [V1.6 参考哈希](evidence/v1.6-reference.json)

如需从源码打包 `Z7_FirmwarePatch_V1.6.exe`，先完成上述构建，再按打包说明操作。 [免安装工具打包说明](docs/DISPLAY_V4.md#standalone-windows-patcher)

如需原生 QEMU 模拟器，在构建命令中加上 `-BuildQemu`，然后运行 `.\Run-Z7.ps1 -OpenBrowser` 或打开 `Start-Z7.cmd`。如需构建归档预设，使用 `-Legacy`。 [QEMU 历史构建说明](docs/archive/WINDOWS_BUILD.md)

## 源码与许可

- `z7-firmware-extensions/` 包含固件构建器及 Type A 绘制源码。
- `z7-qemu/` 包含 QEMU 源码覆盖层、显示行序修正和模拟器工具。 [QEMU 构建说明](z7-qemu/docs/build.md)
- `tools/` 包含本地构建及验证脚本。 [实验交接记录](docs/archive/HANDOFF.md)

本仓库按各组件原有许可发布源码。官方固件由使用者自行下载，生成的 EG、MAIN、固件转储和相机截图保存在本地。 [第三方来源与版本](DISPLAY_TYPE_A.md#sources-and-licenses) · [固件扩展许可](z7-firmware-extensions/THIRD_PARTY_NOTICES.md) · [QEMU 版权与许可](z7-qemu/NOTICE.md)

## 上游历史文档

早期网格预览、模拟器环境、快门声音等实验记录见 [上游文档归档](docs/archive/README.md)。
