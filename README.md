# Winter-Wonderland# 雪地沙盒 Snow Sandbox

> 基于 **Godot 4.7.2**（GDScript · Forward+ · Jolt Physics）的开放世界雪地沙盒原型 —— **原型阶段 v0.1.0-wip，半成品，持续开发中**游戏只花了大概3天，其余都在玩。。。
>
> 一句话：**雪是状态而不是贴图** —— 走路留脚印、抓雪搓球互掷、推雪球越滚越大、堆三层雪人并装饰、用雪球把它砸倒；穿过木屋门进入「空白世界」，按 B 像搭积木一样盖房子。

![雪顶小木屋 · 极光夜](docs/images/cottage_night.jpg)

## 能玩什么

- **雪地玩法闭环**：走雪留脚印（地形 + 近景雪网 + 1024² 轨迹图三层表现）→ `E` 抓雪搓球 → 左键蓄力投掷（命中留撞击坑）→ `R` 滚雪球（越滚越大，留滚动沟槽）→ `F` 三层堆雪人 → `Q` 装饰（胡萝卜鼻子 / 树枝手臂 / 煤球眼睛纽扣）→ 雪球命中累积应力把雪人砸倒（topple）→ 残骸一段时间后消失。
- **天气与天空**：晴朗 / 小雪 / 中雪 / 大雪 4 档**只改雪花数量**；天空由设置里的「天空」开关在 **极光夜 ↔ 晴朗蓝天白云** 之间切换（下雪时也是同一片蓝天），`1` 键可直接来回切昼夜。
- **开放世界流式地形**：64 m chunk、81 个 chunk 常驻、后台线程建网格；随世界散布雪松、POI、圣诞主题道具（圣诞树 / 雪屋 / 雪城堡，共 10 件，其中雪顶小木屋是 Blender 脚本烘焙的 GLB 高模）。
- **木屋门 ⇄ 空白世界**：靠近木屋门按 `E` 开关，走进门洞穿越到一块 30 m 的网格白台「空白世界」，那里有一扇同款回程门，随时可回雪原。
- **建造系统（空白世界里按 `B`）**：添加 / 拆除 / 变形三工具，9 件家具 + 5 种结构件（墙板 / 门洞 / 窗 / 地板 / 天花板）+ 2 套整屋模板，8 色板上色，0.5 m / 1 m 网格吸附，布局自动存读档；把 Blender 导出的 GLB 丢进 `assets/blank_world/` 约定目录即可无痛替换占位模型（见 [assets/blank_world/README.md](assets/blank_world/README.md)）。
- **全程序化**：除 `assets/festive/house_cottage.glb` 外，所有节点、网格、材质、着色器、贴图、音效（3 首循环 BGM + 7 段音效）均在运行时由脚本生成，**无任何第三方素材**。
- **可改键**：`F1` 打开设置面板，16+ 项玩法按键可重新绑定，选择写入工程目录下的 `saves/`。

## 截图

| | |
|---|---|
| ![极光夜雪原](docs/images/world_aurora_night.jpg) 极光夜雪原：圣诞道具与流式地形 | ![滚雪球](docs/images/roll_ball.jpg) `R` 滚雪球，越滚越大 |
| ![堆雪人](docs/images/snowman_decorated.jpg) 三层雪人 + 装饰完成 | ![白天](docs/images/day_sky.jpg) 晴朗蓝天白云 + 满世界圣诞道具 |
| ![木屋门](docs/images/portal_door.jpg) 木屋门开启，走进门洞穿越 | ![空白世界](docs/images/blank_world.jpg) 空白世界：1 m 网格白台 |
| ![建造模式](docs/images/build_mode.jpg) 建造模式：幽灵预览 + 工具栏 + 色板 | ![整屋室内](docs/images/build_interior.jpg) 整屋模板的室内（家具 / 墙板 / 门窗） |

> 截图来自作者本机的自动验证流程（`-- --autotest` / `-- --build-shot` 等），不代表最终品质。

## 操作

除标注「固定键」外，其余按键都可在设置面板（`F1`）中重新绑定。

