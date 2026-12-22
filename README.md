# PetWork Meme Studio

## 本次更新
- 修正「什么图片效果最好」说明区的两列对齐。
- 方案一与方案二的说明文字现在共用同一条左边界。
- 桌面端保持图片/说明并排；窄屏自动调整为上下布局。
- 保留原有上传、预览、动画及导出功能。
- 两张示意图继续内嵌在 `index.html`，无需额外上传图片文件。

## 上传到 GitHub Pages
1. 打开你的 GitHub 仓库。
2. 进入仓库根目录（Code 页面）。
3. 选择 Add file → Upload files。
4. 解压本 ZIP，把 `index.html` 和 `README.md` 上传到仓库根目录。
5. 如果 GitHub 提示同名 `index.html` 已存在，选择替换/提交更新。
6. 点击 Commit changes。
7. 打开 Settings → Pages，确认 Source 为 Deploy from a branch，Branch 为 `main`，Folder 为 `/ (root)`，点击 Save。
8. 等待 Actions 中 Pages 部署完成，再访问 `https://你的用户名.github.io/仓库名/`。

注意：上传时不要把整个 ZIP 文件直接当网页上传；要先解压，再上传里面的 `index.html`。如果仓库已经启用 Pages，通常只需替换 `index.html` 并提交即可。
