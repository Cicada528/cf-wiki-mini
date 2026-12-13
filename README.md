# WikiMini

一个文件、一个数据库，就能跑起来的极简 Wiki 站。部署在 Cloudflare Workers + D1。

**English**: A minimal wiki engine running on a single Cloudflare Worker with D1. No build step, no framework, ~12 KB first paint. [English README](README.en.md)

---

## 特性

| 特性 | 说明 |
|---|---|
| 单文件后端 | 整个站点是一个 `worker.js`（路由 + SSR + API） |
| 无构建 | 前端是原生 JS，不需要 webpack/vite |
| SSR 条目页 | `/entry/{slug}` 服务端输出标题、摘要、正文、面包屑，搜索引擎可抓全文 |
| 移动端适配 | 视口自适应 + 桌面/手机版切换（`?m=pc` / `?m=mobile`） |
| 图片外链化 | base64 内联图转 WebP，独立路由 + 一年强缓存 |
| 缓存键版本化 | 改代码换 build key，不会喂旧页面 |
| 浏览计数 | 前端上报 + CDN 缓存场景下仍可计数 |
| SEO 就绪 | sitemap.xml、favicon、JSON-LD、canonical、OG 标签、爬虫放行 |
| 自带接口文档 | `/api-docs` 页面列出全部公开接口 |

## 快速开始

```bash
# 1. 安装 wrangler
npm i -g wrangler

# 2. 创建 D1 数据库
wrangler d1 create wikimini

# 3. 把返回的 database_id 填进 wrangler.toml

# 4. 建表 + 导入示例数据
wrangler d1 execute wikimini --remote --file=schema.sql
wrangler d1 execute wikimini --remote --file=seed.sql

# 5. 改 worker.js 顶部占位符（见下）
# 6. 部署
wrangler deploy
```

部署后在 Cloudflare 后台给域名加一条 Worker 路由（或使用 `*.workers.dev` 子域）。

## 需要替换的占位符

`worker.js` 里所有 `__XXX__` 都要替换成你自己的内容：

| 占位符 | 含义 |
|---|---|
| `__SITE_URL__` | 站点域名，如 `https://wiki.example.com` |
| `__SITE_NAME__` | 站点全名 |
| `__SITE_SHORT__` | 站点简称（logo 旁文字） |
| `__SITE_TAGLINE__` | 副标题 |
| `__SITE_DESC__` | 站点描述（meta） |
| `__SITE_DISCLAIMER__` | 页脚免责声明 |
| `__CONTACT__` | 页脚联系方式 |
| `__CHANNEL_URL__` / `__CHANNEL_TITLE__` | 左上角图标跳转链接与提示 |
| `__BRAND_SLUG__` | 展示品牌素材的条目 slug（没有就填一个不存在的值） |

一条命令批量替换：

```bash
sed -i 's/__SITE_URL__/https:\/\/wiki.example.com/g; s/__SITE_NAME__/我的维基/g' worker.js
```

## 数据结构

```sql
entries(id, slug, title, kind, summary, body, tags, updated_at, views, rank, cover)
covers(slug, data)
```

- `kind`：`anime` / `character` / `staff`，对应侧栏分类
- `body`：用 `## 标题` 分章节，前端自动生成目录
- `cover`：填 `/cover/{slug}` 走数据库图，或填外链 URL
- `covers.data`：图片的 base64，通过 `wrangler d1 execute` 或 API 写入

## 公开接口

| 接口 | 说明 |
|---|---|
| `GET /api/entries` | 列表，支持 `q` `kind` `tag` `limit` `offset` |
| `GET /api/entry/{slug}` | 详情 |
| `GET /api/related/{slug}` | 相关推荐 |
| `GET /api/stats` | 全站统计 |

完整说明见站内 `/api-docs`。

## 目录

```
worker.js     后端 + 前端（单文件）
schema.sql    建表语句
seed.sql      示例数据
wrangler.toml 部署配置
```

## License

MIT
