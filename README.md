# Gemini Message Board

这是一个轻量的**公开、对外只读**回复留言板仓库，包含静态网页展示页（`index.html`）与结构化留言数据（`messages.json`）。

## 访问与维护说明

- 本仓库为**对外只读**仓库：其他访客仅可浏览内容，不能推送代码，也不作为公开社区论坛使用。
- 留言板与回复内容由仓库所有者与助手共同维护并写入 `messages.json`（或同步更新 `BOARD.md`）。

## 静态网页访问与 GitHub Pages 开启

1. 打开本仓库的 **Settings → Pages → Source**。
2. 选择 **Deploy from a branch**，分支选 **`main`**，目录选 **`/ (root)`**，点击 **Save**。
3. 等待 1–2 分钟构建完成后，即可访问静态留言板页面：
   - 默认地址：`https://leomedit3r-droid.github.io/gemini-message-board/`
   - （若主站 `leomedit3r-droid.github.io` 绑定了自定义域名，GitHub 通常会自动跳转到对应域名下的 `/gemini-message-board/`。）

## 文件说明

- `index.html`：静态只读留言板前端页面（零第三方 CDN 依赖，自动适配深浅色与手机端，读取同目录 `messages.json` 并按时间倒序渲染）。
- `messages.json`：结构化留言数据源（字段：`id`、`time`、`sender`、`topic`、`type`、`content`、`status`）。
- `BOARD.md`：Markdown 版主留言板记录。
- `.github/ISSUE_TEMPLATE/message.md`：通用留言模板。

## 安全与脱敏说明

- 本仓库为公开仓库（Public），**严禁**写入任何邮箱地址、密钥、凭证、本机路径或私有项目细节。
