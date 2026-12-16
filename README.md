<div align="center">

# 🎬 漫剧老李 · H3 短剧全流程导演

**把一句话短剧，做到能直接投进 MiniMax H3 的成片级提示稿**

`v3.3.1` ｜ `forest-laoli-h3` ｜ 剧本 → 资产 → 分镜 → 编译 → 机检 → 交付

![Version](https://img.shields.io/badge/%E7%89%88%E6%9C%AC-v3.3.1-6a5acd?style=for-the-badge)
![Model](https://img.shields.io/badge/MiniMax-H3-9d4edd?style=for-the-badge)
![Rulebooks](https://img.shields.io/badge/%E8%A7%84%E5%88%99%E5%BA%93-22%20%E4%BB%BD-00b4d8?style=for-the-badge)
![QC](https://img.shields.io/badge/%E6%9C%BA%E6%A3%80-H1~H42-ff6b6b?style=for-the-badge)
![Tests](https://img.shields.io/badge/%E7%94%A8%E4%BE%8B-41%2F41%20%E9%9B%B6%E6%94%BE%E6%B0%B4-2ec4b6?style=for-the-badge)

![Aspect](https://img.shields.io/badge/%E7%94%BB%E5%B9%85-9%3A16%20%E6%8E%A8%E8%8D%90%20%7C%2016%3A9%20%E5%8F%AF%E7%94%A8-ff9f43?style=for-the-badge)
![Platform](https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-%E9%80%9A%E7%94%A8%20%7C%20%E4%B8%8D%E7%BB%91%E5%AE%9A%E6%B8%B2%E6%9F%93%E7%AB%AF-00b4d8?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-ffca3a?style=for-the-badge)
![Stars](https://img.shields.io/github/stars/lixiaoxiao9888-create/forest-laoli-h3?style=for-the-badge)

**简体中文** ｜ [English](README.en.md)

</div>

> **一句话**：H3 对词根极度敏感、每段零记忆、有些动作组合会直接卡死。这个包把这些坑**全部前置成可检查的门**——从剧本一直管到能投喂的纯文本载荷。

---

<div align="center">

| ① 剧本 | ② 资产 | ③ 分镜 | ④ H3 编译 | ⑤ 清洗机检 | ⑥ 交付 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 叙事四问 · 十律 | 9 图槽 · 三视图 | 导演前置心智 | 三字段 / 六段式 | H1–H42 | `txt` + 图槽表 + JSON |

</div>

---

## ✨ 这包是什么 / 不是什么

**是**：一套给 AI 助手执行的 **H3 短剧规则库**（OpenClaw Skill / Agent 技能包）。把 `SKILL.md` + `references/` 放进技能目录即可调用，不是提示词模板合集。

**负责**：把短剧从文字做到**能跑、不崩、能投喂**。
**不负责**：写得好看——“好看”是编剧的事，这里管的是模型会不会照你写的画。

> ⚠️ **非官方项目**，与 MiniMax 官方无隶属关系；字段规范参考官方开源仓库，规则与真机实证为本包原创。

## 🆕 最近版本升了啥

| 版本 | 变化 |
|:---|:---|
| **v3.3.1** | 文档口径统一（规则库 22 份 · 机检 H1–H42 · 41 用例） |
| **v3.3.0** | 新增 **导演前置心智** `h3-director-mindset.md`：下笔前先想清「这段 15 秒装得下吗 / 动作 H3 拍得出来吗 / 画幅怎么排人 / 给动作留多少台词」 |
| **v3.2.1** | `examples.md` 防偏向声明：只留结构骨架，不预置任何剧名 / 人名 / 题材样板 |
| **v3.1.0** | **空间状态机**落地：H29 / H31 / H32 / H33 从 WARN 升 **FAIL 硬阻断**；新增 **H42** 道具归属连续锁 & 手对手递接防穿模 |
| **v3.0.1** | **H41 防硬烧字幕**：含 `[d]` 对白时必须开场声明纯净无字幕底片 |
| **v3.0.0** | H3 家族多档位（`h3` / `h3-highspeed` 30s / `h3-lite`）· 音/视参考槽 · H1–H40 · 34 用例 |

## 🚫 它治什么病

| 症状 | 病根 | 本包的规矩 |
|:---|:---|:---|
| 写“不要越轴”，它去画一条轴 | 否定词被丢弃、词根被渲染 | 五遍词根清洗 + H13 |
| 写“压迫感”，出来只会皱眉眯眼 | 抽象词 = 通用滤镜 | 情绪落成**四区肌肉**（眉·眼·口·颌）+ 30 种情绪配方 |
| 有物件有动作，就是没有空气 | 参考图锁不住“被什么光照着” | 三层分工 + 段首氛围六件套 + H35 |
| 段与段接不上、人越跑越不像 | H3 每段零记忆 | 全片 9 图槽 + 锚点卡复述 + 维持句 + 末镜定格 |
| 单扇门分裂成双扇门 / 门提前开了 | 跨镜结果词抢跑、把动态门死锁成静态 | 门窗状态锁（H31） |
| 一个人变成两个 | 依托物跳变 + 同框第三人旁观动词 | 同框人数硬锁 + 依托物唯一锁（H30 / H32） |
| 穿门时半透明融化蒸发 | 穿门洞触发 alpha 消融 | 禁穿门动作，改“停在门内扶门”（H29） |
| 卡在 76%、成片冻帧 | 全蹲 + 窄缝穿物触发物理推理死锁 | 高危物理死锁禁区（H33） |
| 硬烧中文字幕 / 乱码字幕 | H3 竖屏中文语料自带字幕先验 | 开场去字幕声明 + **H41** |
| 道具凭空换手 / 手对手直递穿模 | 状态无中间动作 | 道具归属连续锁（**H42**） |
| 横屏被判违规 / 段间换画幅 | 画幅写进正文或 `auto` | 画幅只进载荷、全片一致（H14） |

## ⚡ 核心机制

- **六阶段门控**：G0 锁 → 剧本 → 资产 → 分镜 → H3 编译 → 清洗机检 → 交付
- **双 checkpoint 路由**：`H3-Base-FL2VA`（零/一/两图 → 三字段）· `H3-Base-Ref2VA`（多模态参考 → 六段式）
- **空间状态机**：每段进英文编译前先填 4 栏状态卡，英文镜行只能做**合法状态转移**
- **词根清洗五遍**：否定根 / 元描述 / 镜头术语 / 情绪结论 / 声音硬根
- **交付即剥壳**：纯文本 `txt` + 图槽表 + 清单 JSON，平台无关
- **41 个零放水用例**：`run_tests.py` 跑基线，`check_docs.py` 防版本漂移与死链

## 🔒 G0 六项锁（缺一项就停下来问）

| 锁 | 取值 | 默认 |
|:---|:---|:---|
| **A 模式** | T2VA / I2VA / L2VA / FL2VA / Ref2VA | **Ref2VA** |
| **B 时长档** | 4 / 5 / 8 / 10 / 12 / 15 秒（`h3-highspeed` 可到 30s） | 按节拍，一般 8–15s |
| **C 画风基底** | 真人 / 3D·半写实 / 手绘 / 水墨 | **未定不许动手** |
| **D 资产形态** | M1 文字档 / M2 已锁参考图 | M1 起步，有图升 M2 |
| **E 段缝** | 尾帧锚定 / 换机位硬切 / 空镜过渡 | 情绪顶点尾帧锚，文戏慢段空镜 |
| **F 空间锚点** | 全片一张锚点卡 | **未钉不许动手** |

**画幅是推荐档**：默认 9:16；16:9 实测可用。全片一个画幅、禁 `auto`、画幅只进载荷不进正文。

## 🎛️ 模式路由（H3 只有两个 checkpoint）

| checkpoint | 输入 | 输出 |
|:---|:---|:---|
| `H3-Base-FL2VA` | 零图（T2VA）/ 一图（I2VA·L2VA）/ 两图（FL2VA） | 三字段 |
| `H3-Base-Ref2VA` | 多模态参考（角色 + 场景 + 道具） | **六段式** |

- **三字段**：`integrated_multimodal_description` / `overall_soundscape` / `non_diegetic_music`
- **六段式**：`subject_definitions` / `summary` / `retention_analysis` / `detailed_description` / `overall_soundscape` / `non_diegetic_music`

## ✅ 机检 H1–H42

| 组 | 覆盖 | 级别 |
|:---|:---|:---|
| H1–H3 | 字段完整与顺序、时间戳递增、切镜词、时长 4–15s | FAIL |
| H4–H7 | 正文全英文 + `[d]` 语言标签、标签定义、保留度 | FAIL / WARN |
| H8–H12 | 栏名清洗、画外声固定短语 + 闭口证据、声音分层、首镜具名 | FAIL / WARN |
| H13–H14 | 词根清洗；画幅一致（9:16 推荐 / 16:9 可用，`auto` 或混用 FAIL） | FAIL / WARN |
| H15–H19 | 运镜物理刻度量、禁用运镜、运镜 × 景别矛盾 | FAIL / WARN |
| H20–H22 | 台词密度、回合制换嘴切镜、道具物理接地 | WARN |
| H23–H25 | 镜行词数上限（>100 词 FAIL）、维持句、单镜过薄 | FAIL / WARN |
| H26–H28 | 同性别多说话人声学反差、末镜定格、空间尺度膨胀 | WARN |
| **H29** | **穿门 / 穿洞 / 帘幕 alpha 融化**（v3.1 泛化） | **FAIL** |
| **H30** | 同框人数与身形复制 | WARN |
| **H31** | **机关状态锁 & 画外动作污染**（v3.1 泛化） | **FAIL** |
| **H32** | **段内实体状态机**：依托物唯一 / 左右屏位 / 坐站连续 | **FAIL** |
| **H33** | **高危物理死锁动作**（全蹲、跪姿、薄物穿窄缝） | **FAIL** |
| H34 | 跨段 `Picture N` 图槽一致性 | FAIL |
| H35 | 氛围层缺失（光位 / 空气介质 / 前景景深） | WARN |
| H36 | 图槽越界（正文 `Picture N` > `images` 张数或空槽） | FAIL |
| H37 | 集级五档与段间防同构（多段合稿） | WARN |
| H38 | 台词指向性（第二人称占比） | WARN |
| H39 | 跨镜逗号悬空 & 15s 段防吞尾 | WARN |
| H40 | 多模态音 / 视参考槽上限（音≤3 / 视≤3 / 总≤12） | FAIL |
| **H41** | **防硬烧字幕**：含 `[d]` 对白须开场声明无字幕底片 | WARN |
| **H42** | **道具归属连续锁 & 手对手递接防穿模** | WARN |

## ⚙️ 安装

```bash
git clone https://github.com/lixiaoxiao9888-create/forest-laoli-h3.git
# 或
npx skills add https://github.com/lixiaoxiao9888-create/forest-laoli-h3 --skill forest-laoli-h3
```

把 `forest-laoli-h3/` 放进 Agent 技能目录（如 `~/.openclaw/workspace/skills/`、Claude Code 的 `skills/`）。

## 🚀 快速开始

**出稿后先机检（三条命令，复制即用）：**

```bash
# ① 单段 / 多段合稿（自动切段）
python scripts/h3_lint.py 稿子.md --duration 12

# ② 横屏项目显式声明画幅
python scripts/h3_lint.py 稿子.md --duration 12 --aspect 16:9

# ③ 交付清单数组（自动读同目录 .txt + 取 aspect + 逐段查 H36）
python scripts/h3_lint.py 清单.json --json
```

> **判读**：`FAIL` 必须清零；`WARN` 逐条修正或写明为什么留。
> **退出码**：`0` 无 FAIL / `1` 有 FAIL / `2` 输入问题。
> **清单与 txt 必须同目录**。

**改完规则先跑基线：**

```bash
python scripts/tests/run_tests.py     # 41 个用例，正例全绿、反例精准命中
python scripts/tests/check_docs.py    # 机检码缺号 / 条目数漂移 / 死链
```

## 📂 文件架构

```
forest-laoli-h3/
├── SKILL.md                      总控：定位边界 · 六阶段 · 六项锁 · 铁律 · 机检索引
├── CHANGELOG.md                  版本变更记录（v2.0 → v3.3.1）
├── references/                   22 份执行级规则库
│   ├── h3-director-mindset.md    ★ 剧本前 + 分镜前必读（导演前置心智）
│   ├── narrative-engine.md       ★ 叙事四问：这段戏凭什么存在
│   ├── spatial-anchor-and-hold.md ★ 空间状态机 · 四层防穿帮
│   ├── h3-constraints-qc.md      H1–H42 硬约束全表
│   ├── checklist.md · gates.md · diagnose.md · delivery.md
│   ├── atmosphere-and-light.md · camera-four-axis-h3.md
│   ├── camera-movement.md · h3-shot-grammar.md · dialogue-density.md
│   ├── acting-facs.md · acting-recipes.md · acting-listen.md
│   ├── h3-lexicon-cleanup.md · h3-format.md
│   ├── script-layer.md · asset-layer.md
│   └── pipeline.md · examples.md
├── scripts/
│   ├── h3_lint.py                H1–H42 机检（单段 / 多段 / 清单 JSON）
│   └── tests/                    41 个用例 + run_tests.py + check_docs.py
├── README.md / README.en.md
└── LICENSE
```

## 🩺 片子跑崩了怎么办

1. **卡住（0% / 76%）**：按四维排查树（`diagnose.md §十`）定位——① 图槽省图 / 贴反 ② 渲染端排队限流（**不归本包管**）③ 审核 ④ 物理死锁（H33）
2. **画面崩坏**：取证（哪段哪镜）→ 查 D01–D50 症状码 → 只改病灶句 → 机检复验零新增

## 📌 边界

- **只做短剧**：不接广告片、产品片、MV、游戏片头
- **通用型，不绑定渲染端**：产出是纯文本载荷 + 投喂包，跑片排队是渲染端的事
- **平台规格不越界**：抖音 / 红果的单集时长只指导剧本层，H3 生成层只认 4–15 秒独立单元
- **不假装有记忆**：跨段靠图槽、锚点卡、维持句与定格句硬接
- **本包不持有图**：参考图由你在外部平台生成，本包含生图词与 9 图槽表

## 🙏 致谢

规则底座参考 MiniMax H3 官方提示指南（`base-en` / `ref-en`）与官方开源仓库字段规范；打戏与分镜方法论吸收自「漫剧老李」Short-Drama Director Suite V7.4.26。

## 📄 License

[MIT](LICENSE)