| 默认按键 | 作用 |
|---|---|
| `W` `A` `S` `D` / 鼠标 | 移动 / 视角 |
| `Space` / `Shift` / `C` | 跳 / 跑（×1.55）/ 蹲（×0.55） |
| `E` | 抓雪搓球（脚下雪深 ≥ 0.20 m，最多 3 个）；靠近木门 3 m 内优先开关门 |
| 鼠标左键 | 按住蓄力（1.2 s 满），松开投掷雪球 |
| `R` | 开始滚雪球（朝它走就能推着滚大，≥ 0.50 m 可当底座） |
| `F` | 放置 / 叠雪人（底 → 躯干 → 头，按 `F` 逐层叠） |
| `Q` | 装饰已完成的雪人（胡萝卜 / 树枝 / 煤球） |
| `1` | 晴朗 + 昼夜切换（白天 ↔ 黑夜极光） |
| `2` `3` `4` | 小雪 / 中雪 / 大雪（只改雪花数量） |
| `B`（空白世界） | 进入 / 退出建造模式（`Tab` 切分类、`T` 切工具、`Z`/`X` 或右键旋转、`V` 换色 / 重涂、`Alt` 自由摆放） |
| `Esc`（固定） | 释放 / 重新锁定鼠标（设置面板打开时为关闭面板） |
| `F1`（固定） | 打开 / 关闭设置面板（按键绑定 + 背景音乐 + 天空开关） |
| `F3`（固定） | 隐藏 / 显示 HUD |

## 运行

**环境要求**：Windows / Linux / macOS 桌面环境 + **Godot 4.7.2 标准版**（项目启用了 `4.7` 特性、Forward+ 渲染与 Jolt 物理，旧版 4.x 打开会提示升级）。显卡需支持 Vulkan。

**通用方式（推荐）**

1. 到 Godot 官网下载 **Godot 4.7.2 标准版**（非 .NET 版）。
2. 打开 Godot → **Import** → 选择本项目的 `project.godot` → 打开后按 `F5` 运行。

**Windows 一键启动（可选）**

双击 `启动游戏.bat`（调用同目录 `launcher.ps1`，按以下顺序查找 Godot 图形版 exe）：

1. 环境变量 `GODOT_EXE` 指向的 exe
2. 本文件夹里的 `godot.exe`（仓库**不附带**引擎本体：到 Godot 官网下载 4.7.2 图形版 `Godot_v4.7.2-stable_win64.exe`，复制到项目根目录并改名为 `godot.exe` 即可）
3. 环境变量 `GODOT_TOOLS_DIR`（默认 `%USERPROFILE%\Tools\Godot`）里任意 `Godot_v*-stable_win64.exe`（不含 console 版）
4. 系统 `PATH` 里的 `godot`

附加参数会原样传给 Godot，例如 `启动游戏.bat --resolution 1280x720 -- --build-test`；`启动游戏.bat --check` 只打印找到的引擎路径。

> **注意**：首次运行前需要让 Godot 导入一次项目，生成 `.godot/` 缓存（里面有 `class_name` 全局类表；没有它直接运行会报 `Identifier "TerrainMath" not declared` 之类的解析错误）：
> - 用编辑器打开一次项目即可；或者命令行执行 `godot --headless --import --path .`
> - `.godot/` 与 `godot.exe` 都已写入 `.gitignore`，不会进版本库。

**可执行版（.exe）**：仓库暂未附带导出好的可执行文件。需要的话，在 Godot 编辑器里安装 4.7.2 Export Templates → 项目 → 导出 → Windows Desktop，自行导出即可。

**存档位置**：所有存档都写在**工程目录内的 `saves/`**（首次启动自动创建；导出成可执行版后则是 exe 旁的 `saves/`），不会写到 C 盘 `%APPDATA%`：

| 文件 | 内容 |
|---|---|
| `saves/snow_world_save.dat` | 已完成的雪人 + 当前天气 |
| `saves/blank_room_layout.json` | 空白世界的建造布局 |
| `saves/keybinds.cfg` | 自定义按键 |
| `saves/sky.cfg` | 天空开关（极光夜 / 白天） |
| `saves/audio.cfg` | 背景音乐选择 |

> 路径由 `SnowSettings.resolve_saves_dir()` 统一解析；`saves/` 与 `godot.exe` 一样已写入 `.gitignore`，不会进版本库（删掉 `saves/` 即重置全部存档）。

## 自动测试与预览截图

游戏内置无头自动化断言，直接带参数运行即可（把 `godot` 换成本机 Godot 4.7.2 可执行文件 / `--path .` 指向项目目录）：

```powershell
# 主流程 41 项断言（走雪、投掷、滚球、堆雪人、砸倒、天气/天空、改键、音频、极光、圣诞道具；约 80 秒，会弹游戏窗口自动跑完退出）
godot --path . --resolution 1280x720 -- --autotest

# 门 / 双世界 17 项断言（开门 → 穿门 → 空白世界 → 回程 → 关门不可穿；无头，约 1 秒）
godot --headless --path . --fixed-fps 60 -- --portal-test

# 空白世界建造系统 44 项断言（目录、三工具、吸附、上色、整屋、存读档、GLB 接口、HUD；无头，约 2 秒）
godot --headless --path . --fixed-fps 60 -- --build-test

# 预览截图（输出到 screenshots/，该目录不进版本库）
godot --path . --resolution 1280x720 -- --festive-preview   # 圣诞道具合影 + 雪顶小木屋特写
godot --path . --resolution 1280x720 -- --aurora-gallery=sky # 天空内置极光多机位
godot --path . --resolution 1280x720 -- --portal-shot       # 门与空白世界
godot --path . --resolution 1280x720 -- --build-shot        # 建造系统 6 张
```

