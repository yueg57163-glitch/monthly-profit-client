月度盈利表客户端 PWA 更新包 v2

本包是用于替换 GitHub 仓库旧版本的更新包。

更新步骤：
1. 解压本 ZIP。
2. 打开 GitHub 仓库 monthly-profit-client。
3. 进入 Code 页面，点击 Add file -> Upload files。
4. 将本包内 index.html、sw.js、manifest.webmanifest、icon-192.png、icon-512.png 上传到仓库根目录。
5. 选择覆盖同名旧文件，提交 Commit changes。
6. 等待 GitHub Pages 部署完成后，打开固定网址并刷新一次。

本版更新点：
- 第二、第五张画布顶部状态栏共用可编辑时间与电量。
- 保留五张独立画布和此前的编辑功能。
- Service Worker 缓存版本升级为 v2，联网时检查新 index.html。

说明：
网页内容发布后，已安装客户端联网会检查更新；并非 ChatGPT 对话自动推送。若修改了本地数据，发布升级前请先备份。
