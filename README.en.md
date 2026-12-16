<div align="center">

# 🎬 Manju Laoli · H3 Short-Drama Director

**From a one-line short-drama idea to a production-grade MiniMax H3 prompt payload**

`v3.3.1` ｜ `forest-laoli-h3` ｜ script → assets → storyboard → compile → QC → delivery

![Version](https://img.shields.io/badge/version-v3.3.1-6a5acd?style=for-the-badge)
![Model](https://img.shields.io/badge/MiniMax-H3-9d4edd?style=for-the-badge)
![Rulebooks](https://img.shields.io/badge/rulebooks-22-00b4d8?style=for-the-badge)
![QC](https://img.shields.io/badge/QC-H1~H42-ff6b6b?style=for-the-badge)
![Tests](https://img.shields.io/badge/tests-41%2F41%20strict-2ec4b6?style=for-the-badge)

![Aspect](https://img.shields.io/badge/aspect-9%3A16%20recommended%20%7C%2016%3A9%20supported-ff9f43?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-any%20renderer-00b4d8?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-ffca3a?style=for-the-badge)
![Stars](https://img.shields.io/github/stars/lixiaoxiao9888-create/forest-laoli-h3?style=for-the-badge)

[简体中文](README.md) ｜ **English**

</div>

> **One line**: H3 is hyper-sensitive to word roots, has zero memory between segments, and deadlocks on certain action combinations. This package turns every one of those traps into a **pre-flight, checkable gate** — from script all the way to a feed-ready plain-text payload.

---

<div align="center">

| ① Script | ② Assets | ③ Storyboard | ④ H3 compile | ⑤ Clean + QC | ⑥ Deliver |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 4 narrative questions | 9 picture slots | director pre-mindset | 3-field / 6-section | H1–H42 | `txt` + slot table + JSON |

</div>

---

## ✨ What it is / isn't

**Is**: an **executable rulebook for AI agents** (OpenClaw skill / Agent Skill package). Drop `SKILL.md` + `references/` into your skills directory and call it — not a prompt-template collection.

**Owns**: getting a short drama from text to **runs, doesn't break, is feedable**.
**Doesn't own**: making it pretty — that's the writer's job; this governs whether the model actually draws what you wrote.

> ⚠️ **Unofficial project**, not affiliated with MiniMax. Field specs follow the official open-source repo; rules and real-machine findings are original to this package.

## 🆕 What changed recently

| Version | Change |
|:---|:---|
| **v3.3.1** | Docs unified (22 rulebooks · H1–H42 · 41 tests) |
| **v3.3.0** | **Director pre-mindset** `h3-director-mindset.md`: before writing, settle "does this fit in 15 s / can H3 shoot this action / how does the aspect ratio place people / how much dialogue budget for the action" |
| **v3.2.1** | `examples.md` anti-bias statement: structure skeletons only, no preset titles / names / genres |
| **v3.1.0** | **Spatial state machine**: H29 / H31 / H32 / H33 promoted to **FAIL**; new **H42** prop-ownership continuity & hand-to-hand pass-through guard |
| **v3.0.1** | **H41 anti-burned-in-subtitles**: with `<d>` dialogue, opening must declare clean uncaptioned footage |
| **v3.0.0** | H3 family tiers (`h3` / `h3-highspeed` 30 s / `h3-lite`) · audio/video reference slots · H1–H40 · 34 tests |

## 🚫 What it fixes

| Symptom | Root cause | Rule |
|---|---|---|
| You write "don't cross the axis" and it draws an axis | Negations discarded, word roots rendered | Five-pass word-root cleaning + H13 |
| "Oppressive" comes out as a frown and a squint | Abstract words = generic filter | Emotion resolves into **four-zone facial muscles** (brow · eyes · mouth · jaw) + 30 recipes |
| Objects and action, but no air | Reference images can't lock what light hits it | Three-layer split + six-piece atmosphere header + H35 |
| Segments don't connect, faces drift | H3 has zero memory | 9 picture slots for the whole film + anchor recap + hold sentence + final freeze |
| One door splits into two / opens early | Result words run ahead; dynamic door locked static | Door/window state lock (H31) |
| One character becomes two | Anchor jump + observer verb | Hard headcount + single-anchor lock (H30 / H32) |
| Character melts through a doorway | Doorway pass triggers alpha dissolve | No pass-through; stop at the door (H29) |
| Stuck at 76 %, frozen frame | Deep crouch + narrow-gap pass triggers physics deadlock | High-risk deadlock zone (H33) |
| Burned-in / garbled Chinese subtitles | Strong subtitle prior in H3 vertical Chinese data | Opening uncaptioned declaration + **H41** |
| Prop teleports / hand-to-hand clipping | No intermediate action in state | Prop ownership lock (**H42**) |
| Landscape project flagged / ratio switches mid-film | Ratio in body text or `auto` | Ratio only in payload, one per film (H14) |

## ⚡ Core mechanics

- **Six-stage gate**: G0 locks → script → assets → storyboard → H3 compile → clean + QC → deliver
- **Two checkpoint routes**: `H3-Base-FL2VA` (0/1/2 images → three fields) · `H3-Base-Ref2VA` (multimodal refs → six sections)
- **Spatial state machine**: fill a 4-column state card per segment before English compile; shot lines may only make **legal state transitions**
- **Five-pass word-root cleaning**: negation / meta-description / camera jargon / emotion conclusion / hard sound roots
- **Delivery = shelled payload**: plain-text `txt` + slot table + manifest JSON, renderer-agnostic
- **41 strict tests**: `run_tests.py` guards behaviour, `check_docs.py` guards version drift and dead links

## 🔒 G0 six locks (stop and ask if any is missing)

| Lock | Values | Default |
|:---|:---|:---|
| **A Mode** | T2VA / I2VA / L2VA / FL2VA / Ref2VA | **Ref2VA** |
| **B Duration** | 4 / 5 / 8 / 10 / 12 / 15 s (`h3-highspeed` up to 30 s) | by beat, usually 8–15 s |
| **C Style base** | live-action / 3D semi-real / hand-drawn / ink | **no default — ask** |
| **D Asset form** | M1 text / M2 locked reference images | start M1, upgrade with images |
| **E Segment seam** | end-frame anchor / hard camera cut / empty-shot transition | end-frame at emotional peaks, empty shot in slow drama |
| **F Spatial anchor** | one anchor card for the whole film | **no default — ask** |

**Aspect ratio is a recommendation, not a hard lock**: 9:16 default, 16:9 verified working. One ratio per film, never `auto`, ratio only in payload.

## 🎛️ Mode routing (H3 has only two checkpoints)

| checkpoint | Input | Output |
|:---|:---|:---|
| `H3-Base-FL2VA` | 0 images (T2VA) / 1 image (I2VA·L2VA) / 2 images (FL2VA) | three fields |
| `H3-Base-Ref2VA` | multimodal references (character + scene + prop) | **six sections** |

- **Three fields**: `integrated_multimodal_description` / `overall_soundscape` / `non_diegetic_music`
- **Six sections**: `subject_definitions` / `summary` / `retention_analysis` / `detailed_description` / `overall_soundscape` / `non_diegetic_music`

## ✅ Machine QC H1–H42

| Group | Covers | Level |
|:---|:---|:---|
| H1–H3 | field completeness & order, timestamps, cut words, 4–15 s | FAIL |
| H4–H7 | English body + `<d>` language tags, definitions, retention | FAIL / WARN |
| H8–H12 | header cleanup, off-screen phrases + closed-mouth evidence, sound layers, named first shot | FAIL / WARN |
| H13–H14 | word-root cleaning; ratio consistency (`auto`/mixed FAIL) | FAIL / WARN |
| H15–H19 | camera physical scale, banned moves, move × shot-size conflicts | FAIL / WARN |
| H20–H22 | dialogue density, turn-taking cuts, prop grounding | WARN |
| H23–H25 | shot word cap (>100 FAIL), hold sentence, thin shots | FAIL / WARN |
| H26–H28 | same-sex voice contrast, final freeze, spatial inflation | WARN |
| **H29** | **doorway / window / curtain alpha dissolve** | **FAIL** |
| **H30** | on-screen headcount & body duplication | WARN |
| **H31** | **state lock & off-screen action pollution** | **FAIL** |
| **H32** | **in-segment entity state machine** | **FAIL** |
| **H33** | **high-risk physics deadlock** (crouch, kneel, thin-gap) | **FAIL** |
| H34 | cross-segment `Picture N` consistency | FAIL |
| H35 | missing atmosphere layer (light / medium / foreground DOF) | WARN |
| H36 | slot overflow (`Picture N` > `images` count or empty slot) | FAIL |
| H37 | series-level distribution & anti-isomorphism (multi-segment) | WARN |
| H38 | dialogue addressing (second-person ratio) | WARN |
| H39 | dangling comma across cuts & tail-swallow guard (15 s) | WARN |
| H40 | multimodal audio/video slot caps (audio ≤3 / video ≤3 / total ≤12) | FAIL |
| **H41** | **anti-burned-in subtitles** | WARN |
| **H42** | **prop ownership continuity & hand-to-hand pass-through** | WARN |

## ⚙️ Install

```bash
git clone https://github.com/lixiaoxiao9888-create/forest-laoli-h3.git
# or
npx skills add https://github.com/lixiaoxiao9888-create/forest-laoli-h3 --skill forest-laoli-h3
```

Drop `forest-laoli-h3/` into your agent skills directory (e.g. `~/.openclaw/workspace/skills/`, Claude Code `skills/`).

## 🚀 Quick start

```bash
# 1) single or multi-segment draft (auto-split)
python scripts/h3_lint.py draft.md --duration 12

# 2) landscape project: declare the ratio
python scripts/h3_lint.py draft.md --duration 12 --aspect 16:9

# 3) delivery manifest array (reads sibling .txt, aspect, checks H36 per segment)
python scripts/h3_lint.py manifest.json --json
```

> **Reading the result**: `FAIL` must be zero; fix each `WARN` or say why it stays.
> **Exit codes**: `0` no FAIL / `1` has FAIL / `2` input problem.
> **Manifest and txt must sit in the same directory.**

**After editing rules, run the baseline:**

```bash
python scripts/tests/run_tests.py     # 41 tests: positives green, negatives hit the exact gate
python scripts/tests/check_docs.py    # gate-code gaps / count drift / dead links
```

## 📂 Layout

```
forest-laoli-h3/
├── SKILL.md                      router: scope · six stages · six locks · rules · QC index
├── CHANGELOG.md                  version history (v2.0 → v3.3.1)
├── references/                   22 execution-grade rulebooks
│   ├── h3-director-mindset.md    ★ read before script + storyboard
│   ├── narrative-engine.md       ★ the four narrative questions
│   ├── spatial-anchor-and-hold.md ★ spatial state machine
│   ├── h3-constraints-qc.md      H1–H42 constraint table
│   ├── checklist.md · gates.md · diagnose.md · delivery.md
│   ├── atmosphere-and-light.md · camera-four-axis-h3.md
│   ├── camera-movement.md · h3-shot-grammar.md · dialogue-density.md
│   ├── acting-facs.md · acting-recipes.md · acting-listen.md
│   ├── h3-lexicon-cleanup.md · h3-format.md
│   ├── script-layer.md · asset-layer.md
│   └── pipeline.md · examples.md
├── scripts/
│   ├── h3_lint.py                H1–H42 lint (single / multi / manifest JSON)
│   └── tests/                    41 fixtures + run_tests.py + check_docs.py
├── README.md / README.en.md
└── LICENSE
```

## 🩺 When a render breaks

1. **Stuck at 0 % / 76 %**: run the four-way tree (`diagnose.md §十`) — ① slot skipped / mismatched ② render queue (not this package) ③ moderation ④ physics deadlock (H33)
2. **Broken picture**: pinpoint segment/shot → symptom code D01–D50 → fix only the offending sentence → re-lint with no new findings

## 📌 Boundaries

- **Short drama only**: no ads, product films, MVs, game intros
- **Renderer-agnostic**: output is plain-text payload + handoff pack; queuing and concurrency belong to your renderer
- **Platform specs stay upstream**: Douyin / Hongguo episode lengths guide the script only; H3 generates 4–15 s units
- **No pretend memory**: continuity comes from slots, anchor cards, hold sentences and freeze frames
- **No images bundled**: you generate reference images elsewhere; this package ships the prompts and the 9-slot table

## 🙏 Credits

Rule foundations follow MiniMax H3's official prompting guide (`base-en` / `ref-en`) and the official open-source repo's field specs; fight and storyboard methodology absorbed from the 「漫剧老李」 Short-Drama Director Suite V7.4.26.

## 📄 License

[MIT](LICENSE)
