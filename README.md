> 🌐 英文版 README：[README_EN.md](README_EN.md)

# giant-hand-miniature-world

一个 Claude Code / Codex skill：给定任意一本书、一部电影、一段回忆录或一个历史事件，生成"巨手用复古钢笔在纸上书写，笔尖流出处涌现出指甲盖大小的微缩场景"这一视觉风格的图像 prompt。

<p align="center">
  <img src="examples/example-le-petit-prince.png" width="420" alt="示例：小王子" />
  <br/>
  <sub>示例：以《小王子》为输入生成的效果图</sub>
</p>

## 目录

- [这个 skill 解决的问题](#这个-skill-解决的问题)
- [目录结构](#目录结构)
- [安装方式](#安装方式)
- [使用示例](#使用示例)
- [版权提醒](#版权提醒)
- [致谢](#致谢)

## 这个 skill 解决的问题

"巨手 + 微缩场景"这个视觉母题在 AI 生图圈已经比较常见，单靠模板套用很容易生成一张"看着眼熟"的图。这个 skill 的核心不是模板本身，而是**策展逻辑**——按一套明确的筛选标准（见 [`references/curation-rubric.md`](references/curation-rubric.md)），从一部作品里挑出真正有辨识度、非大众答案的场景组合，再拼装成最终 prompt。

## 目录结构

```
giant-hand-miniature-world/
├── README.md                          ← 中文版说明（本仓库默认）
├── README_EN.md                       ← 英文版说明
├── SKILL.md                           ← 主流程文件，Claude 读取此文件了解完整工作流
├── references/
│   ├── curation-rubric.md             ← 选材策展标准（这是本 skill 真正的护城河）
│   └── prompt-template.md             ← 基础 prompt 模板 + 可调参数替换表
└── examples/
    └── example-le-petit-prince.png    ← 示例效果图（原始锚点 prompt 生成）
```

- `SKILL.md` 是入口，定义了触发条件（什么样的用户输入会激活这个 skill）和两阶段工作流程（策展筛选 → 参数拼装）
- `references/` 下的两个文件是 `SKILL.md` 运行过程中会主动读取的支撑文件，不是可有可无的附属说明
- `examples/` 放效果参考图，方便新用户直接感受这个 skill 大致会产出什么风格的东西

## 安装方式

```bash
git clone <this-repo-url> ~/.claude/skills/giant-hand-miniature-world
```

（具体安装目录以你使用的 Claude Code / Codex 版本约定为准，参考同类 skill 的安装惯例即可）

## 使用示例

```
用户："给《百年孤独》做一张图，巨手微缩世界那种风格"

Claude（阶段一，策展）：
  给出 2~3 组候选场景组合，避开"家族树""马孔多"这类最大众答案，
  往"香蕉园大屠杀 + 黄蝴蝶 + 冰块"这类具体、有化学反应的细节组合挖

用户："用组合 B"

Claude（阶段二，拼装）：
  输出 1~2 个可直接使用的完整英文 prompt，
  含书写工具/光线/纸张质感等参数，末尾带 --ar 9:16
```

也支持只跑阶段一（"先给我几组候选场景看看，还不用出完整 prompt"），或者对非"书"的输入（电影、人物传记、历史事件）同样触发。

## 版权提醒

原著/公版内容（如小王子、百年孤独）风险较低。对于**近年仍在版权保护期、且已被电影/剧集视觉定型**的 IP（漫威、哈利波特电影版等），skill 会提醒优先基于原著文字描述意象，而非照搬电影美术设计，以降低生成风控和版权风险。这不是一个绝对保证，使用者仍需自行判断具体输出是否合规。

## 致谢

视觉母题的初始 prompt 灵感部分参考自 [gc-minimal-zine-poster](https://github.com/LiamGvchi/gc-minimal-zine-poster) 的 skill 封装思路（brief → 编译成固定风格模板 → 输出 prompt/图像）。
