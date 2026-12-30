# 部署指南

这是一个单文件网页，不需要服务器。用户填自己的 API Key，浏览器直接连 AI 服务商。

## 部署到 GitHub Pages

1. Fork 本仓库
2. 仓库 → **Settings → Pages** → Source 选 `Deploy from a branch`，分支 `main`，目录 `/ (root)`
3. 等 1–2 分钟，访问 `https://你的用户名.github.io/kpi-self-review/`

## 本地使用

双击 `index.html` 即可。

## 换模型

改 `index.html` 里的 `OPENROUTER_MODEL` 或 `ANTHROPIC_MODEL`。

## 为什么不再提供中转服务器代码

旧版附带的 Cloudflare Worker 没有身份验证：任何人知道地址，都能用部署者的 Key 调用模型。如果你部署过它，请停用该 Worker，并更换里面的 Key。
