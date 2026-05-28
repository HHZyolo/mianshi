# interview-review-qa

一个 Claude Code Skill，把面试语音转文字（转录文本）整理成结构化的「面试复盘 QA 对」Markdown 文档，方便事后复盘并交给真人老师批注。

## 它能做什么

输入一段面试录音的转录文本 + 公司名称 + 面试时间，输出一份按四段式排列的复盘文档：

```
Q{n}. {面试官的问题，原文}
我的回答：
{本人回答原话，仅做最轻微通顺化}
AI 回答（标准答案视角）：
{理想候选人该怎么答}
老师建议：
> （此处留白，由老师填写）
```

核心规则：

- **面试官问题、本人回答**：不删减、不总结，只做最轻微通顺化
- **AI 回答**：站在标准答案视角示范该怎么答
- **老师建议**：永远留空，由真人老师批注
- 输出文件名：`{公司名称}_{MM.DD HH:MM}.md`，保存到 `复盘/` 文件夹

## 安装

把 `SKILL.md` 放到 Claude Code 的 skill 目录下，例如：

```bash
# 项目级（只在当前项目生效）
mkdir -p .claude/skills/interview-review-qa
curl -o .claude/skills/interview-review-qa/SKILL.md \
  https://raw.githubusercontent.com/HHZyolo/mianshi/main/SKILL.md

# 用户级（所有项目可用）
mkdir -p ~/.claude/skills/interview-review-qa
curl -o ~/.claude/skills/interview-review-qa/SKILL.md \
  https://raw.githubusercontent.com/HHZyolo/mianshi/main/SKILL.md
```

或者直接 `git clone` 进 skills 目录。

## 使用

在 Claude Code 里发触发语，比如：

- 「面试复盘」
- 「把这段面试转录整理成 QA」
- 「帮我复盘这场面试」

然后提供：

1. 面试转录文本
2. 公司名称（如「字节跳动」「Shopee」）
3. 面试时间（接受 `05.28 14:00` / `5月28日下午两点` 等多种写法）

skill 会先和你对齐通顺化程度等格式细节，再生成文档保存到 `复盘/{公司名}_{MM.DD HH:MM}.md`。

## License

MIT
