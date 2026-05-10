# 未明观测

基于 [AstroPaper](https://github.com/satnaing/astro-paper) 改造的个人博客，使用 Astro 构建，支持：

- 标签、归档、RSS
- Pagefind 全文搜索
- 动态 OG 图
- `/blog/*` 到 `/posts/*` 的兼容跳转

## 开发

```bash
npm install
npm run dev
```

## 构建

```bash
npm run build
```

文章内容位于 `src/data/blog/`，站点配置位于 `src/config.ts`。
