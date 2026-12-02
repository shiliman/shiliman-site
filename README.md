# shiliman-site

帕秋莉的自动回复——单文件静态小站。

- `index.html`：全部内容（样式、脚本、SVG 插画内联）
- 无构建、无依赖、无后端
- 体积约 26 KB

## 本地预览

双击 `index.html` 即可，或：

```powershell
python -m http.server 8137
# 打开 http://127.0.0.1:8137/
```

## 上线（两种，都免费）

### A. GitHub Pages

1. 新建仓库，名字随意（如 `shiliman-site`），把 `index.html` 推上去
2. 仓库 Settings → Pages → Source 选 `main` 分支、`/ (root)` → Save
3. 约 1 分钟后可访问 `https://<用户名>.github.io/shiliman-site/`

### B. Cloudflare Pages（国内相对稳）

1. Cloudflare 控制台 → Workers & Pages → Create → Pages → Connect to Git
2. 选仓库，构建命令留空，输出目录填 `/`
3. 部署完给 `https://shiliman-site.pages.dev`

## 域名

| 方案 | 地址 | 费用 |
|---|---|---|
| 平台子域 | `shiliman-site.pages.dev` | 0 |
| GitHub 子域 | `<用户名>.github.io/shiliman-site` | 0 |
| 自有域名 | `shiliman.com` / `shiliman.site` 等 | 60–100 元/年 |

自有域名在 Cloudflare/阿里云买完后，到 Pages 项目的 Custom domains 里绑定并加一条 CNAME 即可；国内托管需要备案，Cloudflare 不需要。

## 改内容的地方

- 台词：`index.html` 里 `const RULES = [...]`（关键词 → 回答数组）与 `FALLBACK`
- 开场白：`const OPENERS`
- 配色：`:root` 里的 CSS 变量
- 插画：`<svg viewBox="0 0 400 480">` 整段

## 接真模型（可选）

当前是规则回复，不联网。要接 DeepSeek / Ollama，必须加一层后端代理（API Key 不能出现在网页里），可选：

- Cloudflare Worker 转发到 `api.deepseek.com`
- 本机 Ollama + 内网穿透（只自己用）

需要时再做。

## 版权

帕秋莉·诺蕾姬 © 上海爱丽丝幻乐团 / ZUN。本页为非商业同人练习，插画为手写 SVG，未使用他人图片。
