MATCH JOY 欢乐消消乐 - PWA 测试版

本次升级：
- 增加 PWA 安装配置，可在支持的浏览器中安装到桌面/手机主屏幕。
- 增加 Service Worker 缓存，首次在线打开并缓存后，可离线继续玩。
- 增加应用图标与应用清单。
- 修正通关奖励弹窗显示固定 +15、与实际金币奖励不一致的问题。

本地试玩：双击 index.html 可在电脑浏览器试玩，但安装与离线缓存需要 HTTPS 网站或 localhost。
建议免费部署到支持静态网站的 HTTPS 托管服务后，再用手机访问测试。

文件：
- index.html：页面结构
- style.css：界面与响应式样式
- game.js：游戏逻辑
- manifest.webmanifest：PWA 安装信息
- service-worker.js：离线缓存
- icon.svg：应用图标

注意：这仍是测试版，不是已上架的商业游戏。没有接入广告 SDK、联网账号或云端排行榜。
