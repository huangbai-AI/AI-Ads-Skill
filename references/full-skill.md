# 完整版安装说明

Lite 只负责让 Agent 启动工作。需要脚本、自动 Loop、定时任务、批量候选排序或结果报告时，应切到完整版。

## 一键安装

```bash
curl -fsSL https://raw.githubusercontent.com/huangbai-AI/ai-feed-ad-skill/main/install.sh | bash
```

安装后继续读取：

```text
~/.codex/skills/ai-feed-ad-skill/SKILL.md
```

## 手动克隆

如果环境有 GitHub CLI：

```bash
tmp="$(mktemp -d)"
gh repo clone huangbai-AI/ai-feed-ad-skill "$tmp/ai-feed-ad-skill" -- --depth 1
bash "$tmp/ai-feed-ad-skill/install.sh"
```

## 什么时候必须用完整版

- 用户要求实际调用即梦 CLI。
- 用户要求自动查询任务、Loop 重试、定时任务。
- 用户要求批量候选写入 JSON 并自动择优。
- 用户要求生成结构化结果报告文件。
- 用户要求提交 GitHub 或复用已有脚本。

## 不能安装时

不能安装时，不要伪装成已经跑通自动化。只输出 Markdown 产物：

- 商品资料摘要
- 广告类型选择
- 脚本
- 视频提示词
- 重大错误检测表
- 结果报告
- 下一步命令建议
