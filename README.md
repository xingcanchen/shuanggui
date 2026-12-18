# 霜轨

第一人称极寒列车生存游戏，用虚幻引擎 5 制作。你是长庚号的列车长：白墙在后面追，一路往南开 60 公里，把车上的人带到还亮着灯的暖港。

> **还在开发中（0.9 版）。** 从开局到结局能完整玩通，但还会有粗糙的地方和没修好的问题。游戏里的文字只有中文。

![主菜单](docs/screenshots/01-main-menu.jpg)

## 能玩什么

- 全程 60 公里，经过 6 个区域，气温从 -28 °C 逐区降到 -66 °C；遇上寒流、被白墙追上时还会更冷。
- 途中 7 个车站，终点是暖港。
- 白墙在身后一路追赶。
- 开车要烧燃料。用抓取臂捞路边的补给箱，到站下车搜物资，外面很冷，要盯住体温。
- 10 种设备，可以在车上造、摆放和拆掉。
- 车头之外有 5 种车厢可挂，整列最多 7 节（含车头）。
- 乘员最多 6 人，有 4 种专长，可以给他们派活。
- 3 档难度，4 种结局，还有无尽模式。

## 截图

驾驶室

![驾驶室](docs/screenshots/02-cab.jpg)

雪原上的长庚号

![雪原上的长庚号](docs/screenshots/03-train-on-snowfield.jpg)

黑昼隘口，驶进暖港

![黑昼隘口，驶进暖港](docs/screenshots/04-arriving-at-haven.jpg)

## 下载和运行

1. 到 [Releases](../../releases) 下载 `Shuanggui-2026.12.16-win64.zip`（733.6 MB，解压后 874.2 MB）。
2. 先把压缩包整个解压出来，不要在压缩软件里直接双击运行。
3. 打开“霜轨”文件夹，双击 `霜轨.exe`。
4. 第一次运行时，Windows 可能弹出蓝色的“Windows 已保护你的电脑”。点“更多信息”，再点“仍要运行”。这是因为程序没有数字签名，Windows 不认识它。
5. 第一次启动要等一会儿，画面会自己准备好。
6. 如果提示缺少 `VCRUNTIME140.dll`、`MSVCP140.dll` 之类的文件，运行文件夹里的 `Engine\Extras\Redist\en-us\vc_redist.x64.exe`，装好微软的运行库后再打开游戏。

**压缩包校验：** 769,225,375 字节，里面 31 个文件，解压后共 916,617,188 字节。SHA-256：`48287c8c03de5d78df956ced26811af20f9db87158e2cbdd0c70a7ff68d7a1f4`

**需要的电脑：** 64 位 Windows 10 或 11，支持 DirectX 12 的显卡（目前只在一台 RTX 4090 电脑上测过）。

- 画面不流畅时，到“设置”里调低画质。
- 觉得晃得头晕，把“设置”里的“画面震动”调小（拉到最左边就不再震动），再把“走路时画面晃动”关掉。
- 车里本来就偏暗，看不清时把“设置”里的“画面亮度”往右调。

## 操作

| 按键 | 作用 |
|---|---|
| W A S D | 走路 |
| 鼠标 | 看四周 |
| E | 使用、拉操纵杆（对着按一下） |
| Q | 反方向，或者关掉设备 |
| 空格 | 跳 |
| 左 Shift | 跑 |
| 左 Ctrl 或 C | 蹲 |
| B | 造东西 |
| Tab | 看物资、乘员、列车、行程和手记 |
| G | 把背包里的东西全存进车上的仓储 |
| F | 手电 |
| 1 2 3 | 吃口粮、用医疗包、贴保暖贴 |
| R | 转动要摆放的设备 |
| X | 拆掉设备 |
| 鼠标左键 | 摆放、发射 |
| 鼠标右键 | 取消、离开抓取臂和破冰炮 |
| Esc | 暂停、存档、设置 |

- 车停稳了才能下车。冷了就回车上。
- 下车时会自动从仓储带上两份保暖贴和一个医疗包，按 3 和 2 使用。
- 乘员在设备前值守时，对着他按 Q 就能换你来用那台设备。

## 存档

离站开出一段后、进入新区域时，以及旅程中每隔 4 分钟，游戏会自动保存；暂停菜单里也能手动保存。人在车外或坐在控制台上时不会存档。存档在这个文件夹：

```
%LOCALAPPDATA%\FrostRail\Saved\SaveGames
```

把这一行粘到资源管理器的地址栏，按回车就能打开。换电脑时把它一起拷过去就行。删掉游戏文件夹不会删掉存档。

## 关于 FrostRail 这个名字

游戏的名字只有中文《霜轨》。窗口标题、任务管理器里的进程名、游戏主程序（FrostRail 子文件夹里那个）的文件属性、这个子文件夹的名字和存档路径，都还带着英文 FrostRail，这是开发时用的代号，已经编进了程序，这一版改不了。用来启动游戏的 `霜轨.exe` 是虚幻引擎自带的启动程序。右键看 `霜轨.exe` 的属性，会显示 BootstrapPackagedGame 和一句占位的英文版权文字；鼠标停在它上面时，还会显示公司 Epic Games, Inc.。任务管理器里也会出现 BootstrapPackagedGame，这些都不影响使用。本作和商业游戏 Frostrail 等同名或名字相近的游戏没有任何关系。

## 谁做了什么

