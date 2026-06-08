# 丁曹凯的个人网站

> 用AI和代码武装的交易系统爱好者

## 🚀 技术栈

- **框架**: [Astro](https://astro.build) v6
- **样式**: [Tailwind CSS](https://tailwindcss.com) v4
- **部署**: GitHub Pages（自动CI/CD）
- **内容**: Markdown/MDX

## 📂 网站结构

```
├── src/
│   ├── components/    # 复用组件（Header, Footer等）
│   ├── content/
│   │   ├── blog/      # 博客文章（Markdown）
│   │   ├── projects/  # 项目展示
│   │   └── strategies/# 量化策略文档
│   ├── layouts/       # 页面布局
│   ├── pages/         # 页面路由
│   │   ├── index.astro        # 首页
│   │   ├── blog/              # 博客
│   │   ├── projects/          # 项目
│   │   ├── strategies/        # 策略
│   │   └── about.astro        # 关于
│   └── styles/        # 全局样式
├── .github/workflows/ # GitHub Actions 自动部署
└── astro.config.mjs   # Astro 配置
```

## 📝 本地开发

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 构建生产版本
npm run build

# 本地预览
npm run preview
```

## 🚢 部署

推送到 `main` 分支后，GitHub Actions 自动构建并部署到 GitHub Pages。

## ✨ 特性

- ✅ 中文优化设计
- ✅ 响应式布局
- ✅ SEO 友好（Sitemap + RSS）
- ✅ 博客 / 项目 / 策略 三大内容板块
- ✅ 100/100 Lighthouse 性能（静态生成）
- ✅ Markdown & MDX 支持
