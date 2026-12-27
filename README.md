# 千鸟official · 聊天模拟器

复刻 QQ 群「千鸟official」氛围的单页聊天模拟器。纯静态站点，无需后端：打开网页、设置昵称即可进群，群友会用真实群聊语料接话，也可以直接 `@` 指定群友。

在线访问：<https://mikecreeze.github.io/qianniao-official/>

- 50 位群友、14,133 条语料、11,000 组真实回复对
- 本地语料优先，断网也能玩
- 可选接入 DeepSeek：在「AI 混合」面板填入自己的 API Key 即可开启（Key 只保存在当前浏览器 `localStorage`，不会上传到本仓库）
- 移动端适配：窄屏下成员列表收进左上角菜单

## 本地运行

直接双击打开 `index.html` 即可；或在本目录启动任意静态服务器：

```powershell
# Node.js
npx serve .
# 或 Python
python -m http.server 8000
```

## 发布

本仓库通过 GitHub Pages 发布，源为 `main` 分支根目录。更新站点只需替换 `index.html` 并推送。

## 隐私说明

- 公开版本已移除全部成员 QQ 号，仓库内不包含任何 API Key。
- 聊天语料来自真实群聊，可能包含过激/不当言论或个人信息，仅供群内娱乐，请勿用于骚扰或人肉。如当事人提出异议，请停止传播并联系维护者删除。