- **制作人（作者本人）**：发起项目，起了英文暂定名 FrostRail；贴了一份约 3000 字的开发计划（灵感是《雪国列车》《木筏求生》《冰汽时代》，有核心玩法循环、架构规矩、设备和路线图）；玩过第一版后提了一份分三部分（手感、声音、画面）的升级要求；指定画风参照《地铁》系列；要求配乐改用 MuseScore 制作、换成木吉他、手风琴、大提琴等编制；提了三段界面要求；试玩、拍板。没有写代码、建模、画图、作曲。
- **Claude Code（Anthropic Claude Opus 5.5）**：按 FrostRail 定下中文名“霜轨”；世界观、设计定稿、绝大部分代码、用 Blender Python 脚本做的 261 个模型、用代码生成的全部贴图和界面、配乐编写、音效合成和混音、试玩机器人和自动测试、打包。
- **Codex（OpenAI）**：部分后端初稿、声音定位和配乐分层、代码审查。
- **Gemini（Google）**：剧情文字初稿，改过部分界面文案。

**时间：** 北京时间 2026 年 12 月 14 日下午开工，约 7 小时做出能通关的第一版；从开工到三轮升级全部做完（12 月 16 日凌晨），前后约 37 小时。

## 外部素材

- 乘员的人体模型和待机动作来自虚幻引擎自带的模板。
- 乐器声音由 MuseScore Studio 的 Muse Sounds 演奏；木吉他和手风琴用 [FreePats](https://freepats.zenvoid.org/) 的开源录音（CC0）。
- 部分音效用 [Sonniss.com](https://sonniss.com/) GDC 游戏音效包里的录音剪切混音。
- 字体是思源黑体和思源宋体（SIL Open Font License 1.1），许可原文在压缩包里的“字体许可.txt”。
- 游戏用虚幻引擎 5 制作。Unreal® 是 Epic Games, Inc. 在美国和其他国家的商标或注册商标。Unreal® Engine, Copyright 1998 – 2026, Epic Games, Inc. All rights reserved.

## 许可

- 可以免费下载、游玩，可以录视频、直播。
- 不能倒卖这个游戏。
- 不能提取或单独分发其中的音效、音乐、模型、贴图等素材（字体按 SIL OFL 1.1，照它的规定使用）。
- 第三方素材按各自的许可；和上面几条冲突时，以它们各自的许可为准。

完整条款见 [LICENSE.txt](LICENSE.txt)。

## 为什么不公开源码

这个仓库只放说明、许可和截图，不放源码和虚幻工程；Windows 压缩包放在 Releases 里。工程里有一些用 Sonniss GDC 游戏音效包的录音混出来的音效文件，这些音效可以用在做成的游戏里，但不能单独分发（改过的也一样），所以整个工程不公开。

---

## English

**Shuanggui (霜轨)** is a first-person survival game about driving a train south through deadly cold, made with Unreal Engine 5. This is version 0.9, work in progress: playable from start to finish, with rough edges. The game text is in Chinese only.

- **Download:** get `Shuanggui-2026.12.16-win64.zip` (733.6 MB, 769,225,375 bytes, 31 files, 874.2 MB unpacked; SHA-256 `48287c8c03de5d78df956ced26811af20f9db87158e2cbdd0c70a7ff68d7a1f4`) from [Releases](../../releases), extract it, open the 霜轨 folder and run `霜轨.exe`. If Windows SmartScreen appears, click "More info" → "Run anyway". Requires 64-bit Windows 10/11 and a DirectX 12 graphics card (so far tested only on one RTX 4090 PC).
- **Saves:** `%LOCALAPPDATA%\FrostRail\Saved\SaveGames`
- **About the name:** the game is called 霜轨 (Shuanggui). "FrostRail", the internal development codename, still appears in the window title, the process name in Task Manager, the file properties of the main game program (the one in the FrostRail subfolder), the name of that subfolder and the save path; it is built into the program and cannot be changed in this version. `霜轨.exe`, the file you double-click, is Unreal Engine's stock launcher: its file properties show BootstrapPackagedGame and a placeholder copyright line, and hovering over it shows the company Epic Games, Inc.; Task Manager also lists BootstrapPackagedGame. None of this affects the game. This game is not affiliated with the commercial game Frostrail or any other game of a similar name.
- **Credits:** the producer started the project and named it FrostRail (a working title), posted a development plan of about 3,000 Chinese characters, asked for a three-part upgrade (feel, sound, visuals) after playing the first build, set the art direction (after the Metro series), asked for the music to be made in MuseScore and scored for acoustic guitar, accordion, cello and other instruments, gave three sets of UI requirements, and playtested and made the calls. The producer did not write code, model, draw or compose. Claude Code (Anthropic Claude Opus 5.5) did most of the work: the Chinese title 霜轨 (from the working title FrostRail), the world and the final design, most of the code, 261 models built with Blender Python scripts, all textures and UI generated in code, the music scores, sound effect synthesis and mixing, test bots, automated tests and packaging. Codex (OpenAI) helped with some backend drafts, sound spatialization, music layering and code review; Gemini (Google) drafted story text and revised some UI copy.
- **Third-party assets:** crew body models and idle animation from the Unreal Engine template mannequin; instruments played by Muse Sounds (MuseScore Studio); guitar and accordion recordings from FreePats (CC0); some sound effects cut and mixed from the Sonniss.com GDC game audio bundle; Source Han Sans / Source Han Serif fonts (Noto Sans SC / Noto Serif SC, SIL OFL). Unreal® is a trademark or registered trademark of Epic Games, Inc. in the United States of America and elsewhere. Unreal® Engine, Copyright 1998 – 2026, Epic Games, Inc. All rights reserved.
- **License:** free to download and play; videos and streams are welcome. Do not resell it, and do not extract or redistribute its sounds, music, models, textures or other assets (the fonts follow the SIL OFL 1.1). Third-party assets stay under their own licenses. See [LICENSE.txt](LICENSE.txt).
- **Source code** is not published: the project contains some sound effects mixed from recordings in the Sonniss GDC game audio bundle, which may be used in a finished game but may not be redistributed on their own, even when modified.