最近一次验证（Godot 4.7.2，开发机实测）：`--autotest` 41/41 PASS、`--portal-test` 17/17 PASS、`--build-test` 44/44 PASS（存档目录改到 `saves/` 后复跑 `--portal-test` 与 `--build-test` 全部 PASS）。更早的实现细节与逐项数据见 [docs/DEVLOG.md](docs/DEVLOG.md)。

## 项目结构

```
project.godot                 Godot 工程配置（1280×720，Forward+，Jolt，autoload SnowSettings）
scenes/main.tscn              唯一场景：根 Node3D 挂 main.gd，其余全部运行时生成
scripts/                      GDScript 源码（约 30 个文件）
  main.gd                       节点搭建、环境/后处理、存档读写、双世界切换、测试入口
  snow_settings.gd              autoload：全局常量、按键目录与自定义绑定、天空开关
  terrain_math.gd / trail_map.gd / snow_system.gd / near_snow.gd   地形高度、轨迹图、三层雪面
  world_streamer.gd             64 m chunk 流式、POI、雪松与圣诞主题散布
  player.gd / snowball.gd / roll_ball.gd / snowman.gd / snowman_registry.gd   玩法与物理
  weather_system.gd / aurora.gd 天气、昼夜、天空内置极光
  festive_kit.gd / festive_props.gd  圣诞道具程序化建模（木屋优先读 GLB）
  portal_door.gd / blank_world.gd    木屋门与空白世界
  blank_build*.gd                   建造系统（核心 / 目录 / 模型 / 自测 / 截图）
  audio_mgr.gd / hud.gd / fx.gd     程序化音频、HUD 与设置面板、雪雾特效
  autotest.gd / *_gallery.gd / *_shot.gd / *_selftest.gd  自动测试与预览截图
shaders/                      12 个 .gdshader + 3 个 .gdshaderinc（雪、天空、极光、光幕、地面等）
assets/festive/               house_cottage.glb（雪顶小木屋，Blender 烘焙高模）
assets/blank_world/           建造系统 GLB 投放目录 + 接入说明 + catalog 示例
tools/blender/                Blender 后台建模脚本（bl_kit.py 工具箱、build_cottage.py、door_prompt.md）
docs/                         DEVLOG.md（开发日志）、images/（README 截图）
saves/                        （运行时自动创建，不进版本库）全部存档：雪人/天气、按键、天空、音乐、建造布局
启动游戏.bat / launcher.ps1   Windows 一键启动器
```

## Roadmap / 已知限制

**已知限制（相对最初设想尚未实现的部分）**

- **多人联机**：未实现，当前为纯单机原型；雪系统盖章 API 已集中在一处，便于后续改 RPC。
- **角色模型与动画**：玩家是第一人称胶囊体 + 相机，暂无第三人称角色模型。
- **雪地轨迹持久化**：轨迹图按 128 m tile 内存 LRU 换页，不落盘；落盘存档目前只有雪人/天气（`saves/snow_world_save.dat`）、设置与按键（`saves/keybinds.cfg`、`sky.cfg`、`audio.cfg`）、建造布局（`saves/blank_room_layout.json`）。
- **碰撞**：雪松 / 石头等散布装饰为无碰撞体 MultiMesh；只有圣诞道具（带圆柱碰撞）、可建造物、门、地形有碰撞。
- **空白世界家具**：内置为程序化占位模型，实际外观取决于后续放入的 GLB。
- **可执行版 / 安装包**：暂未提供，需要自行用 Godot 导出。

**Roadmap**

- [ ] 空白世界：更多结构件（楼梯、屋顶、更多门窗样式）与整屋模板
- [ ] 用 Blender 高模替换更多道具占位模型（沿用雪顶小木屋的烘焙管线）
- [ ] 玩家角色模型 / 第三人称视角
- [ ] 雪地状态按 tile 落盘 + 多人联机实验
- [ ] 导出 Windows / Web 可执行版并发布到 Releases

## 许可与致谢

- 代码、着色器、工具脚本与程序化生成的资源均以 **MIT License** 发布，见 [LICENSE](LICENSE)。
- `assets/festive/house_cottage.glb` 由 `tools/blender/build_cottage.py` 脚本生成，随项目同许可分发。
- 项目不包含任何第三方美术 / 音频素材；雪顶小木屋的造型参考图（AI 生成）未随仓库分发。
- 开发过程、数值设计、逐项验证记录见 [docs/DEVLOG.md](docs/DEVLOG.md)。
