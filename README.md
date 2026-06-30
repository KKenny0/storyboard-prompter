# storyboard-prompter

> 把一句话 idea 变成一条 prompt，喂给图像生成模型，一次性画出整张多格故事板。

## Why

GPT-IMAGE-2 / Nano Banana / Seedream 这类图像生成模型已经能一次性画出整张多格故事板，但直接把 idea 喂下去几乎不可用：跨格角色不一致、构图糊成一团、冷门动作画反、风格漂移。问题不在模型的画力，在 prompt 的约束。

storyboard-prompter 把"画多格故事板"拆成可执行的约束语言：网格结构、共享美术锁、镜头语言、动作物理校验。一条 prompt 喂下去，模型按约束分配细节预算，跨格像同一个故事。

不生成图片本身，只产 prompt 文本——用户复制粘贴喂模型。英文 prompt（GPT-IMAGE-2 英文效果更稳）。

## See it

三种风格 × 不同网格，每张图都是一条 prompt 一次性出整张分镜，无后期拼接。

| `cyberpunk-neon` · 9 panels (3×3) | `ink-chinese` · 6 panels (3×2) | `ghibli-cel` · 6 panels (3×2) |
|---|---|---|
| 雨夜顶层公寓黑客 vs 企业杀手追杀，EMP 炸电网逃走 | 雨夜东京小巷追逐，最后跳屋顶 | 少女在魔法森林救受伤小兽 |
| ![Cyberpunk 9-panel storyboard](examples/cyberpunk.png) | ![Ink-wash 6-panel storyboard](examples/ink-chinese.png) | ![Ghibli 6-panel storyboard](examples/ghibli.png) |

## Usage

__Claude Code__

```bash
npx skills add KKenny0/storyboard-prompter -a claude-code -g -y
```

装好后用自然语言触发，不需要 slash command：

- 中文：`帮我把"雨夜东京小巷追逐，最后跳屋顶"排成 6 格分镜`
- 中文：`水墨风的武士对决，要 9 格故事板`
- English: `storyboard a cyberpunk hacker escape, 9 panels`
- English: `make a 6-panel storyboard of a chef cooking ramen, cinematic style`

__Generic agents__（Codex / OpenCode / Pi 等读 `~/.agents/` 的工具）

```bash
npx skills add KKenny0/storyboard-prompter -a '*' -g -y
```

用户给一句话 idea 后，skill 自动决定：

- **网格数**：默认 6 格 3×2；说"九宫格"/"漫画页"/"角色设定"切对应变体
- **风格**：默认铅笔电影分镜；说"水墨"/"赛博朋克"/"吉卜力"切对应锚点
- **比例**：默认 landscape 16:9

输出一条 code block 的英文 prompt，复制粘贴喂 GPT-IMAGE-2。

## 核心机制

1. **先说结构，再说画面** — 模板开头钉死网格数和比例，让模型按布局分配细节预算；先说场景会让模型把预算全花在主体上，布局 improvisation
2. **每格一个 beat** — 一格一动作一镜头。塞多个动作模型会把它们全画进同一格，画面糊成一团
3. **共享美术锁一致性** — palette / 角色 / 服装 / 光照钉在 `Art direction` 段，跨格共享不在每格重复。没有共享锚点，N 格就像 N 个不同故事
4. **场景密度 > 形容词** — 每格 5–12 个具体名词（`wet neon alleyway, kanji signage, discarded umbrella, steam vent`），不堆 stunning / cinematic。名词可视化，形容词不可视
5. **动作物理校验** — 含冷门 / 反直觉 / 特定空间几何 / 多步时间序列的动作（彩虹过人、背越式跳高、焊接、钢琴握姿……），拆 beat 前先做物理逻辑校验。只写动作名等于没写，模型会按"最常见类似动作"默认画，几乎必错

## 风格覆盖

**6 种风格锚点**：

- `pencil-storyboard` — 铅笔电影分镜（默认）
- `manga-panel` — 漫画页
- `cinematic-photo` — 写实电影
- `ink-chinese` — 水墨
- `ghibli-cel` — 吉卜力
- `cyberpunk-neon` — 赛博朋克

**5 种网格变体**：

| 用途 | 网格 | 何时用 |
|---|---|---|
| 电影分镜（默认） | 3×2 / 6 格 | 用户说"分镜"/"storyboard"未指定类型 |
| 表情 / 姿态网格 | 4×4 / 16 格 | 用户说"表情"/"expression grid" |
| 角色设定网格 | 8–10 格 | 用户说"角色设定"/"character sheet"/"三视图" |
| 漫画分镜页 | 多格编号缩略页 | 用户说"漫画分镜"/"manga page" |
| 世界构建大图 | 3×3 / 9 格 | 用户说"世界构建"/"worldbuilding" |

## 参考

- [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) — 模板结构和 craft 规则来源
- [liangdabiao/Seedance2-Storyboard-Generator](https://github.com/liangdabiao/Seedance2-Storyboard-Generator) — 素材编号体系参考

---

## English Summary

`storyboard-prompter` is a Claude Code skill that turns a one-line idea into a single English text prompt for image-generation models (GPT-IMAGE-2 / Nano Banana / Seedream), so they draw an entire multi-panel storyboard in one shot — 3×2 / 3×3 / 4×4 / manga page.

Image models can already produce multi-panel storyboards in a single pass, but a naive idea-as-prompt yields unusable results: inconsistent characters across panels, muddy composition, rare actions drawn wrong, style drift. The bottleneck is not capability, it's constraint. This skill ships a constraint language: grid structure, shared art-direction lock, camera language per panel, and action-physics verification for rare/counterintuitive motions.

**In scope**: idea → 1 prompt → full multi-panel storyboard.
**Out of scope**: per-shot prompts, calling the API itself, director-style scripts with dialogue/SFX.

**Install (Claude Code)**: `npx skills add KKenny0/storyboard-prompter -a claude-code -g -y`. Triggers from natural language, no slash command needed.

**Built-in**: 6 style anchors (pencil / manga / cinematic / ink-wash / ghibli / cyberpunk) × 5 grid variants (film / expression / character sheet / manga page / worldbuilding).
