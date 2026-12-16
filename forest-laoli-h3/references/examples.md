# 纯骨架结构模板（零剧情私货 · 仅示范字段与语法）

> **防偏向声明（v3.2.1）**：本文件只提供 **Ref2VA 六段式** 与 **T2VA/I2VA 三字段** 的**纯结构骨架与语法槽位**，不预置任何具体剧名、人名、题材、场景物件或台词样板，防止模型在创作时被样例题材带偏。所有 `[方括号]` 槽位均由当前项目按《单段舞台状态卡》现场填入。

---

## 模板一 · Ref2VA 六段式纯骨架（15s · 双人/单空间）

### subject_definitions

```text
<Subject 1> is [角色A性别/年龄/可见服装一句话] in Picture 1. Image used to lock appearance.
<Subject 2> is [角色B性别/年龄/可见服装一句话] in Picture 2. Image used to lock appearance.
<Subject 3> is [当前空间类型与核心固定物] in Picture 3. Image used to lock the space.
<Subject 4> is [核心道具材质/形态一句话] in Picture 4. Image used to lock the prop.
```

### summary

```text
reference generation — [一句话概括本段唯一情绪节拍与物理结果，不堆砌多反转].
```

### retention_analysis

```text
<Subject 1> (image): fully_preserved — face, hairstyle and clothing retained.
<Subject 2> (image): fully_preserved — face, hairstyle and clothing retained.
<Subject 3> (image): fully_preserved — [若段内无门窗/机关变化填 fully_preserved；若有变化必改 partially_preserved 并注明变更镜号].
<Subject 4> (image): fully_preserved — material, colour and shape retained.
```

### detailed_description

```text
Clean uncaptioned raw cinema footage, text-free visual frame, no subtitles, no on-screen text, no watermarks, [画风基底描述], shallow depth of field. [光位句：光源+方向] cuts across [空气介质：尘/雾/汽/烟] in <Subject 3>, [前景虚化遮挡物] in the near foreground. <Subject 3> holds [固定物A及方位] and [固定物B及方位]; these pieces stay in place for every shot. The camera stays on the same side of them throughout; <Subject 1> is on the left, <Subject 2> is on the right.

[Shot 1] [16:9双人建立或9:16单人起手景别], [机位角度], the camera holds still; [主表演者初始态+起手微动作] while [若同框，次角纯静止锚定], speaking immediately in a [音高/音质/语速] voice (S1): <d>[Chinese] [首句短台词，零尾逗号]</d> [正向维持句：固定物/闭合门窗 stays shut / stay unchanged].

[Shot 2] At 00:03.200, the camera cuts to a [收紧一档景别] on <Subject 2>, [机位角度], [固定或 sliding forward 10 cm over two seconds on a rail]; [四区肌肉微表情+视线落点], speaking in a [与S1形成反差的音高/音质/语速] voice (S2): <d>[Chinese] [第二句反击台词]</d> [正向维持句].

[Shot 3] At 00:06.800, the camera cuts to a [近景/特写] on <Subject 1>, [机位角度], the camera holds still; [物理动作闭环：留足4.2s+完成拿取/起身/放下], speaking [语气] (S1): <d>[Chinese] [第三句转折台词]</d> [正向维持句].

[Shot 4] At 00:11.200, the camera cuts to a [紧特写爆发] on <Subject 2>, [机位角度], the camera holds still; [明确物理落点动作+四区肌肉爆发], speaking [语气] (S2): <d>[Chinese] [第四句收束钩子]</d> [自然落稳或末镜定格句], [正向维持句].
```

### overall_soundscape

```text
[环境底噪], [画面内物理交互声效], [若有画外声源仅在此处描述，严禁写进 detailed_description].
```

### non_diegetic_music

```text
Silent.
```

### 交付载荷 JSON 骨架

```json
{
  "task": "ref2va",
  "prompt": "<上述六段剥壳纯文本>",
  "images": [
    "pic1_roleA_3view.png",
    "pic2_roleB_3view.png",
    "pic3_scene_main.png",
    "pic4_prop_main.png"
  ],
  "target": {
    "short_edge": 768,
    "aspect_ratio": "16:9",
    "duration_seconds": 15
  }
}
```

---

## 模板二 · T2VA / I2VA 三字段纯骨架（8–15s）

> 注：T2VA 无首行指令；I2VA / L2VA / FL2VA 仅在首行加官方英文指令行后空一行再接三字段。

```text
integrated_multimodal_description:
Clean uncaptioned raw cinema footage, text-free visual frame, no subtitles, no on-screen text, no watermarks, [画风基底描述], shallow depth of field. [光位句] cuts across [空气介质], [前景虚化遮挡物] in the near foreground. [单数固定物与门窗初始态锚点句].

[Shot 1] [景别], [机位], [运镜]; [具名主体+起手动作+四区肌肉], speaking immediately in a [音色] voice (S1): <d>[Chinese] [台词1]</d> [维持句].

[Shot 2] At 00:03.500, the camera cuts to a [景别], [机位], [运镜]; [动作/反应], speaking in a [音色] voice (S2): <d>[Chinese] [台词2]</d> [维持句].

overall_soundscape:
[环境底噪与物理动作音效].

non_diegetic_music:
Silent.
```
