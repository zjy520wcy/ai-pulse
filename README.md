# AI Pulse — Intelligence Briefing

AI 新闻聚合平台，实时追踪人工智能领域最新动态。

## 功能模块

- **新闻** — 左侧粒子动画 Hero + 实时热搜排名 + 图文文章流（筛选 / 分页 / 订阅源侧栏）
- **订阅源** — 精选 AI 技术博客与资讯平台列表，含文章数、优质数、阅读量统计
- **GitHub 趋势** — 追踪 Star 飙升项目，卡片式展示
- **精选推送 (Pro)** — 每周 AI 新闻重要性排名周刊，左侧目录 + 右侧详情

## 技术栈

- **HTML5** 单文件 SPA
- **Tailwind CSS** (CDN)
- **Lucide Icons** (CDN)
- **Canvas API** — 神经网络粒子动画
- **Fonts** — Syne / Manrope / JetBrains Mono

## 本地开发

```bash
# 方式 1: 直接打开
open index.html

# 方式 2: 本地服务器
npx serve .
```

## 协作开发流程

1. Fork 或 Clone 此仓库
2. 创建新分支: `git checkout -b feature/your-feature`
3. 修改代码并提交: `git commit -m "feat: 描述你的修改"`
4. 推送并创建 PR: `git push origin feature/your-feature`

## 部署

本项目通过 Netlify 自动从 `main` 分支部署。Push 到 `main` 即自动更新线上版本。

## License

MIT
