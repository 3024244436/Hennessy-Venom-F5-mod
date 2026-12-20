# Hennessey Venom F5 · Cyberpunk 2077

《赛博朋克 2077》PC 版独立车辆 Mod，版本 **V10（0.10.0）**。车辆采用白色车漆、黑色轮毂和三段式红色发光轮圈，支持简体中文和英文。虚拟汽车经销商售价为 **€$1,000**，街头声望要求为 0。

**[下载 V10 安装包](https://github.com/3024244436/Hennessy-Venom-F5-mod/raw/refs/heads/main/Hennessey_F5_VCD_v10.zip)** · [下载 WolvenKit 工程](https://github.com/3024244436/Hennessy-Venom-F5-mod/raw/refs/heads/main/F5_WolvenKit_v10.zip)

## 安装到游戏

1. 退出游戏。如果此前安装过旧版，请先备份下表列出的三个文件。使用 Vortex 管理旧版时，先在 Vortex 中停用旧版，避免重复部署。
2. 安装与当前游戏版本匹配的 [RED4ext](https://www.nexusmods.com/cyberpunk2077/mods/2380)、[ArchiveXL](https://www.nexusmods.com/cyberpunk2077/mods/4198) 和 [TweakXL](https://www.nexusmods.com/cyberpunk2077/mods/4197)。要通过经销商购车，还需安装 [Virtual Car Dealer](https://www.nexusmods.com/cyberpunk2077/mods/4454) 及其页面列出的前置组件。
3. 打开游戏根目录，即能同时看到 `archive`、`bin` 和 `r6` 的目录。Steam 用户可从游戏管理菜单选择“浏览本地文件”。
4. 解压安装包，把其中的 `archive` 和 `r6` 两个目录合并到游戏根目录。已克隆仓库的用户也可以直接复制 [packed](packed/) 下的这两个目录。两种方法任选其一。
5. 对照下表核对文件位置。不要把整个仓库或外层 `packed` 文件夹放进游戏目录。

| 相对游戏根目录的路径 | 用途 |
| --- | --- |
| `archive/pc/mod/f5.archive` | 模型、材质、动画和图标 |
| `archive/pc/mod/f5.archive.xl` | 中英文文本注册 |
| `r6/tweaks/hennessey_f5.yaml` | 车辆注册、经销商价格及动力参数 |

## 购车与验证

启动游戏并读档，在游戏内公寓电脑打开 Virtual Car Dealer，找到 Hennessey Venom F5 并购买。到室外可召唤车辆的道路上，长按默认键 **V**，选择 F5。

- **找不到经销商入口**。检查 Virtual Car Dealer 及其前置组件是否已加载。
- **经销商中没有 F5**。核对 YAML 路径，检查是否多套了一层目录。可在 TweakXL 日志中搜索 `hennessey_f5.yaml`。
- **车名异常或车身不可见**。检查两个归档文件是否齐全，确认文件名没有多出 `.txt` 后缀，并排查旧版残留。

V10 使用七个前进挡，发动机最大扭矩参数为 1500。按原版仪表曲线计算，七挡目标极速为 512 km/h（约 318 mph），游戏内极速实测为520km/h（哈哈这么巧的数字）。

### 轮圈与操控物理

每个轮圈由三段等距的红色灯弧组成。灯弧采用圆角端部，自发光强度为 4.05 EV。柔和光晕取决于游戏泛光、曝光和环境光照，也许更加适配夜之城的夜晚呢。

前轮横向和纵向摩擦倍率分别为 1.42 和 1.38，后轮为 1.48 和 1.42。后轮略高的横向抓地力用于减轻高速变线时的甩尾倾向。这组参数在所有车速下生效，游戏内实测可以有类似A9的抬轮效果？。

## 修改与重新部署

| 工程路径 | 内容 |
| --- | --- |
| [f5.cpmodproj](f5.cpmodproj) | 用 WolvenKit 打开的工程入口 |
| [assets](assets/) | 原始整车 GLB 和贴图 |
| [source/raw](source/raw/) | 拆分后的车身、车门、内饰、车轮等 GLB 和 PNG |
| [source/archive](source/archive/) | 游戏资源，包括网格、材质、骨架、动画和碰撞体 |
| [source/resources](source/resources/) | ArchiveXL 和 TweakXL 配置 |

**只改动力或价格**时，编辑 [hennessey_f5.yaml](source/resources/r6/tweaks/hennessey_f5.yaml)，将它同步到 `packed/r6/tweaks/` 和游戏的 `r6/tweaks/`，重启游戏。车辆记录为 `Vehicle.hennessey_f5`。

**修改模型或材质**时，用 WolvenKit 打开工程，将修改后的原始资源导入对应的游戏资源，再打包生成 `f5.archive`。按上表核对部署路径，确认配置文件也已同步。工程压缩包不含外部工具，原始整车素材在仓库的 `assets/` 目录。

## 卸载或回退

退出游戏，移除上表列出的三个 F5 文件，或恢复备份。使用 Vortex 安装的用户请通过 Vortex 卸载。保留其他 Mod 共用的前置组件。

## CET控制台命令
```lua
Game.GetVehicleSystem():EnablePlayerVehicle("Vehicle.hennessey_f5", true, false)
```
## 实机演示视频连接
- (https://www.bilibili.com/video/BV1wUUjzsEhd/?vd_source=745bdcf1b2ec7725e0c6f88e8801cf88)
