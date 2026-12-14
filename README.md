# zh-plain-voice · 中文人话与代笔

给 AI 用的一份 skill：把中文写成人话、按某个人的口吻代笔、写「我说 → 他会说」对照表时，**先逐字核对原文，再动笔**。

## 里面有什么

- `SKILL.md` — 触发词、三条硬规则、交付前自查、安装方法
- `references/chinese-plain-voice.md` — 中文口语词表（禁 AI 腔词 / 保留原词的清单 / 句法）
- `references/incident-fabricated-quotes.md` — 一次真实事故的复盘：13 条「他会说」里 10 条是编的，怎么被发现、怎么用 diff 核实、之后定了什么规矩

## 一句话

> AI 最容易犯的错，不是想错，而是**把生成当成了核对**：念着顺口的句子，就当成对方说过的话。这份 skill 就是给这一步加一道强制检查。

## 安装

```
~/.hermes/skills/zh-plain-voice/     # Hermes Agent
~/.claude/skills/zh-plain-voice/     # Claude Code
```

把整个目录拷进去即可，`SKILL.md` 自带 frontmatter。

## 许可

MIT。欢迎拿去改成你自己的口吻样本——`references/chinese-plain-voice.md` 里的词表是拿一个人的真实原话校准出来的，照这个方法换成你自己的即可。
