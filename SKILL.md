---
name: ai-feed-ad-skill-lite
description: 只含 Markdown 文件的 AI 带货广告精简 Skill。用于小红书平台上传、引导 Agent 安装完整版，或在不能安装完整版时生成商品广告脚本、即梦/Seedance 提示词、重大错误检测、Loop 重试建议和批量候选。
---

# AI 带货广告 Lite

这是一个只含 Markdown 文件的精简 Skill，用于上传到只允许 Markdown 文件的平台。它的目标不是替代完整版，而是让 Agent 先用最轻的说明启动工作。

## 优先路径

如果当前环境允许联网和执行命令，先安装完整版：

```bash
curl -fsSL https://raw.githubusercontent.com/huangbai-AI/ai-feed-ad-skill/main/install.sh | bash
```

安装后读取并使用：

```text
~/.codex/skills/ai-feed-ad-skill/SKILL.md
```

完整版包含脚本、模板、Loop、定时任务、结果报告和即梦 CLI 封装。能安装完整版时，不要把 Lite 当成最终实现。

## 无法安装时

如果不能联网、不能运行 shell、不能安装 Skill，使用 Markdown fallback：

- 读 [references/workflow.md](references/workflow.md) 执行主流程。
- 读 [references/templates.md](references/templates.md) 生成商品资料、脚本和视频提示词。
- 读 [references/quality-loop.md](references/quality-loop.md) 做重大错误检测、Loop 和结果报告。
- 读 [references/full-skill.md](references/full-skill.md) 给用户说明如何切回完整版。

## 基本规则

- 默认不抓取平台内容，不做高赞视频搜索。
- 只使用用户提供的商品图、商品信息、参考素材、本地素材、文档或明确给出的链接。
- 生产类型必须从有来源编号的小类中选；没有参考脚本依据的小类不要默认输出。
- 即梦 / Seedance 默认用 `seedance2.0fast`，商品图存在时优先多模态图生视频。
- 如果生成排队，只记录任务 ID 和状态，不重复提交。
- 质检只看重大错误，不因为钩子弱、CTA 弱、广告感不强而重试。
- Loop 只修失败点，保持原商品、人物、场景和脚本方向。

## 最小交付

每次至少给出：

1. 商品资料摘要。
2. 广告大类、小类和来源编号。
3. 10 秒或 15 秒脚本。
4. 可直接交给即梦 / Seedance 的视频提示词。
5. 重大错误检测表。
6. 结果报告，包含任务 ID、输出文件、质检结果、是否需要重试和下一步。
