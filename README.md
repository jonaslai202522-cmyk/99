# 小呆瓜导航 · GitHub Pages 部署包

## 文件说明
- `index.html` — 网站主页面（样式、脚本、数据兜底全内嵌，单独上传也能打开）
- `config.js` — 链接数据配置。以后要增删/修改链接，只改这个文件并上传覆盖即可，无需动 index.html
- `README.md` — 本说明

## 上传到 GitHub Pages
1. 登录 GitHub，新建一个仓库（建议公开），例如 `xiaodaigua-nav`。
2. 把本压缩包里的 `index.html`、`config.js`、`README.md` 三个文件上传到仓库根目录。
   （网页端 Add file → Upload files 即可，或 git push）
3. 进入仓库 **Settings → Pages**，Build and deployment 里 Source 选 **Deploy from a branch**，
   Branch 选 `main`，目录选 `/ (root)`，点 Save。
4. 等 1-2 分钟，访问地址：`https://你的用户名.github.io/仓库名/`

## 日常更新
- 改链接：只编辑 `config.js`（`var NAV_CONFIG = {...};`），上传覆盖即可。
- 改 QQ 群号 / 标题：编辑 `index.html`，搜索 `672460332` 或 `小呆瓜导航` 替换。

## 关于链接跳转淘宝 APP
页面里的链接大多是淘宝/天猫链接，在手机上点击会唤起淘宝 APP，这是淘宝链接本身的行为，网页端无法更改。
如需在浏览器内打开，可用电脑浏览器访问，或在淘宝 APP 中打开对应活动。

## 本地预览
直接双击 `index.html` 用浏览器打开即可，效果和线上一致。
