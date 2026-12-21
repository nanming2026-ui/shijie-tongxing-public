# 世界——与你同行的地方

Minecraft 1.21.1 ｜ NeoForge 21.1.268 ｜ **295 个模组** ｜ **正式版 2.1.3**

## 当前正式版：2.1.3（2026-12-21）
[→ 打开 Release v2.1.3](https://github.com/nanming2026-ui/shijie-tongxing-public/releases/tag/v2.1.3)

| 文件（Release 附件） | 说明 |
|---|---|
| `gt-hardcore-public-new-2.1.3.mrpack` | 公开版整合包，Modrinth 格式（推荐用 PCL2 / HMCL / Prism Launcher / Modrinth App 导入） |
| `gt-hardcore-public-new-2.1.3.zip` | 同内容的普通压缩包（解压到 `versions/` 下使用） |
| `gt-hardcore-lang-2.1.3.zip` | 语言包单独分发件（与包内同一份，已默认启用，一般不用手动装） |

[汉化包](https://github.com/nanming2026-ui/shijie-tongxing-public/releases/tag/%E6%B1%89%E5%8C%96)

**这一版改了什么**

- **修正两条索引哈希**：`forgified-fabric-api` 的 sha512 之前写错、`sodium 0.8.13` 缺 sha512。启动器报「下载的文件不是整合包要求的」多数就是 sha512 对不上，现在已与 Modrinth 官方一致。
- 全索引 272 条：263 条来自 Modrinth 的全部核对通过（版本、哈希、大小）；另外 9 条来自 CurseForge / FTB maven，地址全部可达。
- 承接 2.1.2：修好 Bobby / SSRD 两个失效的下载地址；承接 2.1.1：已移除 `fastasyncworldsave`，自动保存不再崩溃；承接 2.1.0 / 2.0.5 / 2.0.4：电网脚本默认关闭、玩家布娃娃关闭（生物与怪物保留）、死亡后用 Corpse 保留尸体与全部物品、独立 Power Grid 模组已移除。

**怎么装**

1. 安装 Java 21。
2. 用启动器（PCL2 / HMCL / Prism / Modrinth App）导入 `.mrpack`；或把 `.zip` 解压到 `versions/` 下。
3. 第一次进世界前给足内存（建议 8 GB 以上）；进世界需要几分钟，属正常现象。

---

# 旧·整合包
**`世界——与你同行的地方-5.0.2-beta.1`** ｜ Minecraft 1.21.1 ｜ NeoForge 21.1.268 ｜ **286 个模组** ｜ 内测版

| 文件 | 说明 |
|---|---|
| `世界——与你同行的地方-5.0.2-beta.1.mrpack` | Modrinth 格式（推荐用 Modrinth App / Prism / PCL 导入） |
| `世界——与你同行的地方-5.0.2-beta.1.zip` | 同内容的普通压缩包 |
| `汉化包` | 修复了部分不完全的汉化 |

---

## 5.0.2-beta.1: 内测2 —— 撤销有关于自制模组接管核能的一切有关选项

### 1.彻底清理有关于自制核能模组，并恢复接管前的所有模组

## 5.0.2-beta.1：内测 —— 加载器升 264、核能换 HBM、电网自建

上一版用自制模组接管核能，这一版**不再自己写模组**：铀矿、燃料棒、锅炉、汽轮机交给
`create: nuclear industry`，蒸汽动力交给 `Create: Steam Powered`，缺的互通用数据包补；
电压/电流这套电网系统则由一个只做电网的小模组补回来。
自制 `realistic_nuclear` 已撤出（jar 与两个数据包整体归档，随时可放回）。

### 零、加载器：NeoForge 21.1.256 → 21.1.268

这一版把加载器抬到了 **21.1.268**。起因是 NuclearCraft 要求 `[21.1.268,)`；后来核能换成 HBM
（只要 `[21.1.228,)`），加载器没有再降回去——264 已经实测通过，没必要为省一步回滚。

（NuclearCraft 从 1.3.8 到 1.3.13 全部要求 `[21.1.268,)`，这也是当时升级的直接原因；该模组现已撤出，见下。）

升级本身很轻：264 与 256 的 70 个 Maven 库完全重合，客户端补丁由 installer 现场生成，
没有重下游戏本体。升级后 282 个模组实机验证一遍（进世界成功、注册表/数据包/worldgen 零错误）；再装 NuclearCraft 验一轮、装 HBM 后再验一轮，均无注册表/数据包错误。

> 影响：玩家导入本包时，启动器会下载 21.1.268。老整合包（≤5.0.1）仍是 256，两者互不影响。
> 索引里的 `dependencies.neoforge` 已从 `21.1.0` 抬到 `21.1.268`。

### 一、本版新增的四个模组

| 模组 | 版本 | 许可 | 接手什么 |
|---|---|---|---|
| **Hbm's Nuclear Tech: Neo Edition** | 198A | GPL-3.0 / LGPL-3.0 | 本版核能主体：反应堆、燃料循环、辐射、同位素与工业链 |
| create: nuclear industry | 0.1.2 | ARR | 铀矿、铀燃料棒、硼控制棒、锅炉、蒸汽汽轮机、富集铀 |
| Create: Steam Powered | 3.2.1 | GPL-3.0 | 蒸汽引擎，把 Create 的动力链接进蒸汽 |
| **Power Grid（自建）** | 0.1.0 | — | 八档电压线缆、限流、线损、过载烧线、变压器、电池 |

四个都是本版新增的本地 jar，放在 `overrides/mods`，不进 Modrinth 索引。包内 NeoForge 21.1.268 满足全部下限（HBM 要 21.1.228 以上）。

### 一·五、核能：HBM NTM 接管

`hbmsntm-198A.jar`（12,822,772 B，5,084 条目，包 `com.hbm`，modId `hbmsntm`，GPL-3.0 / LGPL-3.0）
是 HBM's Nuclear Tech 的 1.21.1 NeoForge 移植版（作者 ohiomannnn，原版 HbmMods）。

| 项 | 值 |
|---|---|
| 版本 | 198A（2026-07-18），Modrinth `G5P2Y6la` |
| 依赖 | NeoForge `[21.1.228,)` + Minecraft `1.21.1`，无其它模组硬依赖 |
| 内容 | 5084 条目：反应堆与燃料循环、同位素与辐射、铀链与工业机器、配套矿物与材料 |
| 定位 | 五条核能线**各用各的**（HBM、Mekanism 裂变/聚变、Create: New Age、Powah、create: nuclear industry），材料通过 `nuclear_interop` 互通，玩家用哪套都行 |

**这一版撤掉了什么**

| 项 | 为什么撤 |
|---|---|
| NuclearCraft 1.3.13 + Nuclear Radiation 1.0.23 | 与 HBM 是两套完整核工业（各自燃料循环/辐射/堆型），同时留着配方与进度彼此重复 |
| 自研 `nuclear-island` 0.1.0 | 单方块点堆动力学核岛，功能被 HBM 的反应堆覆盖；保留只会多一套并行体系 |

三者的 jar 都归档在 `E:\gt-hardcore\_staging\removed-nuclearcraft-2026-11-28\`（实例与 `overrides/mods` 两份），要恢复直接放回即可。

**五条线各用各的，材料互通**

不再停用任何一家的核能配方（上一版的 `nuclear_swap` 已撤，归档在 `E:\gt-hardcore\_staging\removed-nuclear-swap-2026-12-06\`）。
HBM、Mekanism 裂变/聚变、Create: New Age、Powah、create: nuclear industry 谁都能造，用哪套随你。

新数据包 `nuclear_interop` 只做两件事，**一条配方都不改**：

| 内容 | 细节 |
|---|---|
| 5 个通用标签 | `c:ingots/{uranium,plutonium,polonium}`、`c:pellets/{plutonium,polonium}`——把 HBM 的铀锭 / 钚锭 / 钋锭登记进去，按标签找料的机器与配方都能吃到 |
| 6 条 1:1 转换 | HBM 铀锭 ↔ Mekanism 铀锭；HBM 钚锭 ↔ Mekanism 钚丸；HBM 钋锭 ↔ Mekanism 钋丸（各双向一条，工作台即可） |

于是核弹照旧能造（`mnwe` 要的钚丸 / 钋丸，Mekanism 自己产，或拿 HBM 的锭换），HBM 的机器也能用 Mekanism 的铀。


> 代价：HBM 资源量很大（12.8 MB、5,084 条目），进世界前的资源重载与配方阶段明显变长。
> 实测时间线：17:27:11 起 java → 17:35:03 加载完配方 → 17:35:26 开始「准备生成区域」→ 随即进世界，
> 即**约 8 分钟进世界**。
> 这是 HBM 本体 + 285 个模组叠加的结果，不是崩溃；日志里没有任何 HBM 相关的注册表或数据包错误。

### 二、电网：不再自建，各模组的线缆各用各的

这一版**取消了自建电网模组**（`power-grid` 已从包里移除），也**取消了 Powah 线缆的禁用**。
现在电力的线缆就三套，各管各的，互不干扰：

| 来源 | 状态 | 走什么 |
|---|---|---|
| Mekanism 通用线缆 | ✅ 保留 | FE，8 档等级，无损耗 |
| Powah 线缆 | ✅ 恢复 | FE，七档等级（之前禁过，现已恢复合成） |
| 格雷电缆 | ⚠️ 保留 | GT 自己的 EU 电网；不用数据包改动 |

> 也就是说：**本包不再提供电压/电流限制、线损、过载烧线这套系统**。如果以后要把它加回来，
> 得另找现成模组或重新做自研模组（源码还在 `E:\ai缓存\deepseek\power-grid`，未删）。


### 四、撤掉的

| 项 | 原因 |
|---|---|
| 自制 `realistic_nuclear` + 旧数据包 `rn_compat` | 改为用现成模组；铀矿互通并入 `power_grid` |
| 自建 `power-grid-0.1.0.jar`（八档电压线缆/限流/线损） | 取消自建电网；源码保留在 `E:\ai缓存\deepseek\power-grid`，未删 |
| Create: Turbines | 自带方块 `pearlescent_dew` 的 blockstate 缺模型（三到七级全缺，进游戏显示不出来），且汽轮机功能与 create: nuclear industry 重复 |
| Grid Engineering | 见下 |

**为什么 Grid Engineering 撤了**

1. 它的电线是「相邻面一格放一个、相邻自动连成一条」，不是两点拉线——这种形态不好用。
2. **它的机器没有合成配方**：整包 195 条配方全是线材与线材尺寸转换，激光发射/接收器、纠缠链路、
   电网控制器、电表一条配方都没有 → 宣传的无线输电在生存里拿不到。
3. 结果它对生存只剩「一格一个的线材 + 线剪」，于是整体撤出。

### 五、新增数据包

| 包 | 内容 |
|---|---|
| `power_grid` | 蒸汽 `c:fluid/steam` 把 Mekanism、Create: Steam Powered、create: nuclear industry 三家合并（另挂 `gtceu:steam` 可选）；铀矿 `c:block/ores/uranium`、`c:item/ores/uranium`、`c:item/raw_materials/uranium` 让 Mekanism 与 create: nuclear industry 的铀互相可见。不改世界生成、不改掉落 |
| `nuclear_interop` | 一条配方不改：5 个通用材料标签 + 6 条 1:1 转换（HBM 锭 ↔ Mekanism 锭/丸），五条核能线各用各的、材料互通 |

### 六、JEI 里不再出现的东西（54 个）

HBM 有一批**连名字都没有**的注册物：语言文件里查不到、生存拿不到、模型却做着。它们堆在 JEI 里只会把搜索搅乱，
所以从这一版起，**这 54 个在 JEI 里不再显示**：

| 来源 | 数量 | 是什么 |
|---|---|---|
| HBM（`hbmsntm`） | 48 | 拍立得、工具箱、外壳、帽子、大豆导弹、装饰小件等无名字的注册物 |
| 原版 | 6 | 草方块、矮草丛、高草丛、蕨、大型蕨、枯灌木 |

**怎么实现的**：写 JEI 自带的隐藏名单 `config/jei/blacklist.json`（数组首项 `{"version":2}`，之后每项
`{"hide_mode":"SINGLE","ingredient":{"type":"item_stack","ingredient":{"id":"<物品id>"}}}`），JEI 启动时自动读入并过滤。
**这些物品本身还在**——能捡、能放、能合成，配方页里该出现的照常出现，只是不在 JEI 的搜索与列表里。

有一条自动安全网：凡是出现在 HBM 配方、战利品表、世界生成 JSON 里的 id 一律不隐藏（这次因此剔掉了 21 个，
包括各种矿方块变体、铝土/赤铁/石灰岩等矿石原料、雷达机、铁丝网、玩偶）。要加要减，改这一个文件即可。

> 想恢复：删掉 `config/jei/` 下的 `blacklist.json`，或在 JEI 编辑模式里手动取消隐藏。

### 六·六、汉化：新模组补 721 键

HBM 与 create: nuclear industry 只带英文语言文件（HBM 1,228 键、nuclear industry 47 键），进游戏这两块全是英文。本版补齐：

| 项 | 值 |
|---|---|
| 补的键 | **721 个**（HBM 587 个物品/方块/机器名 + nuclear industry 47 个 + TAN/Create Addon 等） |
| 语言包 | 24,380 → **25,101 键**，327 KB → **334 KB** |
| 做法 | 词表直译（形态：锭/粒/粉/板/棒/丸/电池/外壳…；材料：钚/钋/铀/钍/施拉比迪姆…；修饰：乏/贫化/浓缩/熔融…）；HBM 的 94 条长描述（`.desc` 警告文字）保留英文 |
| 生效方式 | 键写进 `assets/minecraft/lang/zh_cn.json`——Minecraft 的语言表全局合并，模组键放这里同样生效 |


### 六·七、渲染档位：Sodium 加速 + 光影可换

包内已带 **Sodium 0.8.13**（渲染加速）与 **Iris 1.8.14-beta.1**（光影加载器），以及 12 个现成光影包：

| 光影 | 定位 |
|---|---|
| Complementary Reimagined r5.9.3 | 平衡档默认，画面与帧数最均衡 |
| Complementary Unbound r5.9.3 | 画质档默认，细节更多 |
| BSL v10.1.8 / Kappa v5.3 / Solas V3.8 | 偏写实与氛围 |
| Photon v1.3b / Noble v1.9.9 | 高画质、吃性能 |
| MakeUp-UltraFast 9.5g / Shrimple v0.12 / superDuperVanilla | 极速档，低配或录屏用 |
| Bliss v2.1.2 / rethinking-voxels r0.1-beta9 | 风格化 |

**一键切换档位**（在电脑上跑一次即可，会同时改客户端配置与出货源，重装包后也保持）：

```
node E:\gt-hardcore\tools\render-profile.mjs perf       # 性能：关光影、视野 8、关实体阴影与云、解锁帧率
node E:\gt-hardcore\tools\render-profile.mjs balanced   # 平衡：开光影（Complementary Reimagined）、视野 12（默认）
node E:\gt-hardcore\tools\render-profile.mjs quality    # 画质：Complementary Unbound、视野 16、阴影距离 48
node E:\gt-hardcore\tools\render-profile.mjs off        # 关光影但保留高视野（看清地形时用）
```

三个文件会被同时改写：`options.txt`（视野/实体距离/云/阴影）、`config/iris.properties`（光影开关与选中包）、`config/sodium-options.json`（区块构建线程数按 CPU 自动取值）。

**和物理化模组的关系**：飞艇与列车（Create Aeronautics / Wind Tunnel / Sable）的实体渲染比原版重，
如果开光影后帧数掉得厉害，先切 `perf` 档；若只想要光影又嫌视野太大，用 `off` 档。光影与物理渲染同时开不会崩，只是更吃显卡。

### 六·八、流体物理与生存需求（Flowing Fluids + 意志坚定）

**流体开始有体积与流动**：水、岩浆、原油、蒸汽不再是一格满仓，而是按高度逐格流动、会蒸发、会渗进混凝土。水车不再强制要求流水或河流——泡在任意流体里就能转。

| 组件 | 版本 | 作用 |
|---|---|---|
| Flowing Fluids | 1.0.8（`flowing_fluids-1.0.8-1.21-neoforge.jar`） | 有限流体物理：液面向外扩散、蒸发、降水回填、岩浆冷却 |
| 意志坚定 Tough As Nails | 10.1.0.13（原本就在包里） | 温度与水分：过热/失温、口渴、水壶、集雨器、净水器 |
| TAN Create Addon | 0.0.5（`tanca-0.0.5.jar`） | 把 Create 的产线接进生存需求：苹果汁、仙人掌汁、西瓜汁、紫颂果汁等 |
| 群系温度数据包 | `tan_climate`（自建） | 把包里 159 个群系按实测温度分成五档 |

**配置（`config/flowing_fluids.json`，随包出货）**

| 键 | 值 | 说明 |
|---|---|---|
| `create_waterWheelMode` | `REQUIRE_FLUID` | 任意流体都能驱动水车（原来是「必须流水或河流」） |
| `fluidBlacklist` | 6 项 | 格雷的丁烷/丙烷，加三家蒸汽；**水和岩浆故意不加** |
| 其余键 | 默认 | 流动距离 4 格、岩浆 2 格、下界岩浆 4 格、蒸发与降水回填全开 |

> 黑名单的限制：Flowing Fluids 只认精确流体 id，不支持标签或通配；而格雷有几百种熔融金属与酸碱是运行时动态注册的，
> 数据包里没有清单，所以做不到「一次禁掉格雷全部熔融金属」，只能按需点名。当前只列了能枚举的几种。

**群系温度：按实测温度分五档，不靠名字猜**

脚本读每个群系的 `temperature` 字段分档（<0.05 极寒 / <0.35 寒冷 / <0.95 温和 / <1.55 温暖 / ≥1.55 炎热），
覆盖 Terralith 95 个 + 原版 64 个 = **159 个群系**：

| 档位 | 群系数 | 代表 |
|---|---|---|
| 极寒 `icy_biomes` | 16 | `terralith:alpha_islands_winter`、`frozen_cliffs`、`glacial_chasm` |
| 寒冷 `cold_biomes` | 27 | 雪原、针叶林、`snowy_badlands`（名字带雪但实际归寒冷档） |
| 温和 `neutral_biomes` | 68 | 平原、森林、大部分 terralith 常规群系 |
| 温暖 `warm_biomes` | 24 | 沙漠、稀树草原、`lush_desert` |
| 炎热 `hot_biomes` | 24 | `ancient_sands`、`desert_canyon`、`bryce_canyon` |

**汉化：再补 106 键**

| 模组 | 中文覆盖率 |
|---|---|
| create: nuclear industry | **47 / 47** |
| 意志坚定 | **89 / 89** |
| TAN Create Addon | **39 / 39** |
| HBM | 736 / 1,134（其余是 94 条长描述与流体/容器调试名，保留英文） |

语言包 **25,140 → 25,238 键**、336 KB。

**没做到的**

| 项 | 情况 |
|---|---|
| Gasworks（13 种地下气体） | Modrinth 上 1.21.1 无版本，找不到来源 |
| Fluid Compat | 同上，无结果 |
| TANF（水壶流体能力） | 同上，无结果 |
| KubeJS 脚本（格雷热量→体温） | 包里没装 KubeJS，脚本无处运行 |

### 七、关于启动慢

进世界前的加载时间主要花在 **JEI 与 EMI 的配方索引**上，不是新模组的问题。实测新模组注册、自建模组注册与两个数据包加载均无报错。HBM 版从点启动到出现世界约 8 分钟，
验证窗口给到 20 分钟才稳（给 12 分钟以下会误判「没进世界」）。

> **启动看起来卡死不动？先按这三步判活，别急着认定是整合包问题。**
>
> 1. **看进程**：任务管理器里 `java.exe` 是否 `Responding`、内存是否稳定、线程数是否上百——是的话它多半还在加载，不是死锁。
> 2. **看网络**：日志停在 `NeoForge Version Check` / `[某模组] Starting` 这一类行时，是启动器在联网查更新，网络差会卡十几分钟。
> 3. **看同时开了几个**：两个 280+ 模组的实例各吃 12–22 GB，同开会让两边都从 8 分钟拖到 20 分钟以上，且卡点每次不同。
>
> 如果以上都不成立、进程真的不动了、且用 PCL 启动时弹出
> `Error at hooking API "NtProtectVirtualMemory"`，那才是 HIPS 类安全软件（火绒、360、电脑管家等）
> 抢钩 Java 内存 API 的典型症状。处理：把 `F:\PCL ll`、`F:\Java21`、`.minecraft`
> 目录加进安全软件「信任区」，或临时退出安全软件再启动。
> 参考数据：本机 64 GB / Xeon 12 核 / RX590 4 GB，未做额外优化，进世界约 8 分钟（双实例同时开会明显更慢）。

### 六·五、修掉单人模式「连接已丢失」

内测版进世界后会突然被踢回标题画面，弹窗原文：

```
连接已丢失
Internal Exception: io.netty.handler.codec.EncoderException:
Failed to encode packet 'clientbound/minecraft:custom_payload'
```

**根因**（日志原文，不是猜的）：

```
Error sending packet clientbound/minecraft:custom_payload
Caused by: java.lang.RuntimeException: Failed encoding custom payload
           do_a_barrel_roll:config_sync: java.lang.UnsupportedOperationException
Caused by: java.lang.UnsupportedOperationException
  at org.sinytra.fabric.networking_api.NeoNetworkRegistrar.lambda$static$0(NeoNetworkRegistrar.java:28)
```

翻滚模组（Do a Barrel Roll）进世界时要同步一次服务端配置，这个包走的是
Sinytra 的 Fabric API 兼容层，而旧版兼容层在「编码自定义包」这一步直接抛
「不支持的操作」——服务端发一次，连接就断。单人游戏用的是同一套网络栈，所以单人也会断。

**为什么不能改配置**：模组的服务端配置只有四个字段（允许推进 / 强制启用 / 强制安装 / 安装超时 / 动能伤害），
没有「不同步配置」的开关；模组本体 3.7.3 也已经是 1.21.1 分支最新版。

**修法**：把兼容层从 `forgified-fabric-api 0.116.15+2.3.5` 升到
`0.116.15+2.3.6+1.21.1`（5,612,888 字节，sha1 `1fe1ca9f…`），索引同步更新，条目数不变（269）。

**验证**：20 分钟实机 + 进世界后停留 5 分钟——`config_sync`、`UnsupportedOperationException`、
`Failed to encode` 在日志里**全部归零**，翻滚模组保留，配方 60,556 条 / 进度 15,319 条正常。

### 七、验证数据

- 进世界正常，四项硬检查（Unbound values / worldgen / 注册表 / 数据包）全无
- `Loaded 60605 recipes` / `15319 advancements`（核能配方全部恢复，比停用版多回 30 条）
- 日志 ERROR 全是既有噪音（quadhotbar 的 mixin 告警、旧贴图、拉取披风失败、旧战利品表等），本版模组与数据包相关 0 条
- 公开 **167.92 MB / 1774 条目**，友人 **187.21 MB / 1793 条目**（比上一版多 3 个本地 jar + 若干配置项：LowDragLib2 升级为随包分发、新增航空学兼容层与风洞）
- 出货前终检 40 项：FAIL 0（详见交接文档）

**2026-11-28 17:27–17:38 实测（HBM 版、285 模组、NeoForge 21.1.268）**：
已进入世界 ✓，四项硬检查全「无」，`Loaded 60605 recipes` / `15319 advancements`；
时间线 17:27:11 起 java → 17:35:03 配方加载完 → 17:35:26 开始「准备生成区域」→ 随即进世界，
**全程约 8 分钟**。

> 规格书里「铁外壳 / 导电介质 / 超导导线」三条保底配方没有落脚点——现成模组里没有这三个物品，所以没有实现（属于"多的再不做"）。
> 自建模组目前只验证到"能进世界、方块与配方注册成功"；放线通电、过载烧线的实测还没做。

### 六·九、性能与光影：按包配置，不动观感

这一节的原则只有一条：**不降可视范围、不降画质、不改游戏体验**。所以能动的只有两类——本来就已经全开的性能模组，以及每个光影包各自的参数。

**性能模组层（已全开，无需设置）**：Sodium、Lithium、C2ME、FerriteCore、ModernFix、BadOptimizations、Saturn、EntityCulling、ImmediatelyFast、Clumps、FastSuite、Dynamic FPS。实体剔除、方块实体剔除、粒子管理、内存分配、HUD 批量渲染、区块构建延迟提交这些默认就是开的，没有「再开一点」的余地。

**没做的优化（会动观感，已放弃）**：

| 手段 | 为什么不做 |
| --- | --- |
| 降渲染距离 | 你明确要求可视范围不能变 |
| 降模拟距离 12→8 | 远处机器/红石/生物不跑，游戏体验直接变 |
| 树叶/天气质量降档 | 画面能看出来 |
| 关光影 | 你要光影 |
| 远景 LOD（Distant Horizons） | 装过一次，与 Sable/火绒叠加时反复卡在启动阶段，已移出 mods 目录 |

**JVM**：保持 `-Xmx29G -Xms4G`，不加实验性 GC 参数。之前试过 G1 一堆百分比调参，其中 `G1NewSizePercent` / `G1MaxNewSizePercent` 属于实验性参数，不加解锁开关会导致 **Java 直接拒绝启动并退出**（日志一行都不写，看起来像「卡住」），这类坑不值得为几个百分点去踩。

**光影**：见下一节，12 个包逐个配。

**启动慢的真相**：本包 600+ 个配方提供者，JEI/EMI 建立索引本身就要几分钟；实测从点启动到进世界约 6～8 分钟属于正常。另外若同时开着第二个 Minecraft 实例，内存会被挤爆，表现为启动无响应——**一次只开一个实例**。

**外部干扰**：火绒安全软件（Huorong Sysdiag 6.0）的 HIPS 会 hook 游戏进程，曾导致 `Error at hooking API "NtProtectVirtualMemory"` 弹框。**遇到启动卡死或该弹框，先退出火绒再启动**。

### 六·十、光影包逐个最优配置

包里 14 个光影包，参数名各不相同（BSL 用 `shadowMapResolution`、Complementary 用 `SHADOW_QUALITY`、Noble 用 `SHADOWS`），
统一套一套参数只会让某些包过载、某些包浪费。做法是读每个包自己的 `shaders.properties`，取它定义的 **MEDIUM 档**原样写进 `shaderpacks/<包名>.zip.txt`。

| 光影包 | 写入档位 | 参数数 | 说明 |
| --- | --- | --- | --- |
| Complementary Reimagined r5.9.3 | MEDIUM | 14 | 阴影 2 级、阴影距离 128、云 2 级、SSAO 2 级 |
| Complementary Unbound r5.9.3 | MEDIUM | 14 | 同上，Unbound 云端参数另有一组 |
| MakeUp-UltraFast 9.5g | MEDIUM | 21 | 最省的一套，适合日常 |
| Noble v1.9.9 | MEDIUM | 26 | 阴影贴图 3072、阴影采样 8 |
| rethinking-voxels r0.1-beta9 | MEDIUM | 17 | 体素光照体系，参数最多 |
| BSL v10.1.8 | MEDIUM | 2 | 阴影贴图 1536、阴影距离 192 |
| Kappa v5.3 | MEDIUM | 1 | 自带档位 |
| photon v1.3b | MEDIUM | 2 | 自带档位 |
| Solas Shader V3.8 | MEDIUM | 2 | 自带档位 |
| superDuperVanilla | MEDIUM | 0 | 该包 profile 不带参数，保持默认 |
| Bliss v2.1.2 | 跳过 | — | 只有 tonemap 切换档，没有质量档 |
| Shrimple v0.12 | 跳过 | — | 档位是 VANILLA/SHADOWS/LIGHTS/RTX，属于模式而非质量 |

配套改了两处全局项：

- `config/iris.properties` 的 `maxShadowRenderDistance` 由 32 改成 **128**。原来 32 会把上面各包设的 128~192 阴影距离全部截断，等于白配。
- 每个 `shaderpacks/<包名>.zip.txt` 同时写了 `profile=<档位名>`，进游戏后光影设置页里显示的档位与之一致。

换包不用手动改任何东西：光影菜单里选中哪个包，就自动读它自己的那份设置。原始设置备份在 `E:\gt-hardcore\_backup-shaders-2026-12-13`。

## 5.0.1：转正 —— 带回 JEI、汉化单文件化 + 精修 10,792 条、出包前 34 项终检

beta.12 之后这一版是**转正版**，改动集中在「让出货包和实机跑过的那个实例一模一样」：不再有新玩法，全是把测试期攒下的偏差抹平。

### 一、模组：JEI 回来，Connected Glass 拿掉

| 项 | beta.12 | 5.0.1 |
|---|---|---|
| 索引条目 | 269 | 268（LowDragLib2 改走 overrides） |
| `overrides/mods` | 10 | 10 |
| 合计模组 | 279 | 279 |

- **+ JEI** `jei-1.21.1-neoforge-19.64.0.455`：EMI 仍然保留、自制的 `gthardcore_emibridge` 照旧把 Create 的 1502 条配方喂给 EMI。两者并存不冲突，JEI 主要负责它自己擅长的按类别翻配方。
- **− Connected Glass** `connectedglass-1.1.14-neoforge-mc1.21`：与新版资源包重复，去掉后 `NewGlowingOres` 依旧可用。

### 二、语言包：从目录改成单文件，并且**随包内置、默认启用**

自建语言包不再以 `resourcepacks/gt-hardcore-lang/` 目录形式出货（那种写法在部分启动器里要手动拖动才能生效），改成单个 zip：

```
overrides/resourcepacks/全包汉化 - 2026-10-27 .zip
```

`pack_format 34`，**24,380 键 / 225 个命名空间**，内容与 beta.12 的目录版一致，只是换了载体。`options.txt` 的 `resourcePacks` 列表已把它排在最后（Minecraft 里越靠后优先级越高），**玩家导入即生效，不需要手动去资源包界面拖**。

这一条很关键，踩过坑：模组 jar 自带的 `zh_cn` 属于 `mod_resources`，优先级高于普通资源包。汉化包若排在它下面，Northstar 这类「自带中文里夹着英文」的模组会把中文盖回英文 —— 5.0.1 之前北星思索显示英文、物品名显示 `Rocket Thruster`，就是优先级排错了。现在内置包在列表末尾，压在所有模组资源之上，不用玩家操心。

桌面上另外单独放了一份 `世界——与你同行的地方-汉化包-5.0.1.zip`（327 KB，SHA1 与包内那份逐字节相同 `a36a638b801ff7ee…`），是给老玩家单独更新汉化用的——不必为一次译文修正重下 147 MB 的整合包。**它和包内那份是同一份文件，不需要额外安装。**

顺带把三份公开资源包更新到实例里的版本：`Minecraft-Mod-Language-Modpack-Converted-1.21.1.zip`（5.20 MB）、`MCsans+_v4.2.zip`（20.09 MB）、`Emoji+_v2.2.zip`（4.55 MB），旧版 `MCsans+_3-0`、`Emoji+_v2.0` 已从构树删除。

### 二·四、资源包授权审查：撤掉两个「保留所有权利」的包

按「作者标明不许无授权分发的一律不进公开包」这条口径，把包里每个资源包都回到源头核了一遍（作者在 Modrinth / CurseForge / GitHub 上的原始声明，不是听人说）：

| 资源包 | 授权来源 | 结论 |
|---|---|---|
| `Dramatic Skys Demo` | Modrinth：保留所有权利 | **已撤出**（归档在 `_removed-resourcepacks`） |
| `LowOnFire` | Modrinth：保留所有权利 | **已撤出** |
| `FreshAnimations` | 作者条款原文「you MAY include this resource pack in your mod pack or server」 | 保留 |
| `CozyUI+`（两份） | GitHub 与 Modrinth 均为 GPL-3.0 | 保留 |
| `Emoji+` / `MCsans+` | MIT（包内 LICENSE + 作者仓库） | 保留 |
| `Better-Leaves` / `Fast Better Grass` | MIT | 保留 |
| `Default Dark Mode` / `NewGlowingOres` / CFPA 汉化 / Quark Programmer Art | CC BY-NC-SA（免费整合包可用） | 保留 |
| `全包汉化` / `gt-hardcore-title` / `gt-hardcore-curio` | 自制 | 保留 |

撤掉这两个包后公开版瘦 13.3 MB，画面无变化（这两个包本来就没在默认启用列表里）。终检脚本里加了这一条红线检查，以后再往资源包目录里放「保留所有权利」的东西会直接报 FAIL。

### 二·五、汉译精修：重写 10,792 条

这一版不只换载体，还把过去机翻感重、语序乱的译文整体重写了一遍（原则：**是那个东西就行**，不逐字抠英文语序，拗口和重复组合优先改成读得懂的写法）：

| 命名空间 | 条数 | 典型问题 → 处理 |
|---|---|---|
| `chipped` | 6,070 | 「石裂纹平滑凌乱砖块」→ 按中文语序整体重建（609 词词表） |
| `productivetrees` | 3,297 | 按模组自带 162 个拉丁学名重定树种名：Lime→青柠、Black Cherry→黑樱桃、Star Anise→八角 |
| `rechiseled` | 666 | 「金合欢木木板」→ 金合欢木板；「暗色橡」→ 深色橡木 |
| `mcwroofs` | 436 | 「金合欢木顶木板屋顶」→ 金合欢木板顶瓦 |
| `mcwwindows` | 118 | 「玻璃玻璃板」→ 玻璃板；木种去重、颜色补「色」 |
| `mcwpaths` | 79 | 「石苔」→ 苔石；「地板水晶」→ 水晶地面；「流动砖砌」→ 顺砌 |
| `dndecor` | 81 | Sheet Metal 丢了「金属」→ 金属板；石头砖块 → 石砖 |
| `twigs` | 38 | 「铜涂蜡风化柱」→ 涂蜡风化铜柱；「紫水晶切制」→ 切制紫水晶 |
| 叠词 | 59 | 「砖块砖块」→ 砖块 |
| 句子 | 7 | 「关于认领，你已不再扮演任何玩家」→ 你已不再冒充任何玩家进行认领操作 |

另外补上 Northstar（北极星）思索场景里模组自己没翻的 19 条（内燃机 / 氧气加注机 / 火箭）。全包复检：**2,241 个 ponder 键，最终生效值仍无中文的只剩 4 条**（`12 RPM` / `16 RPM` / `32 RPM` / `8 RPM`，本就该保留数值）。

还修了一个真问题：游戏实例里那份语言包长期是 beta.8 时期的旧版（20,535 键），beta.9～12 新增的 3,800 多条从没进过游戏——这也是「明明说全译了，进游戏还有英文」的直接原因。现在实例与出货包统一到 24,380 键。

### 三、数据包：三处偏差抹平

| 文件 | 问题 | 处理 |
|---|---|---|
| `fuel_interop/.../ethanol_bucket_from_sugar.json`、`..._cane.json` | 构树有、实例缺 | 补进实例，两边一致 |
| `ore_gt_integration/.../osmium_rare.json`（configured + placed） | 构树 size 3 / chance 10，实例 size 12 / chance 25 | 以实例实测值为准统一 |
| `global_packs/required_data/auto_pregenerate` | 出货版是启用状态 | 改名 `auto_pregenerate_disabled`，与实例一致 |

第三条是性能相关的：`auto_pregenerate` 那个包会调用 Chunky 按半径 750 预生成，玩家一进新世界磁盘活动时间就长期 100%、传输峰值只有 60 MB/s。停用后回落到自动存档量级（实测进世界后 java 写入平均 0.06 MB/s、峰值 0.94 MB/s）。

### 四、出包前终检：脚本化，37 项

过去每次出包靠人肉核对，这版把它写成一条命令：

```
node E:\gt-hardcore\tools\preflight-1211.mjs
```

覆盖九类：版本一致性（索引版本号 / 实例后缀 / 两个构建根 index 哈希）、模组对账（索引 + 本地 = 实例，无游离 jar、无重名）、数据包构树↔实例逐文件哈希、`asteroid_belt` 引用闭环（维度 → 维度类型 → 生物群系 → 标签 → 6 条矿脉的 `dimension_filter`/`layer`/`biomes`）、`no_end` 要塞清除、乙醇兜底配方、红线模组与资源包授权、构树卫生（`.ysm` 必须 0）、桌面出货状态与启动器指向（含 `D:\mc231` 联接目标与启动脚本版本）。

出货那一类同时覆盖**公开版与友人版两个包**：读包内中央目录逐条核对（条目数、反斜杠路径、非 ASCII 名是否都置了 UTF-8 标志位、`.ysm` 必须 0、资源包 zip 数量下限），并确认友人版带齐 19 个外观模块、公开版没混进只在友人版分发的材质包。

退出码 0 = 无 FAIL，1 = 有 FAIL。本次出包前跑分：**FAIL 0 / WARN 3 / 37 项**，三条 WARN 是 JEI、QuadHotbar（都需人工拍板保留与否），以及 `_legacy-kubejs-inactive`（出包已排除，不进包）。

### 五、验证

- 数据包：构树 19 包与实例 19 包**逐文件哈希完全一致**
- 索引：269 条 path 无重复、全为正斜杠，两个构建根 sha1 一致
- 红线：`.ysm` 0 个、Ad Astra / flexhud / ExtendedHotbar 均不在出货内容里、12 个资源包无一为「保留所有权利」
- 语言包：`pack_format 34`、24,380 键、225 命名空间，zip 结构完整
- 启动器：`D:\mc231` 已重指到 `世界·与你同行的地方-5.0.1`，`_launch-base-5.0.1.bat` 已生成（此前最新只到 beta.12，双击会拉到旧实例）
- 公开版：**147.88 MB / 1739 条目**，反斜杠路径 0、非 ASCII 名 4（3 个中文名 jar + 语言包 zip，全部带 UTF-8 标志位）、stage 文件全数入包
- 友人版：**167.17 MB / 1758 条目**，额外 19 个订阅材质包（27.92 MB），非 ASCII 名 23 全部带 UTF-8 标志位

### 六、两个包的分发口径

| | 公开版 `gt-hardcore\` | 友人版 `gt-hardcore-友人\` |
|---|---|---|
| 包体 | 147.88 MB | 167.17 MB |
| 条目 | 1739 | 1758 |
| 索引 | 269 条，相同 | 269 条，相同 |
| 资源包 | `resourcepacks` 目录 14 项（12 个 zip + 2 个自制包目录），`options.txt` 启用 6 项 | 同 14 项 + 零雾构想外观模块 19 项，启用 22 项（16 项启用、3 项互斥变体随包关闭） |
| `options.txt` | `overrides/options.txt` | `options-friends.txt`（由 `make-friends-options.mjs` 生成，汉化包排最后=最高优先级） |

公开包的资源包限于**作者明确允许随整合包分发**的：MIT / GPL / CC 系列，以及条款里写明可以「include in your mod pack」的；「保留所有权利」的一律不进（本版撤出两个）。友人版额外的 19 个外观模块是订阅内容，只在友人版里。

---

## 5.0.0-beta.12：全包汉化 —— 一个键都不留

这一版只做一件事：**把整个整合包剩下的英文全部译成中文**，包括沉思（Ponder）教程、
配置界面的每一行 tooltip、任务与成就、死亡讯息、字幕、JEI/EMI 分类名、模组自己的说明书。

自建语言包从 **20,544 键** 涨到 **24,380 键**（本版新增约 3,800 键），覆盖 225 个命名空间、
75,518 条英文文本。按「有效中文 = 自建语言包 > 模组自带 zh_cn」的口径统计：**未译 0 条**。

### 一、本版翻掉的重点

| 内容 | 数量 | 说明 |
|---|---|---|
| Create: Deep Seas（深海） | 472 | 帆船/潜艇/深渊三个模块，含全部沉思教程与画面设置 |
| chipped（凿子装饰方块） | 563 | Duh / Loded / Pegged / Raster 等整套变体命名 |
| Macaw's Windows / Roofs / Paths | 632 | 材质 × 形态的完整组合 |
| Open Parties and Claims | 263 | 队伍、认领、保护区提示与配置 |
| XNet | 184 | 通道、逻辑门、过滤与连接器界面 |
| Traveler's Titles | 161 | 维度与群系标题（含 35 个中文天体名） |
| Productive Trees | 149 | 树种 × 部件（159 个拉丁学名保留原文） |
| Twigs / Connected Glass | 221 | 装饰方块全系列 |
| QuadHotbar | 130 | 用户指定保留的 HUD，这次连按键名一起译了 |
| Enhanced Celestials 2 / FTB Teams / Leaderboards | 275 | 月相事件、队伍、排行榜 |
| 其余 30 多个模组 | 约 700 | RFTools、Tough As Nails、JourneyMap、Dynamic Surroundings、Storage Drawers、Terralith、Ragdoll 系列…… |

### 二、顺手修掉的两个崩溃隐患

扫占位符时发现 `ftbchunks` 自带中文里有两处参数类型错位：

```
en: Set Extra chunks claimed to %d for %s
zh: 已将 %s 的额外认领区块数设为 %d   ← %s 先取到数字、%d 取到玩家名
```

这种写法只要真正执行到那条命令就会抛 `IllegalFormatConversionException`。
本版改成位置参数 `已将 %2$s 的额外认领区块数设为 %1$d`，并新增了一道校验：
**自建语言包 24,380 键里，中英文的格式化占位符必须逐参数一致**，现为 0 处不符。

### 三、保留原文的 996 键（不是漏译）

| 类别 | 数量 | 例子 |
|---|---|---|
| 拉丁学名 | 159 | `Alnus glutinosa`、`Pueraria montana` |
| 十六进制颜色值 | 66 | `#750909` |
| 画师署名 | 28 | `Kekie6`、`five` |
| 物理符号与单位 | 67 | `Ω`、`kFE/t`、`kWh`、`μF` |
| 真实枪械型号 | 61 | `M1911A1`、`AK-47`、`.50 BMG` |
| 品牌名与格式模板 | 615 | `Minecraft`、`Ctrl + %s`、`%s mB`、`yyyy/MM/dd HH:mm:ss` |

清单在 `_lang-intentional.json`，随时可以逐条复核。

### 四、验证

- 实机：进入世界 ✓，`Time elapsed: 9.6 s`，无崩溃报告
- `Unbound values` / worldgen 解析失败 / 注册表加载错误 / 数据包加载失败 → 全「无」
- 占位符一致性校验：24,380 键 → **0 处不一致**
- 语言包 JSON 结构：24,380 键，全部为字符串，无 `undefined` / `NaN` 污染

### 五、清单变化

| 项 | beta.11 | 5.0.0-beta.12 |
|---|---|---|
| 索引条目 | 269 | 268（LowDragLib2 改走 overrides） |
| `overrides/mods` | 10 | 10 |
| 合计模组 | 279 | 279 |
| 语言包键数 | 20,544 | **24,380** |

---


## 5.0.0-beta.11：加入 Create: Simurail（模拟铁道）+ Create: Electro Energetics（电力）

**Create: Simurail 0.1.0**（`simurail`）是机械动力 + Sable 的实验性列车模组，
提供硬耦合车钩、真实转向架、列车物理。它不在 Modrinth / CurseForge，作者只给源码，
这一版是用 **GitHub Actions 编译产物** 装进来的。
同时按「联动要装齐」的口径补了 **Create: Electro Energetics 1.1.4**（电力线与电动列车）。

### 一、依赖链

| 模组 | 作用 | 状态 |
|---|---|---|
| Create 6.0.10 | 本体 | 已有 |
| Sable 2.0.6 | 物理子级 | 已有 |
| Create Aeronautics 1.3.2 | 航空学 | 已有 |
| Simulated 1.3.x | Sable 配套 | 已有 |
| Copycats+ 3.0.9 | 伪装方块 | 已有 |
| Railway（Steam 'n' Rails） | 铁路 | 已有 |
| **Electro Energetics 1.1.4** | 电力线 / 电动列车 | **本版新增** |

### 二、已知瑕疵（不影响运行）

日志里有若干 `simurail:blockstates/copycat_panel_gangway_frame.json` 的模型警告：

```
Unknown value: dr for blockstate property: shape
[可用值: D, U, L, R, DL, RD, LU, UR, DRA, DLA, URA, ULA]
```

原因是 Simurail 的模型文件用了小写 `shape=dr/ru/ld`，而 Copycats+ 的属性枚举是大写。
这是 **Simurail 自身的模型与 Copycats+ 版本错位**（作者尚未修），只影响该方块少数朝向的模型，
不会崩、不影响配方与玩法。等作者更新或 Copycats+ 对齐即可。

### 三、清单变化

| 项 | beta.10 | 5.0.0-beta.11 |
|---|---|---|
| 索引条目 | 268 | **269**（+Electro Energetics） |
| `overrides/mods` | 9 | **10**（+Simurail，GitHub 编译产物不进索引） |
| 合计模组 | 277 | **279** |

### 四、验证

- 实机：进入世界 ✓，`Time elapsed: 9736 ms`，无崩溃报告
- `Unbound values` / worldgen 解析失败 / 注册表加载错误 / 数据包加载失败 → 全「无」

---


## 5.0.0-beta.10：加入 Create Deep Seas（潜艇 / 深海线）

新增 **Create Deep Seas 3.4.5**（`create_submarine`，11.8 MB）。它是 Create Aeronautics 的海上/水下扩展：
潜艇、密封船体、压载舱、氧气扩散器、声呐、船帆、深度压力与船体破裂。

### 一、依赖与兼容

| 依赖 | 状态 |
|---|---|
| Create 6.0.10 | 已有 |
| Create Aeronautics 1.3.2 | 已有 |
| Sable 2.0.6 | 已有 |
| Iris & Oculus Flywheel Compat（可选） | 已有 |

实机验证：进入世界 ✓，`无 Unbound values` / worldgen 解析失败 / 注册表加载错误 / 数据包加载失败，
日志里没有 `submarine` 相关 ERROR。

### 二、清单变化

| 项 | beta.9 | 5.0.0-beta.10 |
|---|---|---|
| 索引条目 | 267 | **268** |
| `overrides/mods` | 9 | 9 |
| 合计模组 | 276 | **277** |

### 三、Simurail 的情况（没装上）

**Create: Simurail**（机械动力：模拟铁道）不在 Modrinth / CurseForge，作者只提供 GitHub 源码，
需要自己用 `gradlew build` 编译。本机编译失败的原因是**网络**：

| 地址 | 结果 |
|---|---|
| `services.gradle.org`（下载 Gradle 9.5.1） | 超时 |
| `maven.neoforged.net`（NeoForge 依赖） | 超时 |
| `jitpack.io` / `maven.createmod.net` | 可达 |

所以 Simurail 需要**在有网络的环境里编译一次**（或作者放出 jar）才能加进包。
源码已下载到 `E:\gt-hardcore\_staging\simurail\`，编译命令是 `gradlew.bat build`，
产物在 `build/libs/`，拿到 jar 丢进 `mods/` 即可。

---


## 5.0.0-beta.9：EMI 新增「来源」页 —— 只有世界交互的工业资源，直接显示从哪来

工业线与燃料里有一批东西**只能靠世界交互获得**（深层油脉、特定星球、小行星带矿脉）。
以前在 EMI 里点开它们，要么只有下游加工配方，要么干脆空白，得自己去找矿脉。
这一版给它们单独做了一个「来源」类别。

### 一、页面长什么样

在 EMI 里搜产物（例：`重油`、`铂`、`火星钢`），配方页会多出一个 **来源** 分类：
左边是来源（油脉流体 / 星球矿石），箭头指向右边产物；来源格挂 tooltip 写明在哪、怎么取，
下方还有一行灰字说明。

| 产物 | 来源页显示 |
|---|---|
| `gtceu:heavy_oil` | 深层重油脉 · 主世界海洋 / 沙质生物群系，需岩芯钻井 |
| `gtceu:light_oil` | 深层轻油脉 · 主世界 |
| `gtceu:natural_gas` | 深层天然气脉 · 主世界地下与下界 |
| `gtceu:raw_oil` | 地表原油泉 · 主世界任意生物群系的水面油泉 |
| `gtceu:sulfuric_heavy_fuel` / `light_fuel` / `naphtha` | 由上面三种油/气 + 硫酸制得 |
| `northstar:titanium_ingot` | 钛矿石 · 火星 / 月球 / 金星 |
| `northstar:tungsten_ingot` | 钨矿石 · 水星 |
| `northstar:martian_steel_ingot` | 火星铁 + 火星沙 |
| `gtceu:platinum` / `tungstate` / `chromite` / `ilmenite` / `uraninite` / `naquadah` | 流浪小行星带对应矿脉（原末地矿脉迁入） |
| `createdieselgenerators:plant_oil` / `ethanol` / `biodiesel` | 注明是种植获得，不需要世界交互 |

共 **19 条**来源条目。

### 二、范围约定

按定下的口径：**只做工业线与燃料**；**排除最基础资源**（木头、泥土、圆石、各类矿物、石油、水）。
所以只出现「油的深加工产物、天然气、星球专属金属、末地替代维度的矿脉产物」，
不包含原版矿物与普通方块。

### 三、实现

改的是自制桥接模组 `gthardcore_emibridge`（1.6 → **2.0**）：新增 `gt_hardcore:source` 类别，
表驱动生成 EMI 配方；来源格 tooltip 与底部说明都来自表里的 `note` 字段。
要加条目只改 `tools/lang/emi-sources-500b9.mjs` 重新构建即可。

### 四、验证

- 实机：进入世界 ✓，无注册表 / 数据包 / worldgen 错误，桥接模组加载为 2.0
- 类别名有中英翻译（`emi.category.gt_hardcore.source` = 来源 / Source）

---


## 5.0.0-beta.8：EMI 全量汉化（747 键覆盖 744）

EMI 1.1.24 只带 `en_us` / `en_ud`，**没有 `zh_cn`** —— 所以整个配方查看器一直是英文。
这一版把它的界面、配置、按键、提示、棋盘彩蛋全部翻成中文。

| 项 | 数字 |
|---|---|
| EMI 英文键 | 747 |
| 本版覆盖 | **744**（剩余 3 个是 `%s L` / `%smB` / `%s/%s` 这类格式串，不译） |
| 语言包总键数 | 20,535 |

覆盖内容：侧栏类型与描述、配置界面全部选项、配方界面提示、`tooltip.emi.*` 全部（含配方树、
批量合成、材料清单说明）、`screen.emi.*`、开发者报错信息、国际象棋彩蛋（白马/黑后…）、
`emi.category.*` 配方类别、以及 **200+ 条原版与 `c:` 通用标签名**（`#minecraft:logs` → 原木、
`#c:plates` → 板、`#c:glass.red` → 红色玻璃）。

> 标签名这块顺带解决了之前那个问题：EMI 显示 `#createdieselgenerators:fermentable` 这种原始 id，
> 现在会显示成「可发酵物」—— 因为 EMI 自己就有 `tag.item.<命名空间>.<路径>` 这套键，
> 本版把原版与 `c:` 常用标签都填了。

---


## 5.0.0-beta.7：汉化大扩充 —— 全包缺口 12,321 → 4,235

这一版是**汉化**，不动玩法。做法是在自建语言包 `gt-hardcore-lang` 里补条目，
语言包优先级高于模组自带 lang，所以不会改到 jar。

### 一、Northstar（新换的太空模组）逐条翻译

Northstar 自带 `zh_cn` 有 845 个键，但其中 **199 个与英文完全相同**、1 个缺键。
本次全部补齐：方块/物品名、火箭操作提示、控制台面板、天文台、望远镜、护目镜、
Ponder 教程文本，以及 **35 个天体的中文天文命名**（天卫一 / 木卫四 / 土卫七 / 阋神星 …）。

| 项 | 结果 |
|---|---|
| Northstar | 845 键，**缺键 0、未译 0**（只剩 `gJ` / `gJ/mB` / `mB/t` 三个单位符号，本来就不译） |
| Mekanism x Northstar | 17 键，**全部译完**（耐久钢 / 加压耐久钢 / 氧气罐扩容单元 …） |
| 自制内容 | 补了「流浪小行星带」星球名、`gt_hardcore:asteroid_fields` 生物群系名等 |

### 二、全包规则化补译

写了词表驱动的补译器（`tools/translate-all-gaps2.mjs` + `tools/lang-terms-extra.mjs`），
按「修饰语在前、中心词在后」的中文语序合成名字型文本。四轮扩词后：

| 轮次 | 补充词条 | 命中 | 剩余 |
|---|---|---|---|
| 初始规则表 | — | 150 | 12,171 |
| 第 2 批 | +263 | 3,628 | 6,343 |
| 第 3 批 | +92 | 1,841 | 4,502 |
| 第 4 批 | +267 | 267 | **4,235** |

语言包条目数：**11,739 → 19,825**（净增 8,086 条）。收益最大的模组：

| 模组 | 补译 | 典型结果 |
|---|---|---|
| `chipped` | 3,348 | 「枫木棋盘格板」这类装饰方块名 |
| `productivetrees` | 2,807 | 「腰果木」「紫心木」这类树种名 |
| `mcwroofs` / `mcwwindows` / `mcwpaths` | 111 / 72 / 65 | 屋顶、窗户、小径 |

### 三、还没做完的

规则引擎只能处理**名字型**文本；**句子/提示型**（tooltip、配置界面描述）还剩约 3.4 万条，
必须逐句翻。分布大致是：`gtceu` 3,786、`fancymenu` 2,891、`mekanism` 2,598、
`create` 2,535、`journeymap` 1,293、`rechiseled` 1,146、`touhou_little_maid` 1,016。
这些会按模组分批继续，不混进名字型规则里硬凑。

### 四、验证

- 语言包 `assets/minecraft/lang/zh_cn.json` 共 19,825 键，JSON 合法、UTF-8 无 BOM
- 名字型残留：chipped 564 / productivetrees 308 / openpartiesandclaims 263 / mcwwindows 254 / travelerstitles 229

---


## 5.0.0-beta.5：太空模组换成 Create: Northstar - Redux，小行星系挂上北星，格雷材料互通

**又换了一次太空线**：从 Stellaris 换成 **Create: Northstar - Redux 0.6.6**（+ 附属 **Mekanism x Create: Northstar 1.2.0**）。
理由是北星是 Create 系的，火箭用机械动力搭，和本包的 Create 主线天然贴合；
而且它的星球是**数据包驱动**的，正好能把我们自制的小行星系挂进去。

### 一、换了什么

| 项 | 5.0.0-beta.4 | 5.0.0-beta.5 |
|---|---|---|
| 太空模组 | Stellaris 1.4.25 + Potentials | **Create: Northstar - Redux 0.6.6** |
| 附属 | — | **Mekanism x Create: Northstar 1.2.0**（mek_x_star） |
| 小行星系挂载 | Stellaris 星球定义 | **Northstar 星球定义 + 星球↔维度映射** |
| 格雷兼容 | 无 | **新增数据包 `gt_northstar_compat`** |
| 索引条目 | 267 | 267（−stellaris −potentials +Northstar +mek_x_star） |

### 二、小行星系怎么挂上去的

Northstar 0.6 起星球是数据包注册表，两个文件就够：

| 文件 | 作用 |
|---|---|
| `data/gt_hardcore/northstar/planet/asteroid_belt.json` | 星球本体：绕 `northstar:sol`、直径 480、`required_science: 0`（开局就能去，不卡格雷进度） |
| `data/gt_hardcore/northstar/planet_dimension/asteroid_belt.json` | 映射到维度 `gt_hardcore:asteroid_belt`（漂浮岛地形 + 六条末地矿脉） |

维度本身没变：`gt_hardcore:asteroid_belt`，`minecraft:floating_islands` 生成器，
`#gt_hardcore:is_asteroid` 生物群系，铂/钯、钨、铬、钛、铀/钚、超后期六条 GT 矿脉全部还在。

### 三、格雷兼容（`gt_northstar_compat`）

Northstar 自己的配方用的是通用标签（`c:ingots/titanium`、`c:plates/tungsten` 等），
所以兼容的做法是**把格雷的材料并进这些标签**：

| 标签 | 并入的格雷物品 |
|---|---|
| `c:ingots/titanium` / `c:ingots/tungsten` | `gtceu:titanium_ingot` / `gtceu:tungsten_ingot` |
| `c:plates/titanium` / `c:plates/tungsten` | `gtceu:titanium_plate` / `gtceu:tungsten_plate` |
| `c:nuggets/titanium` / `c:nuggets/tungsten` | `gtceu:titanium_nugget` / `gtceu:tungsten_nugget` |
| `c:rods/titanium` / `c:rods/tungsten` | `gtceu:titanium_rod` / `gtceu:tungsten_rod` |
| `c:raw_materials/titanium` / `c:raw_materials/tungsten` | `gtceu:raw_titanium` / `gtceu:raw_tungsten` |
| `c:storage_blocks/titanium` / `c:storage_blocks/tungsten` | `gtceu:titanium_block` / `gtceu:tungsten_block` |

另外加了 4 条工作台配方做「板材互转」兜底（EMI 可见）：
`c:plates/titanium` ↔ `northstar:titanium_sheet` / `gtceu:titanium_plate`，钨同理。

所有标签条目都写了 `required: false` —— 万一某个格雷物品不存在，标签也不会整体失效。

### 四、验证

- 实机：进入世界 ✓，`Loaded 60460 recipes`（+237，Northstar 带来的），`Time elapsed: 9779 ms`
- 无 `Unbound values` / worldgen 解析失败 / 注册表加载错误 / 数据包加载失败
- 日志里的 `[biolith] Ignoring world ... unknown dimension type` 是 Terralith 的 biolith 认不出非原版维度类型，
  连原版 `minecraft:overworld_caves` 和 Northstar 自己的维度也会报，属于噪音

---


## 5.0.0-beta.4：把 EMI 的标签提示框翻成中文

上一版修的是类别名，这一版修**标签名**：配方界面里原料那格显示 `#createdieselgenerators:fermentable`，
是 EMI 自己把标签写成了字面量 —— 反编译 `TagEmiIngredient.getTooltip()` 可见它直接调用
`EmiPort.literal("#" + 标签id)`，**EMI 本身不支持标签翻译，也没有任何语言键可用**。

### 一、做法

在桥接模组里加一个 mixin（`TagTooltipMixin`），redirect 那个 `literal` 调用：

- 取到标签 id 后按约定拼语言键：`tag.<命名空间>.<路径，斜杠换点>`
- 例：`#createdieselgenerators:fermentable` → `tag.createdieselgenerators.fermentable`
- 有翻译就显示中文，**没有翻译保持原样**（不认识的标签不会变成空白）
- `require = 0`：万一 EMI 改了实现导致注入点对不上，也不会崩，只是不翻译

### 二、已翻译的标签（中英）

| 标签 | 中文 | English |
|---|---|---|
| `#createdieselgenerators:fermentable` | 可发酵物 | Fermentable |
| `#c:seeds` | 种子 | Seeds |
| `#c:crops` | 作物 | Crops |
| `#c:crude_oil` | 原油 | Crude Oil |
| `#c:ethanol` | 乙醇 | Ethanol |
| `#c:diesel` | 柴油 | Diesel |
| `#c:gasoline` | 汽油 | Gasoline |
| `#c:plantoil` | 植物油 | Plant Oil |
| `#c:biodiesel` | 生物柴油 | Biodiesel |
| `#c:fuels/bio` | 生物燃料 | Bio Fuel |
| `#c:ingots` / `#c:plates` / `#c:dusts` / `#c:ores` | 锭 / 板 / 粉 / 矿石 | Ingots / Plates / Dusts / Ores |
| `#minecraft:planks` / `#minecraft:logs` | 木板 / 原木 | Planks / Logs |

想加更多标签翻译：改 `tools/build-emi-bridge-v13.mjs` 里的 `TAG_NAMES` 表，重新构建即可。

### 三、验证

- 实机：进入世界 ✓，无注册表 / 数据包 / worldgen 错误，mixin 无报错
- 标签提示框的效果需要打开 EMI 才能看到（EMI 是懒加载的）

---


## 5.0.0-beta.3：修 EMI 类别 id 与翻译，扩展到 15 个类别

**这一版修的是 5.0.0-beta.2 的显示问题**：EMI 里能看到类别，但名字是一串原始 key
（`emi.category.gt_hardcore.emi.fermenting`）—— 因为类别 id 当时写成了 `gt_hardcore:emi/<名字>`，
既多了 `emi/` 前缀，包里也没有对应的语言条目。

### 一、改了什么

| 项 | 5.0.0-beta.2 | 5.0.0-beta.3 |
|---|---|---|
| 类别 id | `gt_hardcore:emi/mixing` | **`gt_hardcore:mixing`**（去掉 `emi/` 前缀） |
| 语言键 | 无 | `emi.category.gt_hardcore.mixing` 等，**中英双语**齐全 |
| 类别数 | 8 | **15**（新增锯切 / 打磨 / 洗涤 / 缠魂 / 部署 / 注液 / 排液 / 物品应用） |
| 注册方式 | 立即注册 | `addDeferredRecipes` 批量注册，并打印每个类别的条数与耗时 |

### 二、类别对照（EMI 里显示的名字）

| id | 中文 | English |
|---|---|---|
| `gt_hardcore:mixing` | 搅拌 | Mixing |
| `gt_hardcore:compacting` | 压块 | Compacting |
| `gt_hardcore:pressing` | 压印 | Pressing |
| `gt_hardcore:crushing` | 粉碎 | Crushing |
| `gt_hardcore:milling` | 研磨 | Milling |
| `gt_hardcore:cutting` | 锯切 | Cutting |
| `gt_hardcore:polishing` | 打磨 | Polishing |
| `gt_hardcore:splashing` | 洗涤 | Splashing |
| `gt_hardcore:haunting` | 缠魂 | Haunting |
| `gt_hardcore:deploying` | 部署 | Deploying |
| `gt_hardcore:filling` | 注液 | Filling |
| `gt_hardcore:emptying` | 排液 | Emptying |
| `gt_hardcore:item_application` | 物品应用 | Item Application |
| `gt_hardcore:fermenting` | 发酵 | Fermenting |
| `gt_hardcore:bulk_fermenting` | 批量发酵 | Bulk Fermenting |
| `gt_hardcore:distillation` | 蒸馏 | Distillation |

### 三、一个要知道的行为：EMI 插件是懒加载

实测 EMI 只有在**真正打开 EMI 界面**时才执行插件的 `register()`。
所以自动化验证（启动进世界、不打开 EMI）看不到注册日志，这是正常的 ——
以游戏里 EMI 搜索框能看到上述类别为准。

### 四、验证

- 实机：进入世界 ✓，无注册表 / 数据包 / worldgen 错误
- 类别已在 EMI 里出现（玩家侧截图确认），本版补上名字

---


## 5.0.0-beta.2：自制桥接模组，把 Create 的配方补进 EMI

**这一版只动配方查看器，不动玩法。** 但它是「乙醇有没有来源」这个问题的真正答案。

### 一、根因：EMI 看不见 Create 的配方

EMI 1.1.24 里，`create` 与 `createdieselgenerators` **都没有 EMI 插件**（它们只写了 JEI 集成，
如 `compat/jei/BasinFermentingCategory`），所以下列配方在 EMI 里一条都查不到：

| 配方类型 | 条数 | 之前 |
|---|---|---|
| `create:mixing`（搅拌，含生物柴油、合金等） | 1117 | EMI 不可见 |
| `create:crushing` / `pressing` / `compacting` | 83 / 13 / 15 | EMI 不可见 |
| `createdieselgenerators:basin_fermenting`（发酵，产乙醇） | 6 | EMI 不可见 |
| `createdieselgenerators:bulk_fermenting` / `distillation` | 6 / 2 | EMI 不可见 |

这也解释了为什么「机械动力的乙醇来源」在游戏里看起来不存在 —— **配方存在，但查看器不显示**。

### 二、处理：自制 `gthardcore_emibridge` 1.0

一个纯展示层的小模组（5.6 KB，无 mixin、无玩法逻辑），实现 `dev.emi.emi.api.EmiPlugin`，
把 Create 的 `ProcessingRecipe`（物品原料 + 流体原料 + 物品产物 + 流体产物）摊平成 EMI 配方。

实测注册结果（游戏日志原文）：

```
mixing            -> 1249 recipes
compacting        ->   15 recipes
pressing          ->   17 recipes
crushing          ->  107 recipes
milling           ->  102 recipes
fermenting        ->    6 recipes
bulk_fermenting   ->    4 recipes
distillation      ->    2 recipes
合计 1502 条
```

### 三、乙醇现在怎么查、怎么做

在 EMI 里搜 `ethanol` 或「乙醇」，能看到两条路径：

**原生（机械动力侧）**：种子 `#c:seeds` → 植物油（压块机）；甘蔗 / 苹果 / 土豆 / 糖 + 骨粉 → 乙醇（发酵盆）；
植物油 + 乙醇 → 生物柴油（搅拌机）。全部来自种植，不需要世界交互。

**兜底（原版合成表）**：水桶 + 糖 ×3 → 乙醇桶；水桶 + 甘蔗 ×5 → 乙醇桶。给只想快速取用的人，EMI 一定可见。

> 格雷的燃料链仍由格雷自己管（原油区块 / 原油泉 / 深层油脉 → 蒸馏），本包不为它加配方，
> 只通过 `c:` 标签让同类燃料互通。

### 四、清单变化

| 项 | 5.0.0-beta.1 | 5.0.0-beta.2 |
|---|---|---|
| 索引条目 | 267 | 267 |
| `overrides/mods` | 8 | **9**（+ `gthardcore_emibridge-1.0.jar`） |
| 合计模组 | 275 | **276** |
| 公开版条目 | 1749 | **1752** |
| 友人版条目 | 1768 | **1771** |

### 五、验证

- 实机：进入世界 ✓，`Loaded 60223 recipes`，无注册表 / 数据包 / worldgen 错误
- 8 个类别全部注册成功（见上方日志原文）

---


## 5.0.0-beta.1：末地换成流浪小行星系，下界换成地下世界，太空改 Stellaris（测试版）

**这一版是测试版**，动的是三件事：太空线、末地、下界；其余内容与 4.2.0-beta.1 一致。

### 一、太空线不再绑在格雷上

- 新增 **Stellaris 1.4.25**（+ 前置库 **Potentials 0.7.1**）：独立太空模组，火箭/星球/氧气自成一套，
  不需要格雷进度就能上太空
- **移除 Ad Astra**：它是孤立的，没有别的模组依赖它；`material_binding` 里 11 个引用 `ad_astra` 物品的
  标签/配方已一并清理（本来都是 `required:false`，不会污染标签）

### 二、末地 → 流浪小行星系

末地被 `disable-dimensions` 关着（存档里 `minecraft:the_end disabled=1`），而 GTCEu 的**六条末地矿脉**
全部绑定在 `dimension_filter: minecraft:the_end` 上 —— 等于铂族、钨、铬、钛、钚、超后期材料全断供。

新增数据包 `asteroid_belt`：

| 内容 | id / 值 |
|---|---|
| 星球 | `gt_hardcore:wandering_asteroids`（Stellaris 星球，无氧气、低重力） |
| 维度 | `gt_hardcore:asteroid_belt`，生成器 `minecraft:floating_islands` → 漂浮岩块 = 小行星带 |
| 生物群系 | `gt_hardcore:asteroid_fields`，标签 `#gt_hardcore:is_asteroid` |
| 迁入矿脉 | sheldonite（铂/钯）、scheelite（钨）、end_magnetite（铬）、end_bauxite（钛）、pitchblende（铀/钚）、naquadah，全部 `layer: stone` |

### 三、下界 → 地下世界

数据包 `underground_world` **只改 id**：覆盖 `minecraft:the_nether` 的维度定义，
生成器换成 `minecraft:caves`（洞穴噪声）+ `minecraft:overworld` 生物群系预设，维度 id 本身没变。

- 下界传送门照常工作，进去看到的是洞穴世界
- 维度类型换成 `minecraft:overworld_caves`（水不会蒸发、可以睡觉）

### 四、燃料：三家各管各的，标签互通

数据包 `fuel_interop`，把同类燃料并进同一批 `c:` 标签（全部 `required:false`）：

| 标签 | 并入的燃料 |
|---|---|
| `c:crude_oil` | 格雷 oil / raw_oil / heavy_oil / light_oil / natural_gas / 三种硫化油，Create 柴油发电机的 crude_oil |
| `c:diesel` | 格雷 diesel / cetane_boosted_diesel / bio_diesel，Create 的 diesel |
| `c:gasoline` | 格雷 gasoline / high_octane_gasoline / raw_gasoline，Create 的 gasoline |
| `c:ethanol` | 格雷 ethanol，Create 的 ethanol |
| `c:biodiesel` | 格雷 bio_diesel，Create 的 biodiesel |
| `c:plantoil` | Create 的 plant_oil，Create Addition 的 seed_oil |

结论：**机械动力管机械动力的燃料，通用机械管通用机械的，格雷管格雷的**，但三家的同种燃料可以互相倒进对方的机器。

**乙醇的来源（明确）**：只有一条，走机械动力侧 ——

| 步骤 | 机器 | 配方 |
|---|---|---|
| 1 | 压块机（`create:compacting`） | 任意种子 `#c:seeds` → 植物油 100mB |
| 2 | 发酵盆（`createdieselgenerators:basin_fermenting`） | 可发酵物 `#createdieselgenerators:fermentable`（甘蔗 / 苹果 / 土豆 / 糖）+ 骨粉 → 乙醇 200mB |
| 3 | 混合器（`create:mixing`） | 植物油 100mB + 乙醇 100mB → 生物柴油 200mB |

可发酵物全部来自种植，**不需要任何世界交互**。
格雷的燃料链（原油区块 / 原油泉 / 深层油脉 → 蒸馏 → 柴油、汽油）由格雷自己管，
本包**不为格雷加任何燃料配方**，只通过 `c:` 标签让它与其它模组的同类燃料互通。


### 五、索引 / 清单变化

| 项 | 4.2.0-beta.1 | 5.0.0-beta.1 |
|---|---|---|
| 索引条目 | 265 | **267**（+stellaris +potentials，−adastra） |
| `overrides/mods` | 8 | 8 |
| 合计模组 | 273 | **275** |
| config 条目 | 508 | 508 |
| 数据包 | 15 个 | **18 个**（+asteroid_belt +underground_world +fuel_interop） |

> 本版索引**包含** `QuadHotbar 1.1.0-beta1`（4.2.0-beta.1 实测 QuadHotbar 不是启动崩溃原因，flexhud 才是）。
> 如果玩家不需要四格快捷栏，删掉它即可，不影响其它内容。

### 六、验证

- 实机启动：进入世界 ✓，`Loaded 60223 recipes`，无 `Unbound values` / worldgen 解析失败 / 注册表错误
- 三个数据包均被自动加载（`Found new data pack … loading it automatically`）
- 出货终检：反斜杠路径 0，非 ASCII 名全部带 UTF-8 标志位，`.ysm` 模型包 0

---


## 4.2.0-beta.1：HUD 定制换成 Raised，修掉 flexhud 引发的启动崩溃（测试版）

**这一版是测试版（snapshot）**，只动 HUD 这一条线，其余内容与 4.1.23 一致。

### 一、崩溃根因（反编译 + 实机启动两条证据）

`flexhud-1.0+1.21.1-neoforge.jar` 的 `GuiMixin` 用 Redirect 拦掉 `GuiLayerManager.add(...)`：
凡是名为 `minecraft:hotbar` 的原版图层一律**直接丢弃**，改由 `BuiltInFlexHud` 自己重画热键栏。
于是 `create_jetpack` 在 `RegisterGuiLayersEvent` 里对 `VanillaGuiLayers.HOTBAR` 排序时
找不到该图层，抛 `IllegalArgumentException: Attempted to order against an unregistered layer
minecraft:hotbar` → 启动即崩（`Description: Initializing game`）。

**已从实例移除**：jar 停在实例 `_disabled-mods\`，另存 `_mods-backup\flexhud-…jar.bak-20261024`；
旧日志留档 `logs\latest.pre-flexhud-fix.log`。**本出货包不含 flexhud。**

> 顺带纠正 4.1.23 说明里的一处判断：**QuadHotbar 不是崩溃原因**。实测只去掉 flexhud、
> 留着 QuadHotbar 1.1.0-beta1，启动能到 `Sound engine started`，日志里
> `Registering Raised layer 'create_jetpack:jetpack_controls'` 正常注册。
> 本版仍按 4.1.23 的决定**不装 QuadHotbar**（与「界面回到原版」的定位冲突），要装说一声即可补。

### 二、HUD 定制改用 Raised 6.0.2

`raised-neoforge-1.21.1-6.0.2.jar`（进 Modrinth 索引，sha1/sha512 与本地逐字节一致）

- **不碰图层注册表**：在 `GuiLayerManager.add` 的 RETURN 处登记，渲染时对 PoseStack 做平移 ——
  所以 `minecraft:hotbar` 始终是注册状态，`create_jetpack` 那类排序依赖不会再崩
- 启动时捕获 **65 个**可调图层（含 `create_jetpack:jetpack_controls` 等模组 HUD）
- 用法：按键设置 → Raised → **打开Raised设置**；组内加图层，调组 X/Y 偏移与图层贴边位置；
  也可用 `/raised …` 命令，或直接改 `config/raised.json`（随包带一份默认：`hotbar` + `action_bar` 上移 2px）
- 默认观感等价原版，只多这 2px —— 用来补上快捷栏选择框少画的 2px

### 三、索引 / 清单变化

| 项 | 4.1.23 | 4.2.0-beta.1 |
|---|---|---|
| 索引条目 | 263 | 265（+ `raised` + `耐久指示器：延续`；`QuadHotbar` 不入索引） |
| `overrides/mods`（自建 / Modrinth 查不到） | 9 | 8（`耐久指示器` 改走索引，避免重复出货） |
| 合计模组 | 272 | **273** |
| `config` 条目 | 507 | 508（+ `config/raised.json`） |

### 四、验证

- `sync-index-mods.mjs`：新增条目 hash 与本地 jar **全部一致**
- 出货终检：公开版 1733 条目 / 友人版 1752 条目，反斜杠路径 **0**，非 ASCII 名全部带 UTF-8 标志位
- 包内**不含** `_disabled-mods`、`_mods-backup`、`logs`、`crash-reports`、YSM 模型（`.ysm`）
- 装 Raised 后实机启动：到 `Sound engine started`，**无新崩溃报告**，
  无 `Attempted to order against an unregistered layer`


## 4.1.23：清空所有自定义界面改动，界面回到原版

这一版把前面几版围绕快捷栏 / 经验条 / 血条 / 饱食度做的东西**整段拆掉**，HUD 回到 Minecraft 原版：

- **自制模组 `gridhotbar` 整个移除**（四块快捷栏网格、自绘经验条、状态栏上移、自适应缩放全部不再生效），
  jar 不再随包分发，出货目录里也不再保留
- **移除会和原版抢图层的外部模组**：`QuadHotbar`、`ExtendedHotbar`、`flexhud`。
  前两个把原版 `minecraft:hotbar` 图层顶掉后，`create_jetpack` 等模组启动即崩
  （`Attempted to order against an unregistered layer minecraft:hotbar`），所以不能再装
- **模组配置还原**：Quark 的「Hotbar Changer」重新打开；Jade 信息框回到底部原位置
- **键位表清理**：`key.extendedhotbar.switch` / `key.extendedhotbar.toggle` /
  `key_quark.keybind.change_hotbar` 三行移除
- **陈旧配置清理**：`config/` 下 `extendedhotbar` / `quadhotbar` / `flexhud` / `longhotbar`
  的遗留配置文件一并删除

现在的界面就是：**一条原版快捷栏、原版经验条、原版血条与鸡腿**，位置和观感跟没装界面模组一致，
材质包里的界面贴图照常生效。

> 下面 4.1.16 ~ 4.1.22 各节记录的是这套自制界面从「三排」到「2×2 网格」再到「纯显示」的演进过程。
> 那些改动在 4.1.23 已整体撤回，保留下来只作历史存档。

---

## 4.1.22：快捷栏回到"纯显示"，一个物品都不搬

`gridhotbar` 2.4.0，把上一版的对调逻辑**整段删掉**：

- **不再换任何物品**（也没有 SWAP 点击、没有服务端交互）
- **不再接管滚轮**：滚轮/数字键完全按原版走，只选主快捷栏 0~8
- 四块栏只负责**显示**：左下 = 快捷栏 0~8，右下 = 背包 9~17，左上 = 18~26，右上 = 27~35
- 选中框只画在左下那块（真正的主快捷栏）上，另外三块不参与选择
- 状态栏整体上移、经验条自绘、自适应缩放这些都保留

也就是说：**看到的三排背包物品只是"常驻可见"**，想用哪件仍然要像原版那样把它放到快捷栏 9 格里
（或按数字键先切到快捷栏那格）。这样就不会再出现"选中它却拿到别的物品"的错位。

---

## 4.1.21：选中其它栏的格子要"按列"取用

4.1.19 把对调整个删掉后，选中上排/右排的格子只会改主快捷栏的选中格，
手上拿到的还是**左下角那一排的物品**（按列一一对应）——就是你看到的"id 串了"。

`gridhotbar` 2.3.0 改成：**选中哪一格，就把那一格和主快捷栏同列的那一格对调**

- 上排第 3 格 → 换到快捷栏第 3 格（不是塞到第 1 格），选中第 3 格，物品立刻能用
- 移到同栏的别的格子：先把上一列换回去，再换新的一列（任何时刻只有一列处于对调状态）
- 焦点离开该栏 / 用数字键选快捷栏：自动把那一列换回原位
- 各栏本身的格子归属不变：左下 = 快捷栏 0~8，右下 = 9~17，左上 = 18~26，右上 = 27~35

---

## 4.1.20：移除会崩的 `mob_ragdoll_corpse`（尸体布娃娃）

### 崩溃原因（截图里那个关键字）

```
java.lang.IllegalStateException: Cannot get config value before config is loaded.
  at ModConfigSpec$ConfigValue.getRaw(...)
  at com.github.trangiaan13052025.sableMobRagdollCorpse.ragdollOnDeath.onMobTick(...:227)
  at EventBus.post ... fireEntityTickPre
  at ClientLevel.tickNonPassenger
```

`mob_ragdoll_corpse 1.1.5` 在**实体 tick 的客户端阶段**直接读自己的 **server config**，
而 server config 在某些时机（世界重载 / 配置重载窗口）还没加载完，`get()` 直接抛异常整局崩掉。
Modrinth 上 1.1.5 已是最新版（1.1.0/1.1.1/1.1.5），没有修复版。

### 处理

- 把 `mob_ragdoll_corpse-1.1.5.jar` 移进实例的 `_disabled-mods`，并从这个版本的整合包里去掉
- 尸体/布娃娃功能仍由另外三个保留：
  `ragdoll_corpse-0.3.0`（Sable: Ragdoll Corpse）、`ragdoll_reactions-0.7.0`、
  `sable_player_ragdoll-0.7.5`（玩家布娃娃）
- 模组数 272 → **271**

---

## 4.1.19：饱食度特效跟着上移 + 取消"选中即对调"

`gridhotbar` 升到 2.2.0。

### 一、饱食度的特效没挪 —— 修了

上一版只 `wrapLayer` 了原版那五个图层，所以**AppleSkin 单独注册的饱食度/饱和度叠加**、
以及血量预估那几层仍留在原位置，看起来就是"鸡腿上去了、特效还在下面"。

改成**整段平移**：在 `PLAYER_HEALTH` 之前把 PoseStack 抬起来，在 `AIR_LEVEL` 之后放下，
中间所有图层（原版 5 个 + AppleSkin 的 `food_offset` / `health_offset` / 各种 overlay）**全部一起动**。

### 二、取消"选中即替换到快捷栏"

原来的逻辑是：滚到上排/其他栏的某一格，会把那一列和主快捷栏对调，让物品立刻能用。
按你的要求去掉了：

- 滚轮现在**只移动选择框**，不搬任何物品
- 选中哪一格 = 主快捷栏的第 `列` 格，物品仍留在它原本的栏位
- 也就是说背包那三排是**纯展示**，不会被我们挪来挪去

---

## 4.1.18：上排右边那块"材质不对"的其实是 Jade 的信息框

那块看起来跟别的三块不一样，是因为 **Jade 的方块信息框**正好压在上面。

Jade 默认贴屏幕底边居中（`overlayPosY: 1.0`、`overlayAnchorY: 0.0`），
单排原版快捷栏时它悬在快捷栏上方刚好；我们的 2×2 网格占了两排，它就压在上排右格上了。
截图里那块里的「草：踩…」文字就是 Jade 在显示草方块信息。

改法（`config/jade/jade.json`，实例与出货源已同步，旧文件备份为 `jade.json.bak-before-hud-shift`）：

| 配置 | 原值 | 现值 |
|---|---|---|
| `overlayAnchorY` | 0.0（框顶对齐） | **1.0（框底对齐）** |
| `overlayPosY` | 1.0（贴底边） | **0.50（屏幕中线）** |

现在 Jade 的信息框落在屏幕中部，不再和快捷栏网格、经验条、血条打架。

另外 `gridhotbar` 升到 2.1.0：四块栏改成**全整数像素**绘制
（尺寸、间距、物品位置都按 `round(原值×缩放比)` 取整），
避免四块因为落在不同子像素上而出现"一块比别的模糊/错位"。

---

## 4.1.17：修"显示 bug"——2×2 网格其实画到屏幕外了

根因是**界面尺寸 3 + 854×480 窗口**：GUI 坐标空间只有 **285×160**，
而两条原版尺寸的快捷栏并排需要 **366px** —— 多出 81px 直接被裁到屏幕外，
所以你看到的"两条栏"其实是**被裁掉两头的**，物品和边框自然对不上。

`gridhotbar` 2.0.1 改成**自适应缩放**：

- 先按 `guiWidth` 算缩放比 `f = (guiWidth-6) / 366`，装得下就是 1.0，装不下等比缩小
- 界面尺寸 3 时 f ≈ **0.77**，两条栏合计 280px，正好落在 285px 里
- 整个网格（底图 / 物品 / 数量 / 选中框 / 副手槽）统一在一层 `PoseStack.scale` 里绘制
- 经验条、血条、鸡腿、护甲、氧气的上移量也改成**按缩放后的网格高度实时计算**（不再写死 22px）：
  `s = round(gridH×f) + 10 + 5 + 1 - 30`，界面尺寸 3 时 s ≈ 21

也就是说：**换台机器、改界面尺寸、拉窗口大小，都不会再画出屏幕或叠成一团**。

> 如果想让两条栏保持原版 1:1 大小（不缩放），那就得二选一：把界面尺寸降到 2、或者把游戏窗口拉宽到
> 至少 1116px（366×3 + 边距）。现在默认是"自动缩放到刚好放下"。

---

## 4.1.16：修掉经验条压边框 + 快捷栏透明度还原

`gridhotbar` 升到 1.8.0，三处一起调：

| 项 | 4.1.15 | **4.1.16** |
|---|---|---|
| 两排之间的行距 `ROW_GAP` | 0（边框贴在一起） | **2px** |
| 经验条离网格的距离 | 7px（被材质包边框压住） | **10px** |
| 快捷栏底图透明度 `BAR_ALPHA` | 0.55（我们额外加的半透明） | **1.0（还原材质包原样）** |
| 状态栏上移 `HUD_SHIFT` | 21 | **22**（跟新的经验条位置对齐） |

也就是：**半透明取消**，材质包自己画成什么样就是什么样；经验条往上让 3px 不再和上排边框重叠；
两排之间留 2px 缝，边框不会糊成一片。

---

## 4.1.15：状态栏往下收一格

`HUD_SHIFT`：26 → **21**。红心底边刚好贴在经验条上沿（经验条顶 = `height-51`），
既不重叠也不留空隙，比 26 那版贴近。

| 图层 | 4.1.14 | **4.1.15** |
|---|---|---|
| 血条 / 饱食度 | `height-65` | **`height-60`** |
| 护甲 / 氧气 | `height-75` | **`height-70`** |
| 载具血量 | `height-85` | **`height-80`** |

参考值：`19` = 原版精确关系（红心压进经验条 2px）；`21` = 现在这版（正好贴住）；
`26` = 上一版（离得开）。快捷栏半透明 `BAR_ALPHA = 0.55` 不变。

---

## 4.1.14：状态栏再上移 + 快捷栏半透明

`gridhotbar` 升到 1.6.0，两个常量可调：

| 常量 | 值 | 作用 |
|---|---|---|
| `HUD_SHIFT` | 19 → **26** | 血条/饱食/护甲/氧气/载具血量再往上 7px |
| `BAR_ALPHA` | **0.55** | 四条快捷栏底图半透明（物品本身不透明） |

位置（上移 26px 后）：血条/饱食 `height-65`、护甲/氧气 `height-75`、载具血量 `height-85`；
经验条仍在 `height-51`，快捷栏网格 `height-44`~`height`。

半透明实现：`graphics.setColor(1,1,1,0.55)` → 画底图 → `flush()` → 颜色恢复 `(1,1,1,1)`，
所以只有格子底图透，里面的物品、数量、耐久条都是原样不透明。

想更透就把 `BAR_ALPHA` 调到 0.35~0.45；想完全不透改回 1.0。

---

## 4.1.13：护甲和氧气也一起上移

4.1.12 只挪了血条和饱食度，护甲/氧气留在原版高度会跟网格上排叠在一起。这一版把它们也包进来：

| 图层 | 原位置 | 现在（上移 19px） |
|---|---|---|
| 血条（红心） | `height-39` | `height-58` |
| 饱食度（鸡腿） | `height-39` | `height-58` |
| 护甲 | `height-49` | `height-68` |
| 氧气 | `height-49` | `height-68` |
| 载具血量 | `height-59` | `height-78` |

实现统一成 `shift(event, layerId)` 一个小函数，五个图层各包一次 `wrapLayer`。
层级顺序仍是原版那样：**血条/饱食 → 护甲/氧气 → 经验条 → 网格**，只是整排往上让了一位快捷栏的高度。

---

## 4.1.12：只挪血条和饱食度（护甲/氧气不动）

按"只限经验条、血条、饱食度"的要求收窄范围：`gridhotbar` 升到 1.4.0。

| 图层 | 处理 |
|---|---|
| 经验条 / 等级 | 自绘，位置在网格上方 `height-51` |
| 血条（红心） | 上移 19px → `height-58`（和原版一样：顶边比经验条高 7px、底边压进经验条 2px） |
| 饱食度（鸡腿） | 上移 19px → `height-58` |
| 护甲 | **不动**，仍在 `height-49` |
| 氧气 / 载具血量 | **不动** |

实现方式从"整串图层一起平移"改成 `wrapLayer` 单独包住 `PLAYER_HEALTH` 和 `FOOD_LEVEL`，
位移只作用于这两个图层内部的绘制，不会漏给别的图层；AppleSkin 在 `Gui.renderFood`
里画的饱食叠加也一起跟着动。

> 注意：护甲和氧气仍停在原版高度（`height-49`），有甲/潜水时这一排会和网格上排有交叠。
> 想一起上移就把这两层也各包一次（`ARMOR_LEVEL`、`AIR_LEVEL`），一行代码的事。

---

## 4.1.11：红心/鸡腿位置往下降一点

4.1.10 把它们整体上移了 30px，压得太高。这一版把 `HUD_SHIFT` 改成 **22px**，
红心/鸡腿现在紧贴自绘经验条上沿，护甲在它们上方，整体不再离屏幕中部那么远。

| 图层 | 4.1.10 | **4.1.11** |
|---|---|---|
| 生命 | `height-69` | **`height-61`** |
| 饱食 | `height-69` | **`height-61`** |
| 护甲 | `height-79` | **`height-71`** |
| 氧气 / 载具血量 | 同步 | 同步 |

还想微调就改 `gridhotbar` 源码里的 `HUD_SHIFT`（第 46 行，单位像素），
改大往上、改小往下。

---

## 4.1.10：生命/饱食搬到经验条上方 + 副手槽补回

`gridhotbar` 升到 1.1.0。

### 一、生命值和饱食度挪到经验条上面

原来它们还在原版位置（`height-39`），正好压在 2×2 网格的上排里 —— 就是你截图里
"红心画在左上格、鸡腿画在右上格"的那种错觉。

做法：在 `PLAYER_HEALTH` 图层之前把 `PoseStack` 整体上移 **30px**，在 `AIR_LEVEL`
之后移回来。这一串图层全部跟着上移：

| 图层 | 原位置 | 现在 |
|---|---|---|
| 生命（红心） | `height-39` | `height-69` |
| 护甲 | `height-49` | `height-79` |
| 饱食（鸡腿） | `height-39` | `height-69` |
| 载具血量 / 氧气 | `height-59 / height-49` | 一并上移 |

层级从下到上变成：**快捷栏网格 → 经验条（自绘，`height-51`）→ 经验等级数字 → 红心/鸡腿 → 护甲**。
物品名、药水效果等其它图层不受影响（在还原点之后绘制）。

### 二、副手槽补回

替换原版快捷栏图层后，副手那格也跟着没了。1.1.0 把 `hud/hotbar_offhand_left`
补回网格左侧，武器/盾牌的副手物品照常显示。

### 三、材质包兼容

四格的底图仍然是 `minecraft:hud/hotbar` 这张 sprite，走的是**你当前材质包**的版本
（CozyUI+ / 零雾那套圆角框会自动生效），选中框用 `hud/hotbar_selection`。
红心/鸡腿/护甲的贴图同样来自材质包，本模组只改位置、不换图。

---

## 4.1.9：真正做成 2×2 快捷栏（自绘）

LongHotbar 的 `QUAD` 实测是 **4 行竖排**（debug 日志：`[UltraMode] initialized with 4 rows`），
做不出"两行、每行两条"，所以按你给的版式自己实现了一个 20 行的小模组 `gridhotbar`：

```
┌───────────────┬───────────────┐
│ 背包 18~26    │ 背包 27~35    │   ← 上排（紧贴下排，行距 0）
├───────────────┼───────────────┤
│ 主快捷栏 0~8  │ 背包 9~17     │   ← 下排（贴窗口底边）
└───────────────┴───────────────┘
```

| 规则 | 值 |
|---|---|
| 每格尺寸 | 原版快捷栏 182×22 |
| 两列间距 | 2 px |
| 行间距 | 0（紧贴） |
| 下排位置 | 窗口底边（`height-22`） |
| 整体 | 两列一起水平居中 |

- 原版快捷栏图层被整体替换（`replaceLayer`），格子/物品/选中框全部自绘
- 经验条也自己重画到网格**上方**（否则会被上排挡住），所以经验条跑到网格顶上那一行
- 滚轮：在当前栏 9 格里移动，滚过端点换到下一栏（左下→右下→左上→右上→左下）
- 选中非主快捷栏的格子时，把该列与主快捷栏同列对调，物品立刻可用；离开该栏自动换回
- 数字键 `1`~`9` 保持原版行为（只选主快捷栏），焦点自动回左下

LongHotbar 已卸下（jar 与 `longhotbar-client.toml` 都从实例和出货包移除）。

---

## 4.1.8：LongHotbar 切到四栏（2 行 × 2 个）

> 实测该版本的 QUAD 是**四行竖排**，不是 2×2；已被 4.1.9 的自绘 `gridhotbar` 取代。

按需求把 `hotbarMode` 从 `DUAL` 改成 **`QUAD`**：4 条快捷栏，排成两行、每行 2 条。

| 配置 | 值 |
|---|---|
| `hotbarMode` | **`QUAD`**（四栏；DUAL=双栏、TRIPLE=三栏） |
| `disableMod` | `false` |
| `sideGap` | `-1`（相邻栏间距，想更松就改大，如 `6`） |
| `offhandOffset` | `-30` |
| `enableCtrlNumberShortcuts` | `false` |
| `playSwapSound` | `true` |
| `scrollMultiplier` | `3` |

四条栏分别对应：主快捷栏（0~8）、背包第 1 行（9~17）、第 2 行（18~26）、第 3 行（27~35）。
滚轮滚过栏的端点会在栏之间切换焦点；`R` 换排、`=` 切原版单栏外观。

想换回双栏：把 `hotbarMode` 改回 `"DUAL"`（改完重进世界生效）；
间距/副手图标位置分别是 `sideGap` / `offhandOffset`。

---

## 4.1.7：区块生成异常已修 + 快捷栏换成 LongHotbar

### 一、"地形生成失败"的真实原因

日志里成片的：

```
[c2me-worker-N/ERROR] [Chunk System of minecraft:overworld/]:
  Error upgrading chunk [-26, 63] to "minecraft:features"
net.minecraft.ReportedException: Exception generating new chunk
Caused by: java.lang.IllegalStateException: Requested chunk unavailable during world generation
  at WorldGenRegion.getHeight(...)
  at gtceu ... SurfaceIndicatorGenerator$IndicatorPlacement
  at gtceu ... OrePlacer.placeIndicators
```

是**格雷的矿脉地表指示物**（矿脉正上方那几个小矿标记）在生成时调
`WorldGenRegion.getHeight()` 去查区块边缘之外的高度，c2me 并行区块系统下那块区域不可用，
于是抛异常、该区块的 feature 阶段直接失败（地形/矿物生成不完整）。

**修法**：`config/gtceu.yaml` 把 `oreIndicators` 改成 `false`。指示物纯装饰，
不影响矿脉本身；关掉后实测该异常从 6+ 次降到 **0**。

### 二、快捷栏换成现成模组 LongHotbar

自研的 `dualhotbar` 下线（实例与出货包里都已移除），换成 **LongHotbar 2.2.0J**
（Modrinth `hysk-longhotbar`，纯客户端，进服务器也能用）。

`config/longhotbar-client.toml` 已按需求配好：

| 配置 | 值 |
|---|---|
| `hotbarMode` | `DUAL`（两条并排） |
| `disableMod` | `false`（两条都显示） |
| `swapRow` | `3`（换背包第 3 行 = 27~35 格） |
| `enableCtrlNumberShortcuts` | `false`（关掉 Ctrl+1~4 切模式，防误触） |
| `playSwapSound` | `true`（换排音效反馈） |
| `scrollMultiplier` | `3`（按住修饰键时的滚轮倍率） |

操作沿用模组自身设计：滚轮滚过端点自动换排、`R` 换排、`=` 切原版单排外观；
所有按键都能在「按键设置」里改。

---

## 4.1.6：血月改成按月亮周期来（满月必出）

不再是"随机抽签 + 权重抢"，改成**按日期/月相**确定：

| 排期规则 | 值 | 含义 |
|---|---|---|
| `valid_moon_phase` | `[0]` | 只在**满月**那一夜出现 |
| `min_nights_between` | `8` | 两次血月之间至少隔 8 夜 = 一整轮月相（8 种相位） |
| `weight` | `1000` | 满月夜基本不会被蓝月/收获月等顶掉 |
| `priority` | `5` | 高于原版血月（0） |

结果：**月相循环走完一轮 → 满月夜必定血月**，也就是每 8 夜一次；血月那晚地表照样是
×4 怪物上限 + 原版 64 格刷怪距离 + 强制地表刷怪。

### 想改周期

- 每两轮月相一次：`event_probability/blood_moon.json` 里 `min_nights` 改 `16`
- 每轮都出、且不论相位：把 `valid_moon_phases` 改成 `[0,1,2,3,4,5,6,7]`，`min_nights` 改 `8`
- 想更稠密/更稀：只动 `min_nights`（单位是"夜"）

---

## 4.1.5：血月刷怪量上去、但不贴脸

4.1.4 把刷怪距离从 64 压到 32，等于怪贴脸刷，太难了。这版改回原版血月的距离：

| 项目 | 原版血月 | 4.1.4（撤） | **4.1.5** |
|---|---|---|---|
| 怪物上限倍率 | ×2.25 | ×4.0 | **×4.0**（保留，量还是大） |
| 刷怪距离 | 64 格 | 32 格（贴脸） | **64 格**（原版） |
| 排期权重 / 最短间隔 | 10 / 4 夜 | 25 / 3 夜 | **25 / 3 夜** |
| 地表强制刷怪 | 有 | 有 | **有** |

也就是：**血月夜地表怪确实多（上限翻 4 倍），但不会突然贴脸冒出来**。

顺带修了一个工程坑：`pump-version` 每次改名后，几个生成脚本里写死的实例路径会把文件写进一个不存在的
"幽灵目录"（这次 4.1.3 → 4.1.4 就发生了一次）。现在这些脚本统一走 `_paths-1211.mjs` 动态解析实例目录，
不再有版本号写死。

---

## 4.1.4：血月地表"大量"刷怪（普通夜晚维持原版）

### 口径

**只有血月在地表大量刷怪**，地下不管；普通夜晚不强制刷。
（4.1.3 那版给"每晚"都排了强制地表刷怪，方向相反，已撤掉。）

### 做法：造一个自己的血月事件

数据包 `blood_moon_boost`（5 个文件），不改模组自带文件，避免加载顺序不确定：

| 内容 | 数值 |
|---|---|
| 新事件 `gt_hardcore:blood_moon_boost` | 复用原版血月全部视觉/音效/睡不了觉/村庄围攻 modifier + `force_surface_spawning` |
| 怪物上限倍率 | **×4.0**（原版血月 2.25） |
| 刷怪距离 | **32 格**（原版血月 64，越小越贴脸） |
| 排期 | priority **5**（原版 0）、weight 25（原版 10）、最短间隔 3 夜（原版 4） |

日志验证（真实进世界后 EC2 原文）：

```
Lunar Event probability for "gt_hardcore:blood_moon_boost"
  was set by highest priority lunar event probability "gt_hardcore:blood_moon" with priority 5.
```

说明 EC2 已经把我们的排期/事件按高优先级接管了，血月夜就是 ×4 上限 + 32 格贴脸刷。

### 想调

- 还不够多：改 `event_modifier/bm_monster_cap.json` 的 `monster`（现在 4.0）
- 想要更贴脸：改 `event_modifier/bm_spawn_distance.json` 的 `monster`（现在 32）
- 血月来得太勤/太少：改 `event_probability/blood_moon.json` 的 `weight`（25）和 `min_nights`（3）
- 想连普通夜晚也刷地表：把 `tools/build-night-surface.mjs` 再跑一次（会重建 nightly 那套数据包）

---

## 4.1.3：普通夜晚也在地表刷怪

> 已被 4.1.4 取代：这个方向是"每晚都刷"，与"只有血月大量刷"的口径相反，数据包 `night_surface` 已删除。

### 为什么之前只有血月有地表怪

血月之所以地表满地怪，是因为它挂了 `enhancedcelestials2core:force_surface_spawning`
—— 这个 modifier 让刷怪直接忽略光照/月光判定，在露天地表强刷。
普通夜晚没有任何事件：EC2 的 `default` 事件 `modifiers` 是空的，只按原版规则刷，
而原版月光本身就会压掉大部分夜间地表刷怪名额，看起来就像"地表没怪"。

### 做法：给"每晚"排一个月相事件

新增数据包 `night_surface`：

| 文件 | 作用 |
|---|---|
| `gt_hardcore:night_surface` 事件 | 挂两个 modifier：`force_surface_spawning` + 怪物上限 ×1.5 |
| `event_probability/night_surface.json` | 权重 60（血月 10），几乎每晚都会被抽中 |
| `tags/.../lunar/event/moon.json` | 把新事件加进可排期标签 |
| `dimension_settings/overworld.json` | 把「事件之间至少隔 3 天」改成 **1 天** = 每晚都会排一个事件 |

**为什么不直接挂在 default 事件上**：EC2 的 `NaturalSpawnerMixin` 只查
`currentLunarEvent().forceSurfaceSpawning()`，**不查** `isEventActive()`，
而 `default` 在白天也会是"当前事件" —— 那样白天也会露天刷怪。走月相事件就只在夜里生效。

血月依然是更凶的那一晚（怪物权重 ×2.25、刷怪距离 64、睡觉被禁），不会被普通夜取代。

### 想改回去

- 只想让血月有地表怪：删掉 `global_packs/required_data/night_surface` 整个目录
- 嫌每晚太凶 / 想要更凶：改 `event_modifier/night_monster_cap.json` 里的 `multiplier`（当前 1.5）
- 嫌事件太频繁：把 `dimension_settings/overworld.json` 的 `min/max_days_between_all_events` 调回 3 / 98

---

## 4.1.2：选择框在两排之间移动（不再整排对调）+ 合成表体检

### 双排快捷栏改成"选择框换行"

`dualhotbar` 升到 1.2.0。

| 操作 | 效果 |
|---|---|
| 鼠标滚轮 | 在同排 9 格里移动选择框，滚过端点就**换到另一排**的同一侧 |
| 光标在上排时 | 只把**这一列**（背包 27+列 ↔ 快捷栏 列）对调，让上排那格的东西落进快捷栏可直接用；其它 8 列一格不动 |
| 光标回到下排 | 刚才那一列对调回去，两排内容恢复原样 |
| `1`~`9` | 原版行为；按下后光标自动回下排并放回被拉下来的那列 |

所以是「**选择框换行**」，不是整排翻掉。上排高亮时，那一格里显示的是你原来的手持物
（因为那一列已经对调过，物品在你手上）。

### 合成表体检（新增 303 条 / 魔改 28 条）

数据包里的配方全部过了一遍：

| 包 | 配方数 | 用途 |
|---|---|---|
| `recipe_skip` | 95 | 跳过引用了未安装模组物品的坏配方（占位） |
| `rail_recipes` | 82 | 铁路 / 列车配方 |
| `wireless_permod` | 56 | 无线三大件的分模组线路（`avaritia:shaped_table`） |
| `dimension_recipes` | 34 | 维度相关替代配方 |
| `wireless_nerf` | 28 | 无线系统的 `create:mechanical_crafting` 魔改（覆盖 AE2 / AE2WTLib / ExtendedAE / Mekanism / Storage Drawers / Waystones 的原配方） |
| `material_binding` | 8 | 材料互认 |

- 新增配方类型分布：89 条 `crafting_shaped`、56 条 `avaritia:shaped_table`、33 条 `crafting_shapeless`、1 条 `smelting`、1 条 `create:item_application`
- **魔改 28 条**全部是 `create:mechanical_crafting`，逐条覆盖上述模组的原始无线/传送配方
- 全部 303 个 JSON 可解析；游戏加载时 `Loaded 60523 recipes`、`Parsing error loading recipe` **0 行** ——
  说明每条配方引用的物品/标签都能在注册表里找到，配方是真能合出来的（不是"文件在但读不出来"）
- 引用到的物品/标签共 302 个，全部通过运行时校验

---

## 4.1.1：双排快捷栏改用滚轮，不占数字键

`dualhotbar` 升到 1.1.0（`dualhotbar-1.1.0.jar`，纯客户端 4 KB）。

### 现在的操作

| 操作 | 效果 |
|---|---|
| **鼠标滚轮** | 在快捷栏 9 格之间移动，和原版一样 |
| **滚到最右（或最左）再滚一格** | 上下两排**整体对调**一次，然后继续在那一排里滚 |
| `1`~`9` | 原版行为，只作用于**当前这条快捷栏** |

也就是：**只用滚轮就能翻遍 18 格**，滚到端点自动换到另一排。
上排本身不绑定数字键（数字键永远是"当前这条快捷栏"的 9 格，符合原版手感）。

### 实现

- 滚轮事件走 NeoForge 的 `InputEvent.MouseScrollingEvent`，取消原版默认滚动后自己处理
- 换排时对 9 列各发一次原版 `ClickType.SWAP` 容器点击（背包 27+i ↔ 快捷栏 i），服务端原生处理
- 选中格变化时补发 `ServerboundSetCarriedItemPacket`，保证客户端与服务端指向同一格
- 数字键改动选中格后，光标会自动跟过去（不会出现"滚轮跳格"）

### 界面

下排 = 原版快捷栏（背包 0~8），上排 = 背包第 27~35 格，画在**经验条上方**（`height-55`），
上方一行灰字提示「滚轮滚到两端 = 上下排互换」。

---

## 4.1.0：自研双排快捷栏（初版）

初版用的是 `Shift` + `数字键` 直接取用；4.1.1 已按需求改成纯滚轮，数字键回归原版。

### 之前为什么"两条只能用一条"

`Extended Hotbar` 和 Quark 的 `Hotbar Changer` 都是**换行**模型：只有一条真快捷栏
（`Inventory.selected` 0~8 这 9 个位置），另一排是备用，必须按 Z / R 换过来。
所以第二排永远"看得见、用不了"。

### 现在：自研客户端模组 `dualhotbar`

`dualhotbar-1.0.0.jar`（4 KB，纯客户端、进服务器也能用、不改任何背包数据）：

| 按键 | 效果 |
|---|---|
| `1`~`9` | 原版行为，选下排 |
| **`Shift` + `1`~`9`** | 把**上排第 N 格**的物品瞬间换到快捷栏第 N 格并选中，松手就能用 |
| 鼠标滚轮 | 原版行为（在下排 9 格内循环） |

实现方式：换格走原版自带的 `ClickType.SWAP` 容器点击（`button = 快捷栏序号`），
服务端照常处理；客户端立刻把 `selected` 指过去，并补发
`ServerboundSetCarriedItemPacket`，保证两边选中的是同一格。

代价：因为是**对调**，你把上排某格的物品拉下来，那一格原来的物品会被推上去——
这是原版背包语义下唯一可行的手感（18 格同时激活在原版里不存在）。

### 界面

两排都画出来：下排 = 原版快捷栏（背包 0~8），上排 = 背包第 27~35 格，
位置在**经验条上方**（`height-55`），不遮经验条、不压快捷栏。

### 本次变动

- 移除 `Extended Hotbar`（它的第二排和 Z 键由自研模组取代，jar 留在 `_disabled-mods`）
- Quark 的 `Hotbar Changer` 保持关闭（避免两套渲染打架）
- 实例与两个出货包都带上了 `dualhotbar-1.0.0.jar`

---

## 4.0.1：双排快捷栏到底怎么用（并关掉重复实现）

### 问题：两排都画出来了，但只有一排能用

`Extended Hotbar` 的机制是「**激活行 + 备用行**」：

- 下面那排是**真正的快捷栏**（背包 0~8 格）——数字键 1~9、滚轮、Q 掉落，全都作用在这 9 格上
- 上面那排画的是**背包第 27~35 格**，它只是显示，不是快捷栏，所以点不到、按数字键也选不中

也就是说：**同一时刻只有 9 格是"活的"**。这不是配置错了，是原版背包语义决定的——
物品要用，就必须待在快捷栏 9 格里。任何「双排都能用」的模组，本质都是**先换行/换格**。

### 那排紫色箭头：Quark 的 Hotbar Changer 画的

`Quark` 自带一个「Hotbar Changer」（`config/quark-common.toml` 的 `[management]`），
它也会画第二排快捷栏 + 一排向下箭头（提示你可以换行），**和 `Extended Hotbar` 完全重复**。
两套一起跑就是：两排被画了两次、换行逻辑互相打脸、箭头白占屏幕。

已在 `quark-common.toml` 里把 `"Hotbar Changer" = false` 关掉，只保留 `Extended Hotbar` 一套实现。

### 怎么用（改完的按键）

| 操作 | 效果 |
|---|---|
| `Z` | 上、下两排**整排对调**（`key_key.extendedhotbar.switch`） |
| **双击数字键**（如 `3` 3） | 只把这一格和对面那排同位置的格子**对调**（`enableDoubleTap = true`，本版新开） |
| `Shift` + 换行 | 无（`enableModifier` 保持关闭，避免误触） |

所以任何一件东西都能用：整排换用 `Z`，单格换用双击数字键。
想再回到「只有一排」就把 `config/extendedhotbar.toml` 的 `enabled` 改 `false`。

### 附：为什么不做「18 格同时激活」

原版快捷栏只有 9 个 active 槽位（`Inventory.selected` 0~8），
第 10~18 件物品再怎么画，用之前都必须先挪进这 9 格之一。
NeoForge 1.21.1 上也没有能做「18 格真并行」的现成模组
（Double Hotbar 只有 Fabric/Forge，没有 NeoForge 版）。
真要那种手感，只能自己写客户端模组，而且底层仍然是 swap——收益不划算，不做。

---

## 4.0.0：正式版（三处已知问题全部修掉）

### 一、95 条坏配方全部跳过，日志干净了

一大批食物附属的配方引用了**没装的模组**的物品（`crabbersdelight`、`casualnessdelight`、
`trailandtales_delight`、`rusticdelight`、`oaksdelight`、`brewinandchewin`、
`kaleidoscope_cookery/nether`、`justenoughbreeding`，还有 Create 附属各 1 条），
每次进世界 `RecipeManager` 都要抛 1700+ 行 ERROR。

模组本体不能动，所以改用数据包 `recipe_skip`：把这 95 个配方文件按同路径覆盖成
一条套了 `neoforge:conditions`（物品存在 → 恒假）的空配方，NeoForge 在解析前就把它们跳过，
报错归零。代价是这 95 条配方在主世界不出现——它们本来就做不出来，等于没有损失。

### 二、萤石不再稀缺

Mekanism 萤石每区块的尝试次数：普通脉 3 → **8**、埋藏脉 1 → **3**（单簇仍是 ≤4 格）。
按 83 区块抽样推算，从 4 块提到 30~40 块量级。

### 三、血月终于能在地表刷怪了

`InControl` 的 `seesky: true → deny` 规则和血月的「强制地表刷怪」是死对头：
InControl 在刷怪位置确认阶段就把地表否掉了，血月再使劲也刷不出来；
而 InControl 只有 `time` / `light` / `seesky` 这些条件，**没有月相条件**，
所以两者无法共存。

已撤掉这条 deny（原规则原样备份在 `config/incontrol/spawn.json.bak-seesky-deny`，
想恢复就把这份改名回 `spawn.json`）。现在：

- 普通夜晚：恢复原版地表刷怪 —— 想安全就点灯、围墙、睡屋里
- 血月：额外无视光照强制在地表刷（EC 的 `force_surface_spawning` + 怪物权重 ×2.25 + 刷怪距离 64）

### 四、老存档「网络协议错误」

3.9.0 期间定位并修掉的那个问题（详见下面 3.9.0 的「二·五」节）：
存档 1163 个区块的调色板里残留已卸载模组的方块，导致区块包自相矛盾 → 客户端断线。
已用 `scrub-world-blocks-1211.mjs` 清成空气并备份原 region。

### 五、版本号说明

3.9.0 → 4.0.0（主版本 +1）：世界生成玩法结构变了（原版矿重新启用 + 地质化），
并且动过存档数据（清残留方块），属于不兼容级改动。正式版无 beta/rc 后缀。

---

## 3.9.0：双排快捷栏 / 矿石地质 / 血月刷怪门控

### 一、快捷栏永久两行

装的 `Extended Hotbar 3.1.2`：`config/extendedhotbar.toml` 里 `enabled = true`，
`options.txt` 里把**展开键解绑**（`key_key.extendedhotbar.toggle:key.keyboard.unknown`），
所以一进游戏就是两行 18 格，不用再按什么键展开；Quark 原来那个「切换快捷栏行」也解绑了。

| 按键 | 作用 |
|---|---|
| `Z` | 上下两行互换（`key_key.extendedhotbar.switch`） |

两行 = 主快捷栏 9 格 + 背包第 27~35 格，格子是真实的，换行就是把两排物品对调，
不是把背包格子当快捷栏用 —— 关掉 mod 或换成单排时物品不会丢。

### 二、矿石地质系统

20 个原版矿的 `configured_feature` 全部改写（`ore_multiplier` 数据包），单簇 **4 格**
（原来是 1~9 格的大团），并按「什么岩出什么矿」绑死寄主岩石：

| 矿 | 寄主岩石 |
|---|---|
| 铁 | 花岗岩（侵入岩） |
| 铜 | 安山岩（喷出岩） |
| 金 | 闪长岩（侵入岩） |
| 煤 | 凝灰岩 + 石头 |
| 青金石 | 方解石 + 石头 |
| 红石 / 钻石 | 深板岩 |
| 绿宝石 | 石头 |
| 石英 / 下界金 / 远古残骸 | 下界岩（+ 黑石） |

原版矿总量同时 ×0.8，格雷的矿脉不动 —— 两边不会在同一块岩石里抢位置，
也不会出现「格雷脉里混原版碎矿」。

这里有个必须拨的开关：格雷自带 `removeVanillaOreGen: true`（`config/gtceu.yaml`），
意思是「原版矿一律不生成，全靠格雷矿脉」。这条一直是开着的，所以上面的地质化配置
写在数据包里却从来没跑过 —— 实际世界里挖到的原版矿全是废弃矿井之类结构带的。
现在已经把 `removeVanillaOreGen` 和 `removeVanillaLargeOreVeins` 都关掉：
格雷矿脉照常出，原版矿只作零碎点缀（单簇 ≤4 格、只长在指定岩石里）。

其它模组的矿按同一套逻辑收编（数据包 `ore_geology_mods`，单簇 1~4 格 + 降频）：

| 矿 | 模组 | 寄主岩石 | 频率变化 |
|---|---|---|---|
| 锌 | Create | 花岗岩 + 安山岩 | 每区块 8 次 → 4 次，单簇 12 格 → 4 格 |
| 铅 | Mekanism | 闪长岩 | 8 → 4，单簇 9 → 4 |
| 锡 | Mekanism | 安山岩 | 小脉 14 → 5；大脉（9 格）关闭 |
| 铀 | Mekanism | 深板岩 | 小脉 4 → 3、埋藏 7 → 3，单簇压到 4 |
| 萤石 | Mekanism | 花岗岩 + 方解石 | 普通 5 → 3、埋藏 3 → 1，单簇 13 → 4 |
| 晶质铀 | Powah | 深板岩 | 三档 6/3/8 → 2/1/3，深板岩版方块 |
| 钍 | Create New Age | 花岗岩 | 单簇 16 → 4 |
| 磁铁矿块 | Create New Age | 凝灰岩 | 15 → 4，单簇 4 |

盐不动：Mekanism 的盐是 `mekanism:disk`，替换水底的土/黏土，本来就不是岩石矿。

新生成区块实测（83 个区块的统计，寄主岩石按 6 邻块统计）：

| 矿 | 数量 | 主要寄主 |
|---|---|---|
| 煤 | 1133 | 石头 974 |
| 铜 | 431 | 安山岩 305 |
| 铁 | 410 | 花岗岩 289 |
| 红石（深板岩） | 486 | 深板岩 254 |
| 钻石（深板岩） | 300 | 深板岩 220 |
| 金（深板岩） | 266 | 深板岩 128 |
| 青金石 | 171 | 石头 112 |
| 锌 | 132 | 花岗岩 61 |
| 锡 | 152 | 安山岩 109 |
| 铀 | 545 | 深板岩 334 |
| 晶质铀 | 322 | 深板岩 256 |
| 钍 | 61 | 花岗岩 49 |
| 磁铁矿块 | 49 | 凝灰岩 41 |
| 萤石 | 4 | 花岗岩 3 |

### 二·五、老存档里的「网络协议错误」已修

**症状**：进世界或换区时客户端弹「网络协议错误」断线，日志里是
`ArrayIndexOutOfBoundsException: Index 16 out of bounds for length 16`
`at net.minecraft.world.level.chunk.LinearPalette.read`。

**真因**：不是世界生成、也不是新装的模组（那几个都逐个关过，错误照旧）。
是**存档里还留着已卸载模组的方块**——本包里 1163 个区块的调色板含：

| 方块 | 出现次数 |
|---|---|
| `mysticalagriculture:deepslate_prosperity_ore` 等 4 种神秘农业矿 | 14160 |
| `computercraft:monitor_normal` / `computer_advanced` / `turtle_normal` / `speaker` / `printer` | 45 |
| `advancedperipherals:chat_box` / `environment_detector` / `player_detector` | 15 |

服务端读区块时把这些无效项从调色板里丢掉，但方块索引还指着原位 ——
区块包发出去自相矛盾（调色板 16 项、索引到 16+），客户端解不出来就断线。

**处理**：`scrub-world-blocks-1211.mjs` 把这些调色板项换成 `minecraft:air`（索引不动、
区块结构不动，只是那几格变成空气），重写了 7 个 region、1163 个区块。
原始 region 备份在 `saves/_备份-生存测试-region-2026-10-21T12-33-02`。
清理后重扫「无效方块 0」，进世界实测：调色板错误 0、Recoverable errors 0、断线 0。

### 三、锇矿按格雷风格重做

Mekanism 自带的锇自然生成整条关掉（`ore_gt_integration` 数据包里的 biome_modifier 置空），
换成一条稀有的自定义脉：单簇 12 格、稀有度 1/25、只在 y −56~0，大约每区块 0.5 块。
这样锇既不跟格雷的脉冲突，又不会满地都是。

### 四、血月与地表刷怪

- `Enhanced Celestials` 全套（Core + Default Lunar Events + Shaders）装上，血月/月相事件生效。
- ~~`InControl` 规则 `[{dimension: minecraft:overworld, seesky: true, result: deny}]`
  —— 暴露在天空下的方块面不刷怪，逼你睡进洞里/盖房顶~~ **（4.0.0 已撤掉，见上面对应小节：
  这条规则会把血月的强制地表刷怪一并否掉，两者没法共存）**。

### 五、模组清单整理

- 272 个 jar / 272 个 modid，**零重复**（cupboard 4.1/4.2、FTB Quests ×2、FTB Teams ×2 已清）。
- 新增性能模块：`Hassium`（区块压缩传输）、`HDD 模式`（机械硬盘读取优化）、
  `fastasyncworldsave`（异步存档）、`Extended Hotbar`。
- Citadel 换成非官方移植版 2.7.5（官方版与 Alex's Mobs 的 API 不兼容，进游戏直接
  `AbstractMethodError`）；`ScalableLux` 与 `sable` 声明不兼容，已移除。
- 依赖审计：272 个 jar 的 `neoforge.mods.toml` 全量核对，缺失 required 依赖 0 处、
  触发不兼容区间 0 处。

### 六、材质包（公开版 / 友人版差异）

公开版启用 6 个可自由分发的资源包；**付费订阅内容一律不进公开包**
（零雾构想 v5003 整包、新版 Emoji+ v2.2 / MCsans+ v4.2 只在本地）。

> 5.0.1 订正：授权复查后，`Emoji+ v2.2`、`MCsans+ v4.2` 的作者仓库与包内 LICENSE 均为 **MIT**，
> 属可自由分发，已进公开包；零雾构想整包仍只在友人版。反向地，`Dramatic Skys Demo`、
> `LowOnFire` 为「保留所有权利」，已从公开包撤出。

友人版额外带 19 个零雾构想外观模块，默认启用 16 个；
`无缝玻璃 100%`、`无缝玻璃 常规`、`矿物 关闭发光` 这 3 个跟已启用的版本抢同一批贴图，
随包发出但默认关闭，想要就去资源包界面切。

---

## 3.8.0：任务书装进实例 + 中文搜索

### 一、「任务书没搬过来」的真因

你的直觉是对的，但原因不是书旧 —— 而是**实例里根本没有任务书目录**。

排查结果：

| 位置 | 状态 |
|---|---|
| 实例 `config/ftbquests` | **不存在** |
| 出货源 `overrides/config/ftbquests` | 有完整任务书 |
| 世界存档里的 `ftbquests` | 有（但那只是进度数据，没有书可读） |

也就是：任务书一直在出货源里、打包时也带上了，**但从没同步进实例**，
所以游戏里打开任务书是空的。

已把 29 个文件装进实例：`data.snbt` + `chapter_groups.snbt` + **26 个章节** + 1 个奖励表。

### 二、格雷深空那本书 —— 就是它，而且还多了 3 章

逐文件 SHA256 比对，`格雷深空 · GregTech Deep Space` 的任务书 23 个章节与当前包的
**逐字节完全相同**，而当前包多出 3 章：

| 多出的章节 | 内容 |
|---|---|
| `1B2113CAE7F62B75` | 空间存储（「把一整片区域装进一块磁盘」） |
| `710A12DC991643D4` | 蒸汽轮机（「让蒸汽推动叶片，第一次把热变成旋转」） |
| `F02F39D824A6D07D` | 矿石富集（「把矿石富集一遍，产量立刻翻倍」） |

所以**不需要搬** —— 当前书 = 格雷深空那本 + 3 章，更全。

任务书的 7 个分类组：欢迎来到异界深空 / 机械动力 / 通用机械 / 格雷科技 / 沉浸工程 / ae2 / 归乡！

### 三、修掉一处过期命名空间

ExtendedAE 旧版物品命名空间是 `expatternprovider`，当前版本改成了 `extendedae` ——
任务书里还留着旧 ID，导致 3 个任务物品不认。

已把 `expatternprovider:` 全部改为 `extendedae:`（实例与出货源同步，各 2 处对上）。

`ex_crafting_terminal` 这个物品在新版 ExtendedAE 里**已被删除**，只有
`pattern_terminal_upgrade`，所以这 1 处无法修复。

### 四、还剩 24 处坏引用（需要你决定）

任务书是为另一个整合包写的，引用了 6 个**本包没有的模组**：

| 缺失模组 | 坏引用 | 落点 |
|---|---|---|
| `powergrid` | 10 处 | 「电力时代」整章 |
| `ftbfiltersystem` | 6 处 | 获取原木 / 安山岩 / 获取第一块锇 |
| `immersiveengineering` | 3 处 | 蒸汽锅炉 / 已完成 |
| `create_nuke` | 3 处 | 核燃料 |
| `gtna` | 1 处 | 分子装配室 |
| `createnuclear` | 1 处 | 核燃料（图标） |

这些处的表现是：任务要求里显示空白/缺失物品，交不了任务。

两条路：
1. **装上这 6 个模组**（沉浸工程、Power Grid、Create Nuclear、FTB Filter System、GTNA 等），
   任务书立刻完整 —— 但会明显改动整合包内容，且需要逐个验兼容
2. **删掉这几章的坏任务**，保留其余 —— 不动模组列表

目前**没动**，等你决定。

### 五、中文搜索已加

**JustEnoughCharacters 4.5.30** —— 在 EMI 和创造栏搜索里可以直接打拼音或首字母找中文物品
（如 `tiekuai` → 铁块）。自带 PinIn-1.6.0 依赖，已随包出货。

### 六、Almost Unified（待你确认）

我先按「兼容性分类 = 跨模组材料互认」装上了 **Almost Unified 1.21.1-1.4.2**，
它把各模组重复的资源（铜锭/锡锭等）归为同一材料。

但它的配置层是「每种材料哪个模组胜出」，**没有可命名的分类库**，
所以你说的「分类库按拼音命名」在它这里落不了地。如果这不是你要的，说一声我摘掉。

### 七、网络提示

打包时 `api.modrinth.com` 和 `cdn.modrinth.com` 都连不上了（系统代理当前是关闭状态，
配置里指向 `127.0.0.1:7897`）。所以这一版新加的两个模组**改为随包内嵌出货**
（`overrides/mods`，共 0.53 MB），不走 CDN 下载。网络恢复后可以改回索引方式。

> 顺带：日志里那些 `PKIX path building failed` / SSL 报错也是同一个原因
> —— 模组联网查更新时走了不通的路径，与游戏本身无关。

### 八、验证

- 交付包 1925 条目、反斜杠路径 0、非 ASCII 名 0
- 任务书 26 章 + 7 个分类组，实例与出货源逐字节一致
- 上一轮干净启动已验证 JEC + Almost Unified 可进主菜单，**0 ERROR / 0 崩溃**

---

## 3.7.1：消掉 Amendments 的 EBE 警告

进游戏会在聊天栏看到这条红字：

> [Amendments] 检测到 Enhanced Block Entities。在你关闭 EBE 自身配置中的相应选项之前，
> 告示牌会渲染错误，悬挂告示牌也不会摆动。

### 先说结论：其实是误报

把两个模组都反编译查了一遍，**实际并不存在这个冲突**。

**EBE 这边**（`EnhancedBlockEntities.load()`）：

```java
if (CONFIG.renderEnhancedSigns) {
    EBESetup.setupSigns();
    EBESetup.setupRRPSigns();
}
```

而本包的 `enhanced_bes.properties` 里 `render_enhanced_signs=false`，
所以 `setupSigns()` **从来不会被调用** —— EBE 根没有接管告示牌。

> 顺带说明：`sign_text_rendering=smart` 这一项容易让人误会。
> 它只在告示牌增强开启时才起作用，控制"从多远开始由 EBE 原生渲染文字"
> （可选值只有 smart / all / most / some / few，**没有 off**）。
> 增强关着的时候它就是死配置。

**Amendments 这边**（`AmendmentsClient`）：触发条件是

```java
if (CompatHandler.ENHANCED_BLOCK_ENTITIES) {   // 只判断"EBE 装了没"
    ClientHelper.addClientLoginCallback(...warnAboutEnhancedBlockEntities);
}
```

而那个 warning 方法本身**只检查 Amendments 自己的开关**，完全没读 EBE 的任何配置：

```java
if (ClientConfigs.NO_EBE_WARN.get()) return;   // 开关打开就静默
... displayClientMessage(message.amendments.ebe_warning, false);
```

**也就是：只要 EBE 装着，它就无条件弹一次，与 EBE 配置无关。** 这是它的设计缺陷。

### 修法

既然没有实际冲突，正确做法是关掉这个提醒，而不是去动 EBE 的告示牌设置
（那本来就已经关了）。

`config/amendments-client.toml`：

```toml
[general]
	#Disables the chat warning shown when Enhanced Block Entities is installed
	no_enhanced_block_entities_warn = true      # 原来是 false
```

实例与出货 overrides 两边都已改。

### 关于告示牌的实际状态

| 模组 | 负责什么 | 状态 |
|---|---|---|
| Enhanced Block Entities | 告示牌增强（原生渲染文字） | **关**（`render_enhanced_signs=false`） |
| Amendments | 告示牌像素一致模型、悬挂告示牌摆动、文字亮度 | **开**（`pixel_consistent=true`） |

分工清晰，不会打架。悬挂告示牌能不能摆动由 Amendments 决定，与 EBE 无关。

### 验证

- 配置写入后启动：**值保持 `true`，未被 NeoForge 改写**
- **0 ERROR / 0 FATAL / 0 崩溃**，已进主菜单
- Amendments 与 EBE 均正常加载（`Amendments 1.21-2.1.10` / `Enhanced Block Entities Reloaded 0.13.2`）

---

## 3.7.0：移除计算机模组，修好一个模组报错

两件事：删掉带「电脑」的那个模组，以及修掉一个模组在日志里刷的错误。

### 一、移除 CC: Tweaked + 高级外设

| 文件 | 大小 | 说明 |
|---|---|---|
| `cc-tweaked-1.21.1-forge-1.120.2.jar` | 3053 KB | ComputerCraft（计算机、海龟机器人） |
| `AdvancedPeripherals-1.21.1-0.8.2a.jar` | 1642 KB | 高级外设 |

高级外设**硬依赖** CC（`type="required"`），所以必须一起删。
另外两个模组对 CC 只是 `optional` 依赖，不受影响：

- `create-new-age` — optional
- `createaddition` — optional

模组数 **240 → 237**。

#### 连带清理

| 项 | 处理 |
|---|---|
| 数据包标签 | 检查后**无引用**，无需改动 |
| FTB 任务正式章节 | **0 处引用**（旧版任务书备份里的引用本来就不出货） |
| Jade 配置 | 清理 2 处：`jadeaddons.computercraft` 插件块、`computer_id` 排序项 |
| 语言包 | 清理 27 个死键（其中 24 个是我上一轮刚做的「海龟→电脑」覆盖 —— 模组都删了，翻译自然作废） |
| 高级外设说明书 | 删除资源包里的 `assets/advancedperipherals`（24 个手册文件） |

### 二、修掉 iris-flywheel-compat 的加载错误

日志里一直有这么一条 ERROR：

```
[ERROR] [ModFile/LOADING]: Access transformer file accesstransformer.cfg provided by mod irisflw does not exist!
```

#### 根因（不是文件缺失）

文件其实一直在 jar 里，路径是 `META-INF/accesstransformer.cfg`：

```
protected-f net.minecraft.client.renderer.ShaderInstance MODEL_VIEW_MATRIX
```

但模组的 `mods.toml` 写的是：

```toml
[[accessTransformers]]
file="accesstransformer.cfg"          # 少了 META-INF/ 前缀
```

NeoForge 按 **jar 根目录**解析这个路径，自然找不到。jar 里还留了个
`neoforge.mods.toml_backup`，备份里是同一个错误写法 —— 是作者打包时的笔误，不是我们这边的问题。

#### 这不只是日志难看

这个访问转换器把 `ShaderInstance.MODEL_VIEW_MATRIX` 从 `final` 改成可写。
模组要靠它改写投影矩阵 —— **AT 没生效意味着这功能一直是失效的**，
属于潜在渲染 bug，不只是刷一行错误。

#### 修法

把 `mods.toml` 里的路径补成 `META-INF/accesstransformer.cfg`，重新打包 jar。

因为改动后 jar 的 sha1 变了，不能再从 Modrinth CDN 下载（否则启动器会按旧 hash
下原版把我改的覆盖回去）。所以：

- 这份补丁 jar **改走 `overrides/mods/` 出货**
- 同时把它从 `modrinth.index.json` 里移除（索引 237 条）

打包时校验过：92 个条目、76 个 `.class`、嵌套的 `neoforge.jar`（880415 字节）完整无损。

### 三、验证

- **`accesstransformer` 报错消失**（旧日志有，新日志 0 条）
- **0 ERROR / 0 FATAL / 0 崩溃**，已进主菜单（`Game took 320 秒`）
- 日志中**无任何** `computercraft` / `advancedperipherals` 残留加载
- 资源包 328 → **326**（少掉两个模组的资源）
- 交付包 1925 条目、反斜杠路径 0、非 ASCII 名 0

### 四、说明

- 上一轮做的「海龟 → 电脑」译文已随模组一起移除（模组删了，那 24 条覆盖成了死键，已清）
- 移除的两个模组留在 `E:\gt-hardcore\_disabled-mods`，要恢复可取
- 关于「海龟」这个译名：它其实是 **CC: Tweaked 自己官方中文**的译法
  （`block.computercraft.turtle_normal = 海龟`，而 `computer_normal = 计算机`），
  不是我们翻错。不过模组既然删了，这点也就无关了

---

## 3.6.0：移除神秘农业

按你的要求删掉了神秘农业。不是简单删 jar —— 它牵连到前置库和自定义数据包，一并处理了。

### 删了哪些

| 文件 | 大小 | 说明 |
|---|---|---|
| `MysticalAgriculture-1.21.1-8.0.28.jar` | 2.22 MB | 本体 |
| `MysticalAgradditions-1.21.1-8.0.15.jar` | 0.30 MB | 它的附属（神秘农业进阶） |
| `Cucumber-1.21.1-8.0.16.jar` | 0.26 MB | 它的前置库 |

模组总数 **243 → 240**（另有 1 个包内自建 mod 走 overrides，合计 241 个 jar）。

删前先做了依赖分析，确认：**没有任何其他已装模组依赖这三个 modId**，
所以不需要连带移除别的东西。三个 jar 移到了 `E:\gt-hardcore\_disabled-mods`，要恢复随时可取。

### 关键：数据包里的 144 处引用

这才是真正的风险点。本包有个 `material_binding`（跨模组材料互认）数据包，
里面大量标签引用了神秘农业的物品 —— 一旦模组删了而引用还在，就是**悬挂引用**，
轻则标签损坏（"标签损坏"、配方失效），重则像之前那样炸世界。

审计结果：**24 个标签文件、286 条引用**，其中这些最集中：

| 标签 | 删前 | 删后 |
|---|---|---|
| `c:tools/melee_weapon` | 49 条 | 1 条 |
| `c:armors` | 24 条 | **0 条**（清空） |
| `c:tools` | 28 条 | 8 条 |
| `c:tools/ranged_weapon` | 14 条 | 2 条 |
| `c:ores/inferium`、`c:ores/prosperity` | 各 4 条 | **各 0 条**（清空） |

处理方式：**删掉引用条目，但保留文件本身**（`values` 留空数组）。
不删文件是因为别的标签可能用 `#c:armors` 这种子标签形式引用它 —— 文件存在比不存在更安全。

改完逐个校验：**1176 个标签 JSON 全部合法，0 个损坏**。

> 顺带说明：包里本来就有 442 个空标签（对应未安装模组的作物/水果标签），
> 那是之前就存在的正常状态，一直运行无碍。这次新增清空的是 5 个。

### 一个差点漏掉的坑

数据包的完整引用其实有 **146 处**，第一次清理只处理了 144 处 —— 漏掉的两个是
`c:seeds` 里的 `"#mysticalagriculture:seeds"`，它是以 `#` 开头的**子标签引用**，
不是普通物品 ID，我的过滤条件一开始没覆盖。补上后重新校验才清干净。

### 另一个坑：出货目录和实例是两份

`E:\dsh-pack\overrides\` 才是交付包的源，实例里的改动**不会自动同步过去**。
如果只改实例，出货包会带着旧的 144 处引用，装了整合包的人反而会出问题。
已把 13 个改过的标签文件逐字节同步到 overrides，并复核确认无残留。

### 验证

- 启动 **0 ERROR / 0 FATAL / 0 崩溃**，已进主菜单（`Game took 318 秒`）
- 日志中**无任何** `mysticalagriculture` / `Cucumber` 残留加载
- **无标签报错、无配方报错**
- 交付包 1948 条目，反斜杠路径 0，非 ASCII 名 0
- 索引 240 条（原 243，减 3）

### 关于旧版本的归档

桌面 `gt-hardcore\` 目录里的 3.5.1 包已自动移进 `_归档-gt-hardcore\`，
现在该目录只保留当前版本（3.6.0）。

---

## 3.5.1：汉化补齐到 100%（补翻译包，不动英文）

3.5.0 做到了 98.08%，剩下的 1396 个键这一版全部补齐 —— **现在是 100%**。

### 只补中文，英文原封不动

这一版的做法和语义要先说清楚，因为容易误会：

- 语言包只往 **`zh_cn.json`** 里加键，**没有改任何 `en_us`**
- **游戏语言为简体中文 → 显示中文；切成英文或任何其他语言 → 显示模组原版英文**
- 包里除 `en_us.json`（3 条，是给我自建的三个饰品栏补英文名，属于"补"不是"改"）之外，
  **没有任何其他语言文件**，不会污染 `zh_tw` / `ja_jp` / `en_gb` 等

这是 Minecraft 语言文件的逐键合并机制：高优先级包只覆盖它自己定义的键，
其余键仍来自模组自带的语言文件。所以不会出现"只有中文"的情况。

### 补了什么

| 批次 | 内容 | 键数 |
|---|---|---|
| J1 | productivetrees / inventoryprofilesnext / pointblank / create / ad_astra 等 18 个命名空间 | 466 |
| J2 | environmental / mcwpaths / atmospheric / kaleidoscope_nether / createaddition 等 20 个 | 465 |
| J3 | ftbquests / createrailwaysnavigator / mcwfurnitures / ldlib2 / upgrade_aquatic 等 21 个 | 465 |

合计 **1396 键 / 59 个命名空间**，语言包从 10136 键增至 **11532 键**。

### 实测覆盖率：100.00%

按 Minecraft 实际合并逻辑（模组自带 + CFPA + 本包，逐键取最高优先级）逐命名空间统计：

| | 3.5.0 | 3.5.1 |
|---|---|---|
| 命名空间总数 | 198 | 198 |
| **100% 汉化** | 138 | **198（全部）** |
| 总键数 | 72,777 | 72,777 |
| 已覆盖 | 71,381 | **72,777** |
| **总覆盖率** | 98.08% | **100.00%** |

### 翻译时避开的几个坑

1. **占位符顺序不能动**：`waystones` 的冷却提示原文是纯 `%d`/`%s`，
   Minecraft 用 `String.format` 按位置取值 —— 改成 `%1$d` 形式或调换顺序会在运行时抛类型错误。
   所以保持了原顺序，用"…已加入冷却…"这类语序折中。
2. **源文为空就留空**：有 13 个键（`create` 的 9 条示意图说明、`entity_texture_features` 的 4 条间距键）
   英文原文本身就是空串，译文保持空串，没有硬塞字。
3. **保留英文的键都是有理由的**：唱片按原版规矩保留"艺人 - 曲名"（如 `RENREN - Fox`）、
   画作作者是艺名、拉丁学名 `Maclura pomifera`、
   `createrailwaysnavigator.moin` 是德语问候彩蛋（译出就没梗了）、创造物品栏标签用模组名。

### 顺手发现的上游问题（未擅自修改）

- **`ftbquests` 把两个按钮的文案写反了**：`add_line` 的英文是 "Insert Image"、
  `add_image` 是 "Insert Line"。我按各自英文值直译，没有互换 —— 若要修正需对调这两个中文值。
- `productivetrees` 现有的中文翻译有明显机翻残留（"Finger黄绿"、"星Anise"、"金Delicious苹果"、
  "板条箱of扁桃"）。这次补的 tag 标签用了规范中文（指橙、八角、西黄松、金冠苹果、桑橙），
  并统一修正 cherry 误译樱花→樱桃、crepe myrtle→紫薇。**旧的方块名未改动**，
  所以这批 tag 与旧名的用词不完全一致。

### 验证

- 语言包 **11532 键**，UTF-8 无 BOM，`pack_format: 34`
- 全部分片条目通过键集合逐键校验（无漏键、无多余键）
- 占位符 `%s`/`%d`、`§` 颜色码、`\n` 换行数量与原文一致
- 3 本 Patchouli 手册（52 文件）完好
- 交付包 1948 条目，反斜杠路径 0，非 ASCII 名 0

---

## 3.5.0：补齐模组汉化（含手册）

这一版做的是**汉化补全**。先说结论：**AE2 的指导书本来就已经是完整中文**，不需要我做；
真正缺的是另外一批模组和几本手册。

### 一、先测清楚，再动手

不是上来就翻。先做了三层普查，避免重复劳动：

1. **语言文件普查**：扫 244 个 jar，看每个模组有没有自带的 `zh_cn.json`、`en_us` 有多少键
2. **已有中文来源盘点**：你装的 CFPA 中文包（`Minecraft-Mod-Language-Modpack`）覆盖了 **1092 个命名空间**，
   还有 **140 个模组自带中文**
3. **手册体系分别核查**：GuideME（AE2 系）和 Patchouli（神秘农业/女仆等）是两套完全不同的系统

普查结果：**45 个模组存在中文缺口**（34 个完全没中文 + 11 个有中文但残缺），合计约 6000 键。

### 二、AE2 指导书：本来就是完整中文

反编译 GuideME 的 `LangUtil.stripLangFromPageId` 确认了译文机制：

```java
if (path.charAt(0) != '_') return pageId;        // 必须以下划线开头
String token = path.substring(1, idx);           // 取出 "zh_cn"
if (validLanguages.contains(token))
    return pageId.withPath(path.substring(idx + 1));   // 剥掉 _zh_cn/ 前缀
```

也就是 `assets/<ns>/ae2guide/_zh_cn/<页面>.md` 覆盖英文原页。按这个机制逐页测量：

| 手册 | 英文页 | 已译 | 覆盖率 |
|---|---|---|---|
| **ae2**（应用能源 2 本体） | 125 | 125 | **100%** |
| extendedae | 46 | 46 | **100%** |
| ae2wtlib | 7 | 7 | **100%** |
| ae2cs（晶体科学） | 32 | 32 | **100%**（模组自带 `_zh_cn`） |
| megacells | 7 | 7 | **100%**（模组自带 `_zh_cn`） |

**五本 AE2 系手册全部 100% 中文，A 键都不缺。** 你打开游戏看到的中文指导书是完整的。

> 附带查出一个假的"缺陷"：`ae2cs` 的 `_zh_cn` 里有 4 个 0 字节文件
> （`ender_linker` / `mirror_linker` / `resonating_linker` / `resonating_memory_card`），
> 但它们的**英文原文同样是 0 字节** —— 是作者自己留的占位页，不是翻译缺失。

### 三、真正做的工作

#### 语言文件：10136 键

分两轮，用 9 个并行任务翻译 + 1 个程序化生成：

| 批次 | 内容 | 键数 |
|---|---|---|
| A | dndecor（Design n' Decor，最大单块） | 905 |
| B | create_extra_casing / rechiseledcreate / do_a_barrel_roll | 655 |
| C | sable / mnwe / tectonic / upgraded_chests / dragonlib / bettermineshafts | 577 |
| D | 24 个小模组（jadeaddons / balm / fusion / inventorysorter 等） | 308 |
| E | **rechiseled 装饰方块形态名（程序化生成）** | 2508 |
| F | architects_palette / bookshelf / culturaldelights / ftbchunks / ftbultimine | 927 |
| G | minersdelight / particle_core / particular / sereneseasons / torchmaster | 246 |
| H | oaksdelight / ends_delight / mynethersdelight / craftingtweaks / zeta 等 | 289 |
| I | moonlight / openpartiesandclaims / amendments | 811 |

**关于 E（rechiseled 2508 键）**：这些是装饰方块形态名，英文结构是
`[修饰语] [材质] [图案]`（如 "Polished Cut Andesite Stairs"）。词表有限，
所以没用 LLM，而是**写术语表程序化生成**：482 个材质词 + 62 个图案词 + 64 个修饰语，
按"最长匹配"拆解后再拼接。最终 **2508/2508 全部命中，0 个拆解失败**。

顺带修正了上一版遗留在包里的 1673 条旧译文词序 —— 之前是"安山岩磨制切制楼梯"（材质在前），
现在改成"磨制切制安山岩楼梯"，与 **Minecraft 原版"修饰语在前"的命名规范一致**
（对照原版"磨制安山岩楼梯"）。

#### 术语对齐：跟着各自的官方中文走

翻译过程中发现一个真实冲突：**Create 官方中文和 Rechiseled 官方中文用词不同**。

| 词 | Create 官方 | Rechiseled 官方 |
|---|---|---|
| shaft | **传动杆** | — |
| andesite | **安山**（安山机壳） | **安山岩**（安山岩工字砖） |

所以**分别对齐**：`create_extra_casing` 改跟 Create 用"传动杆/安山"
（122 条，如"红色安山传动杆箱"），`rechiseled` 系列跟 Rechiseled 用"安山岩"。
这样游戏里同一样东西不会出现两种叫法。

其余术语也全部对照官方 `zh_cn.json` 而不是凭记忆：皓蓝石、绯红岩、赭金砂、辉绿岩、
焦黑熔渣、齿轮箱、流体管道箱、烈焰人燃烧室、背罐、装置、护目镜……

#### Patchouli 手册：3 本

| 手册 | 情况 | 处理 |
|---|---|---|
| **Advanced Peripherals**（高级外设） | JSON 里是字面英文 | ✅ 已译（24 文件 / 71 字段） |
| **RFTools Base** | JSON 里是字面英文 | ✅ 已译（15 文件 / 52 字段） |
| **Productive Trees**（多产树木） | JSON 里是字面英文 | ✅ 已译（13 文件 / 83 字段） |
| touhou_little_maid（拖拖女仆） | **值全是 i18n 键，模组自带中文已完整** | ⏭ 跳过 |
| mysticalagriculture（神秘农业） | **值全是 i18n 键，模组自带中文已完整** | ⏭ 跳过 |

后两本跳过是有意的：它们的手册 JSON 里写的不是英文句子而是翻译键
（如 `book.mysticalagriculture.category.basics.name`），真正的文本在模组语言文件里，
**而那两个模组的中文本来就完整**。给它们做覆盖包不但没用，反而会在模组日后更新官方译文时
把旧译文顶住不放 —— 是负收益。

### 四、实测覆盖率

按 Minecraft 的实际合并逻辑（模组自带 + CFPA + 本包，逐键取最高优先级）逐命名空间统计：

| | 效果 |
|---|---|
| 命名空间总数 | 198 |
| 100% 汉化的命名空间 | **138 个** |
| 总键数 | 72,777 |
| 已覆盖 | 71,381 |
| **总覆盖率** | **98.08%**（上一版 96.57%） |

**所有"完全无中文"的模组已全部补齐**。剩下 60 个未满 100% 的都在 73%–99%，
属于**上游官方中文落后于英文**（模组更新了英文条目但没同步更新中文翻译包），
不是本包遗漏 —— 例如 `environmental` 73.5%、`ftbquests` 83.5%。

### 五、验证

- 语言包 **10,136 键**，UTF-8 无 BOM，`pack_format: 34`
- 55 个分片条目全部通过键集合逐键校验（无漏键、无多余键）
- 所有占位符 `%s`/`%d`、`§` 颜色码、`\n` 换行、`$(...)` 手册宏 数量与原文一致
- Patchouli 52 个 JSON 全部可解析
- 启动 **0 ERROR / 0 FATAL / 0 资源包剔除**，已进主菜单
- 交付包 1948 条目，反斜杠路径 0，非 ASCII 名 0

### 六、已知的上游问题（不是本包引入）

- `amendments` 的火把/支架尺寸说明，英文原文两条都写成"Size lanterns"（复制粘贴遗留）
- `advancedperipherals` 的 memory_card 页指向一个不存在的 `ar_goggles` 条目（英文原版即断链）
- `mysticalagriculture` 的精华熔炉条目引用了单数键，而语言文件里是复数 —— 英文环境下会显示原始键

---

## 3.4.0：新增 5 个附属模组

上一版只做了优化，这一版补上你要的「附属 mod」。全部经过依赖预检 + 实机启动验证。

| 附属模组 | 版本 | 挂在哪个主模组 | 作用 |
|---|---|---|---|
| **Create Jetpack** | 5.2.1 | 机械动力 | 升级背罐，用压缩空气飞行 |
| **Create: Enchantment Industry** | 2.5.4b | 机械动力 + Dragons Plus | 附魔工业自动化（附魔、经验液化） |
| **Design n Decor** | 2.2b | 机械动力 | 一整套机械动力风格的装饰建筑方块 |
| **AE2 Crystal Science** | 1.21.1-1.2.1 | 应用能源 2 | 晶体科技扩展 |
| **Oak's Delight** | 1.0.9 | 农夫乐事 | 橡木主题食物扩展 |

### 依赖预检（这是 Graphene 教训的产物）

装完先做静态扫描：解析全部 244 个 jar 的 `mods.toml`，收集 322 个 modId，
再逐个核对新附属的**硬依赖**是否都在：

```
create_jetpack            -> kotlinforforge ✓  create ✓  flightlib ✓（自带 jarjar）
create-enchantment-industry -> create ✓  create_dragons_plus ✓
Design-n-Decor            -> flywheel ✓  ponder ✓  create ✓
ae2cs                     -> ae2 ✓
oaksdelight               -> farmersdelight ✓
```

同时做了 **JPMS 重复包探测**（就是 Graphene 崩掉的那个机制）：没有任何包被两个 jar
同时提供 → 不可能再出现 `ResolutionException`。

> 预检脚本本身也被这次实战修正了一处：它最初只认 `type = "required"`，
> 漏掉了老式 `mandatory = true` 写法（`create_jetpack` 的 KFF/Create 依赖正是这种），
> 已补上两种写法都识别。

### 主动排除的两个风险项

| 候选 | 为什么没装 |
|---|---|
| **GCYR**（格雷太空扩展） | 最新版是 2024-09 的 `mc1.21.1-0.2.4`，对不上本包的 GTCEu `7.0.2`，装上去大概率加载失败 |
| **Mekanism Covers** | 最新版是 2025-01 的 `1.3-BETA`，一年半没更新，不值得冒险 |
| **Vegan Delight** | 硬依赖 `recipe-modification` 库未安装，为一个小食物扩展多引一个前置不划算 |

### 实测验证

- 244 个模组全部加载，**0 ERROR / 0 FATAL**
- 5 个新附属 + `flightlib` 全部被 NeoForge 识别
- 资源包 **331 个**全部加载（比上版多 6 个，新附属自带的 mod 资源也进来了）
- **0 条不兼容剔除**，5 个自制/中文包全在
- 无新增崩溃报告
- 已进主菜单，`Sound engine started`

> 启动耗时约 **328 秒**（244 个模组烘焙模型），首次启动慢是正常的，之后有缓存会快。
> 如果你觉得太慢，可以装个「启动加速」类模组，或让我把 `Design n Decor`（6 MB 装饰方块）
> 摘掉——它是最占烘焙时间的一个。

---

## 3.3.0：修好「贴图消失」+ 一批性能优化

这一版解决了一个**真实存在、且反复发生**的故障：资源包被游戏静默剔除 →
你看到的就是「贴图消失」。同时加了 6 个优化模组。

### 一、贴图消失的真正原因（已定位，非猜测）

**现象**：`resourcepacks/` 目录里包都在，但游戏里贴图没了，且 `options.txt`
的 `resourcePacks` 列表被清空到只剩中文语言包。

**根因**：`pack.mcmeta` 的 `pack_format` 版本号不对。

Minecraft 1.21.1 要求 **`pack_format: 34`**。而包里带的这些资源包是 1.20.1 时代的
产物，格式号是 **15**（`Quark Programmer Art` 甚至是 8）：

| 资源包 | 原格式 | 修正后 |
|---|---|---|
| Better-Leaves-9.6.zip | 15 | 34 |
| Default-Dark-Mode-1.20-2023.7.0.zip | 15 | 34 |
| Dramatic Skys Demo 1.5.3.36.6.zip | 15 | 34 ⚠ 5.0.1 已因授权撤出 |
| Fast Better Grass.zip | 15 | 34 |
| FreshAnimations_v1.10.4.zip | 15 | 34 |
| LowOnFire-v26.2.zip | 15 | 34 ⚠ 5.0.1 已因授权撤出 |
| Quark Programmer Art.zip | 8 | 34 |

**游戏对格式不匹配的包是「静默剔除」**——不报错、不弹窗，直接从已启用列表里删掉，
并把变更写回 `options.txt`。所以你每次开游戏都发现贴图丢了，却找不到原因。

更麻烦的是：一旦剔除触发了资源包恢复流程并崩溃，恢复逻辑会把**整个列表**重置，
连格式本来正确的自制包（`gt-hardcore-title` / `-curio` / `-lang`、发光矿石）
也一起被踢出去。

**修法**：用自写的 ZIP 条目级重写器（`rewrite-pack-format.mjs`）把 7 个包的
`pack_format` 统一补到 34，条目结构原样保留、正斜杠路径、UTF-8 标志位不变。
修完后经 `.NET ZipFile` 独立复核，条目完整可读。

> v1.20.1 的贴图/模型资源在 1.21.1 上加载是安全的，格式号只是兼容性门槛，
> 补上去即可正常工作。

### 二、性能优化：新增 6 个模组

| 模组 | 作用 |
|---|---|
| **MoreCulling** 1.0.10 | 方块面剔除、树叶、告示牌文字、云、雨、画、物品展示框 LOD |
| **BadOptimizations** 2.4.1 | 非渲染向优化：粒子、Toast、调试 HUD、实体/方块实体渲染分派 |
| **Does It Tick?** 1.1.4 | 实体 tick 剔除（配合区块活跃度追踪） |
| **Despawn Tweaks** 1.0.0 | 修掉怪物该消失却不消失的情况 |
| 依赖：**TxniLib** 1.0.24 | Does It Tick / Despawn Tweaks 的前置库 |
| 依赖：**ChunkActivityTracker** 1.0.1 | Does It Tick 的前置库 |

**关于 MoreCulling 的保守配置**（重点，因为你的要求是"保证不掉贴图"）：

它默认会作用于**模组方块**。虽然它自身有三层安全网（`DONT_CULL` 标签、
半透明检测、该面必须真有四边形），但机械动力/格雷/AE2 的方块大量使用自定义模型与
渲染器，属于最容易出问题的对象。因此本包显式收紧：

```json
"useOnModdedBlocksByDefault": false,
"modCompatibility": {
  "create": false, "gtceu": false, "ae2": false,
  "mekanism": false, "flywheel": false, "copycats": false
}
```

含义：**原版方块照常剔除（性能收益保留），机械动力/格雷/AE2/通用机械全系豁免**
（命名空间级关闭），另有 12 个具体方块（Create 装置、滑车、轨道等）走 `dontCull` 方块级兜底。

配置写死在 `config/moreculling.json`，首次启动不会被改写（已实测验证）。

### 三、移除的模组（重要）

| 模组 | 为什么删 |
|---|---|
| **Graphene** 2.1.1 | **会导致游戏起不来**。它内嵌了 `occlusionculling-0.0.8-SNAPSHOT.jar`，而 EntityCulling 自己也带一份 `com.logisticscraft.occlusionculling`，两个 JPMS 模块争着把同一个包导出给别的模块 → `ResolutionException`，模块层直接构建失败。且它的功能与 EntityCulling + Sodium 重叠，删掉不损失 |
| **RailOptimization** 2.0 | 优化的是**原版动力铁轨**。本包的铁路是机械动力的独立 `TrackBlock` 系统，两者不是一回事 —— 装了没用，只多一点冲突面 |
| **CustomSkinLoader** 15.1 | 见 3.2.0-beta.2 的说明（PCL 的 classpath 不含 `client-extra`，导致启动崩溃）。皮肤请用 PCL 自带的第三方登录 |

### 四、启动方式

**继续用 D 盘的 PCL2 正常启动即可**，无需任何额外操作。
基线启动脚本已同步更新为 `_launch-base-3.3.0.bat`，junction `D:\mc231` 已重建指向 3.3.0。

### 五、验证结果

- 启动全程 **0 崩溃**（`crash-reports` 无新增）
- 资源包 **0 条不兼容告警**，5 个自制/中文包全部正常加载
- MoreCulling mixin 注入 **49 条**、BadOptimizations **20 条**，全部成功
- 9 个数据包（`material_binding` / `curio_expansion` / `rail_recipes` 等）正常加载
- 已进入主菜单并可加载世界（音频引擎、区块、索敌数据全部就绪）

### 六、如果你还是想要更激进的性能

`config/moreculling.json` 里把 `useOnModdedBlocksByDefault` 改成 `true`、
并删掉 `modCompatibility` 里的条目，会让模组方块也参与剔除（收益更大）。
**但这是掉贴图风险最高的那一个开关**，改完务必进游戏实地看一眼机械动力和格雷的方块。

---

## 本版定位

从 `3.2.0-beta.2` 转正式版（semver `release`）。这一版把所有**阻塞性问题**收干净了：
启动崩溃、标签整条失效、光影无法生效、出货包路径格式错误、资源包编码问题。

---

## 一、启动崩溃已修（本版最重要）

**现象**：用 PCL 启动，游戏在 `Initializing game` 阶段直接崩溃，
弹窗怀疑 `CustomSkinLoader-Common.jar`。

```
java.lang.IllegalStateException: Transformation rule
  'customskinloader:skin-manager-patch/skin-manager.constructor.v1'
  selected net/minecraft/client/resources/SkinManager for protocol=0, world=0
  but did not modify any bytecode.
```

**根因链**（每环都有实证）：

1. CustomSkinLoader 用 `ClassLoader.getSystemClassLoader().getResourceAsStream("version.json")`
   判断游戏版本（javap 反编译 `VersionMetadataReader` 确认）。
2. 它的备用路径是读 `net/minecraft/realms/RealmsSharedConstants` ——
   该字段在 1.21.1 已废弃，**这条也是死路**。
3. 含 `version.json` 的 `client-extra` jar 在磁盘上是好的（11.8 MB），
   **但 PCL 从设计上不把它放进 classpath**（启动命令里 client-extra 只出现在
   `-DignoreList=` 参数中，`-cp` 里没有它）。
4. 两条路都断 → 版本按 **0** 处理 → 选 1.14 之前的补丁变体匹配 1.21.1 字节码
   → 匹配不上 → 抛异常 → **启动崩溃**。日志里的 `protocol=0` 就是铁证。

**这个问题在 PCL 上无解** —— 已实测排除的四种修法：

| 尝试 | 实测结果 |
|---|---|
| 实例 `libraries` 里登记 client-extra | PCL 的 `-cp` 仍是 107 条，未采纳 |
| 往实例 json 的 `arguments.jvm` 注入 `-cp` | PCL 会过滤掉该参数（真实新启动的命令里没有） |
| 自写 FML 转换服务注入 classpath | 服务**确实被 modlauncher 加载**，但 JDK 21 上 `getURLClassPath` 反射返回 null，注入失败 |
| `-Dcustomskinloader.ignorePatchFailure=true` | 只能通过系统属性设置；且实测会让**皮肤完全不加载**，等于没修 |

**处置：已从本包移除 CustomSkinLoader。**

> 这不是本包独有的问题：PCL 官方仓库有 [issue #5275](https://github.com/Meloong-Git/PCL/issues/5275)
> 「使用PCL2启动时会导致万用皮肤mod失效」，CSL 官方仓库有
> [issue #387](https://github.com/xfl03/MCCustomSkinLoader/issues/387)，
> 都是同一个版本检测失败。

---

## 二、皮肤怎么办（不用 mod 也能有）

**推荐：用启动器自带的第三方登录。**

皮肤走**登录层**而不是 mod 层，完全不碰 classpath，所以不会有上面那类问题。

以 PCL 为例：`设置 → 启动器 → 账户 → 新增 → 第三方登录（LittleSkin）`，
去 [littleskin.cn](https://littleskin.cn) 注册一个**与游戏内同名**的角色并上传皮肤即可。

**为什么不在包里塞别的皮肤 mod**：已核查过 1.21.1 NeoForge 上的三个候选
（`legacy-skins` / `skin_changer` / `skinshifter`），它们**都走 Mojang 官方皮肤服务器** ——
离线账号本来就不生效。为它们引入新依赖只会增加启动失败的风险，得不偿失。
（这三个本身不含 modlauncher 服务，不会踩 CSL 那个坑，但也不解决离线账号问题。）

---

## 三、其余修复汇总

### 1. 跨模组「材料互认」整包失效

`material_binding` 数据包引用了 416 个**自己没建过的子标签**
（`#c:ingots/constantan`、`#c:rods/blaze`…），且引用没写 `required:false` ——
按标签规则，**一条悬空引用就让整条标签作废**，于是
`c:ingots` / `c:seeds` / `c:rods` / `c:dusts` 等基础材料标签全部失效，
连累 207 条配方，Mekanism 报「标签损坏」。

- 新建 416 个子标签（8 个填入真实物品）
- 263 个文件的物品引用硬化成 `{"id":"…","required":false}`
- 自检：引用的 `c:` 子标签 516 个，**缺失 0**

### 2. 自引用标签炸世界（修标签时自己踩的坑）

别名合并时把 `c:ingots/aluminum` 写成了引用自己 → 标签解析无限递归 →
`StackOverflowError` → **整个世界拒绝加载**。
已加**全图环检测**（`tools/find-tag-cycles.mjs`），每次改标签后必跑。

### 3. 光影（新增）

- Iris 1.8.14 已装但 `shaderpacks/` 是空的 → 现放入 **12 个光影包**
  （默认 Complementary Unbound r5.9.3）
- 水/雨效果在光影默认值里调好（不必自己进设置）
- **矿石发光含模组矿物**，两条独立路径：
  - 着色器 `block.10024` 矿脉像素检测：填了 63 条（通用机械 10、机械动力 2、
    Ad Astra 22、Powah 6、神秘农业 3、Create New Age 1 + 原版 19），
    另加 `%c:ores %minecraft:ores` 标签兜底（覆盖 GTCEu 这类动态注册的矿石）
  - `NewGlowingOres` 资源包提供标准发光贴图（31 张）
- **坑**：`block.properties` 必须纯 ASCII —— 中文注释会让 Iris 的 jcpp 预处理
  抛 `Bad token`，整个 ID 映射加载失败（矿石发光白配）。已改英文注释。
- **坑**：资源包 `pack.mcmeta` 的 `pack_format` 必须对得上游戏版本。
  写低了原版会**静默把包从启用列表里踢掉**，表现是「装了但完全没效果」。

### 4. 饰品栏扩展

`back` 槽原本 size=1，而 `elytraslot` 与 `sophisticatedbackpacks` 抢同一个槽。
现改为：

| 槽位 | 数量 | 能装什么 |
|---|---|---|
| `back` / `back2` | 各 1 | 通用背部位 |
| `backpack` | 1 | **只收精致背包**（6 种） |
| `elytra` | 1 | **只收鞘翅类** |
| `ring` | 4 | 戒指（原 1） |
| `charm` | 2 | 护符（原 1） |

槽位图标是自绘的（单色 `#555555` 线稿 + 透明底），与 Curios 原生图标风格一致。
槽位名也补了中文（`curios.identifier.<槽位id>`）。

**三处缺一不可**：`curios-common.toml` 的 slots 声明 + 数据包的物品标签 + 数据包的实体声明。

### 5. 出货包路径格式（严重，已修）

此前所有版本的包，**1747/1748 个压缩条目用的是反斜杠路径**（`overrides\config\…`）。
Modrinth / Prism 规范要求 `/`，反斜杠会让整个 `overrides/` 解不出来 ——
配置、数据包、资源包、光影**全都不会生效**。
根因是 .NET Framework 的 `ZipFile.CreateFromDirectory` 写条目名用 `\`。
已换成自写的正斜杠打包器，构建时强制自检：**反斜杠 0、非 ASCII 名 0**。

同理清掉了 268 个构建垃圾（FTB 旧章节备份、模组世界缓存、坏 BOM 备份等）。

### 6. 中文名补充

对账 328 个语言文件后发现：物品/方块键 32654 个，**缺中文 16026 个**（原覆盖 50.9%），
主要集中在 `chipped`(6973) / `productivetrees`(3848) / `rechiseled`(2418) ——
**82% 是变体命名**，不是 16000 个独立概念。

做法：从已有翻译反推词表，按**中文语序**重组（英文名词后置、中文中心词在最后），
复合词整体处理（`vertical slab` 必须当「竖直台阶」一个词，拆开会出现错语序）。

**产出 4951 条**，质量自检：值里含英文单词 **0**、空值 **0**、不含汉字 **0**。
查不到的词**整条放弃**，绝不出夹生翻译。

### 7. Jade 显示 ID

`config/jade/plugins.json` 里 `registry_name` 由 `OFF` 改为 `ON`。

> 注意：Jade 那行 ID 取的是**原始注册键**（`gtceu:tin_ore`），任何语言文件都改不了它。
> 能中文化的是**物品/方块名本身**（见上一条），面板上是中文名 + 英文 ID 并存。

---

## 四、实测验证

以 PCL 之外的独立启动方式验证（与 PCL 同一套 mods 与配置）：

| 检查项 | 结果 |
|---|---|
| 启动崩溃 | **0** |
| CustomSkinLoader 报错 | **0**（已移除） |
| 到主界面 | **✓ 已启动** |
| 光影 | ✓ 已加载 |
| 资源包（gt-hardcore-lang / -curio / NewGlowingOres / title） | ✓ 全部加载 |
| `Couldn't load tag` | **0** |
| `Empty tag` | **0** |
| 配方解析错误 | **0** |

出货包终检：`1895` 条目，反斜杠路径 **0**、非 ASCII 名 **0**，
`shaderpacks 12`、`resourcepacks 18`、`global_packs 897`、`config 946`、`overrides/mods 0`。

包内已确认**不含** CustomSkinLoader 与其配置，也不含任何我的临时修复件。

---

## 五、遗留与已知问题

1. **需要进世界后才能完整验证的项**：标签/配方在服务端线程加载，
   标题界面阶段读日志看不到。改标签类内容后**必须进一次世界**再读日志。
2. **13 条模组自身的标签失败**：`kaleidoscope_cookery` / `kaleidoscope_nether` /
   `carryon` 等模组的数据文件里写了不存在的物品，无法单方面修复。
   不影响合成与机器，只影响「搬运黑名单」这类边角行为。
3. **76 条配方解析错误**：全部来自**没装的模组**（trailandtales_delight /
   rusticdelight / crabbersdelight / regions_unexplored），上游问题。
4. **光追默认关闭**：Complementary 的 World Space Reflections 在 RX590 上会掉到个位数帧。
   想开在游戏内 `光影设置 → OTHER → World Space Reflections`。
5. **左键破坏偶发失效**（Create 保险箱 / GTCEu 线缆）：首要嫌疑是
   Effortless Building 的建造模式，尚未确证。

---

## 3.2.1：修好格雷科技线缆/管道「物品形态不可见」

### 现象

GTCEu 的线缆与管道，**方块放下去正常，但作为物品时完全看不见** ——
背包、快捷栏、手里都是透明的（EMI/创造模式物品栏里也是一片空白）。

### 根因（反编译确认，不是猜的）

`MaterialPipeBlockItem.lambda$tintColor$0` 的字节码：

```
30: iload_1                                    // tint index
31: invokevirtual MaterialPipeBlock.tinted(BlockState, null, null, int)
34: ireturn                                    // ← 直接返回，没有任何 alpha 归位
```

而 `MaterialPipeBlock.tinted()` 返回的是 `Material.getMaterialRGB()` ——
**只有 RGB、alpha 通道为 0**。物品模型用这个颜色做 tint → 全透明。
方块形态走的是 `BlockColor` 另一条路径，所以不受影响。

上游修复（[PR #3543](https://github.com/GregTechCEu/GregTech-Modern/pull/3543)）是在返回前套一层
`FastColor.ARGB32.color(255, ret)`。**本包使用的自编译构建 `7.0.2-neoforgefix` 缺少这一步**
（已用 javap 反汇编逐条指令比对确认）。

对应上游 issue：[#4206](https://github.com/GregTechCEu/GregTech-Modern/issues/4206)（其中 FierceManul
给出了同样思路的 mixin 补丁）、[#3418](https://github.com/GregTechCEu/GregTech-Modern/issues/3418)。

### 修法：包内自建 mixin 模组

新增 `gthardcore_alphafix-1.0.jar`（4 KB，随包分发，放在 `overrides/mods/`）：

| 项 | 值 |
|---|---|
| 目标类 | `com.gregtechceu.gtceu.api.item.MaterialPipeBlockItem` |
| 目标方法 | `lambda$tintColor$0`（该 lambda 内只有一处 `ireturn`） |
| 注入点 | `@At("RETURN")`，`cancellable = true` |
| 处理 | `(ret & 0xFFFFFF) | 0xFF000000` —— 强制不透明，**保留原始材质 RGB** |
| 分发方式 | 不在 Modrinth 索引里（自建模组），走 `overrides/mods/` |

**只改 alpha，不动 RGB** —— 所以铜线还是铜色、金线还是金色，只是不再透明。

### 验证（客观读数，非肉眼判断）

模组自带自检，启动时打印：

```
[gt-hardcore alphafix] mixin class loaded
[gt-hardcore alphafix] target=com.gregtechceu.gtceu.api.item.MaterialPipeBlockItem tintColor=... 
```

mixin 是否真的注入，以 **debug.log** 为准（已实测）：

```
Mixing MaterialPipeBlockItemMixin from gthardcore_alphafix.mixins.json
   into com.gregtechceu.gtceu.api.item.MaterialPipeBlockItem
@Inject::gtHardcore$forceAlpha(Lnet/minecraft/world/item/ItemStack;I...)V
```

实测取样（GTCEu 激光管道，该路径原本 alpha=0）：

```
liveSample=gtceu:normal_laser_pipe   alpha=255
```

**alpha 从 0 变 255 = 修复生效。**

### 开发这个模组时踩的三个坑（都已修）

| 坑 | 报错 | 修法 |
|---|---|---|
| 注入方法首参写成 `Object` | `Invalid descriptor ... Expected (Lnet/minecraft/world/item/ItemStack;I...)V` | 必须与目标方法签名一致，用 `ItemStack` |
| 用 `--release 21` 编译 | `Class version 65 required is higher than ... (JAVA_13 supports 57)` | 降到 `--release 17`（class 61）+ `compatibilityLevel: JAVA_17` |
| 自检类放在 mixin 包内 | `IllegalClassLoadError: ... is in a defined mixin package ... cannot be referenced directly` | 自检类放 mixin 包**之外** |

> 另外：**别用「反射读类的字节码」来判断 mixin 是否生效** ——
> `Class.getResourceAsStream()` 读到的是磁盘上**未转换**的原始类，永远看不到注入痕迹。
> 要看注入结果必须读 ModLauncher 处理后的 debug 日志，或传真实对象调用后看返回值。

---

## 上一版（3.2.0）的修复摘要

本版在其基础上继续，上一版的改动都还在，简述如下：

1. **启动崩溃**：CustomSkinLoader 在 PCL 上因版本识别失败导致启动即崩（`protocol=0`）。
   四种修法实测均不可行，已从包内移除。皮肤改用**启动器内置的第三方登录**（PCL → 设置 → 启动器 → 账户 → 新增 → LittleSkin）。
2. **跨模组材料互认整包失效**：`material_binding` 有 416 条悬空子标签引用，击穿了
   `c:ingots`/`c:seeds`/`c:rods` 等基础材料标签，连累 207 条配方。已全部补齐并对 263 个文件做
   `required:false` 硬化（自检：516 个引用、缺失 0）。
3. **自引用标签炸世界**：别名合并时把 `c:ingots/aluminum` 写成引用自己 → `StackOverflowError`
   → 世界拒绝加载。已加全图环检测。
4. **光影**：12 个光影包（默认 Complementary Unbound），水/雨默认值调优，
   矿石发光含模组矿物（着色器 `block.10024` 63 条 + `%c:ores` 标签兜底 + 发光贴图资源包）。
5. **饰品栏**：背部位 4 个（含鞘翅专用位、背包专用位）、戒指 4、护符 2，槽位图标自绘统一风格。
6. **出货包路径格式**：此前所有版本 1747/1748 个压缩条目用反斜杠路径，会让整个
   `overrides/` 解不出来（配置/数据包/资源包/光影全部失效）。已换正斜杠打包器 + 强制自检。
7. **中文名**：补 4951 条（原缺 16026），含 Jade 的 ID 显示与 Curios 槽位名。

---

## 出货内容

| 文件 | 说明 |
|---|---|
| `世界——与你同行的地方-3.3.0.mrpack` | Modrinth 格式（推荐） |
| `世界——与你同行的地方-3.3.0.zip` | 同内容普通压缩包 |
| `modrinth.index.json` | 索引（231 条，Modrinth 下载） |
| `归档/` | 历史版本与谱系清单 |

**自建模组 `gthardcore_alphafix-1.0.jar` 在 `overrides/mods/` 里随包分发**，
不占索引条目（它不在 Modrinth 上）。

出货包终检：`1896` 条目，反斜杠路径 **0**、非 ASCII 名 **0**，
`shaderpacks 12`、`resourcepacks 18`、`global_packs 897`、`config 946`、`overrides/mods 1`。

---
