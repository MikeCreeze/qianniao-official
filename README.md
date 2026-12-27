# 千鸟official · 聊天模拟器

复刻 QQ 群「千鸟official」氛围的单页聊天模拟器。打开网页、设置昵称即可进群，群友会用真实群聊语料接话，也可以直接 `@` 指定群友；AI 默认开启，由顶栏开关控制。

在线访问：<https://mikecreeze.github.io/qianniao-official/>

- 50 位群友、14,133 条语料、11,000 组真实回复对
- 本地语料优先，AI 失败或到达上限时自动回退本地，断网也能玩
- AI 默认开启，顶栏一键开关；DeepSeek 密钥只保存在服务端代理的环境变量中，网页和本仓库都不包含密钥
- 服务端限额：全站每天最多 600 次 AI 调用，单 IP 每分钟最多 10 次、每天最多 150 次
- 移动端适配：窄屏下成员列表收进左上角菜单

## 架构

- 前端：本仓库的 `index.html`，通过 GitHub Pages 发布
- AI 代理：Netlify Function `/api/chat`（站点 `qianniao-ai.netlify.app`），服务端保存 DeepSeek 密钥并转发请求

## 本地运行

直接双击打开 `index.html` 即可；或在本目录启动任意静态服务器：

```powershell
# Node.js
npx serve .
# 或 Python
python -m http.server 8000
```

本地预览时 AI 请求会因为来源限制被代理拒绝，页面会自动退回本地语料；完整功能请访问在线站点。

## 发布

本仓库通过 GitHub Pages 发布，源为 `main` 分支根目录。更新站点只需替换 `index.html` 并推送。

## 隐私说明

- 公开版本已移除全部成员 QQ 号，仓库内不包含任何 API Key。
- 聊天语料来自真实群聊，可能包含过激/不当言论或个人信息，仅供群内娱乐，请勿用于骚扰或人肉。如当事人提出异议，请停止传播并联系维护者删除。
