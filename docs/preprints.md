# 添加 arXiv 预印本

首页 Preprints 位于 Publications 之前，仅展示 `content/preprint/` 下的论文，按日期倒序排列。标题直接链接到 arXiv，不生成论文详情页，也不混入 Publications。

默认显示最新 4 篇；超过 4 篇时可用 Show all 展开其余论文，再用 Show less 收起。

每篇论文创建 `content/preprint/<slug>/index.md`：

```yaml
---
title: '论文标题'
authors:
  - Author One
  - admin
  - Author Three
date: '2026-11-01'
arxiv: 'https://arxiv.org/abs/实际编号'
---
```

请用真实信息替换示例。`admin` 显示并突出主页作者 Puzhuo Liu；作者顺序应与论文一致。本栏目按要求不标注共同第一作者或通讯作者。

`arxiv` 必须是 `https://arxiv.org/abs/<编号>`，支持带版本号的链接和旧式 arXiv 编号。错误链接会使构建失败，以免混入其他论文来源。`date` 使用 arXiv 首次公开日期。使用 `draft: true` 可暂时隐藏条目。

本地验证：使用仓库 GitHub Actions 指定的 Hugo Extended 0.119.0 运行 `hugo --minify`。
