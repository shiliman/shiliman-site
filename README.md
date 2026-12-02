# 帕秋莉的自动回复 · shiliman

一个单文件静态站：帕秋莉·诺蕾姬的立绘 + 关键词自动回复。没有框架、没有构建、没有后端。

线上：<https://shiliman.github.io/shiliman-site/>

## 本地看

```bash
cd shiliman-site
python -m http.server 8137
```

打开 <http://127.0.0.1:8137/>。

## 部署到 GitHub Pages（三步，网页操作，不用命令行）

1. **建仓库**：打开 <https://github.com/new>，Repository name 填 `shiliman-site`，选 **Public**，不要勾 README/.gitignore，点 Create。
2. **上传文件**：在空仓库页点 **uploading an existing file**，把 `index.html`、`README.md` 和整个 `assets` 文件夹一起拖进虚线框，等进度条走完，点 Commit changes。
3. **开 Pages**：仓库 **Settings → Pages**，Source 选 **Deploy from a branch**，Branch 选 **main** + **/(root)**，Save。

等 1–2 分钟，地址是：

```
https://shiliman.github.io/shiliman-site/
```

> 国内访问 `github.io` 时快时慢，这是网络问题，不是站的问题。想要稳定可以之后再绑 Cloudflare Pages 或自己的域名。

## 改东西

| 想改 | 在哪 |
|---|---|
| 台词 / 关键词 | `index.html` 里的 `RULES`（12 组关键词 + 回复）、`FALLBACK`、`OPENERS` |
| 配色 | 文件顶部 `:root` 的 `--bg` / `--accent` / `--gold` 等变量 |
| 立绘 | 替换 `assets/portrait.webp`（保持 3:4、透明底） |
| 名字 / 副标题 | `<title>`、`.brand` 那行、hero 里的 `AUTOMATED REPLY` |
| 页脚署名 | 底部 `<footer>` |

改完直接刷新，不用构建。

## 它不做什么

- 不保存对话（刷新即忘）
- 不联网、不调模型、不需要 API Key
- 不收集任何数据

要真模型（DeepSeek / 本地 Ollama），需要加一个后端代理——**API Key 不能放在网页里**。

## 素材

- 立绘：`assets/portrait.png`（600×800，透明底），网页用的是转出来的 `portrait.webp`（123 KB）
- 图标：`assets/icon-64.png` / `icon-32.png`，来自 `tray.png`
- 配色与排版：手写 CSS，参考了图书馆纸张与夜班台灯的颜色

## 许可

页面代码随你处置。帕秋莉·诺蕾姬版权归上海爱丽丝幻乐团 / ZUN，立绘为同人创作，本站非商业。
