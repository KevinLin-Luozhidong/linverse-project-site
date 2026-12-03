# linverse-project-site

Linverse 项目站（静态单页），从 Muse 空间 `linverse-xiang-mu-wang-zhan` 导出。

- 入口：`index.html`（单文件，已内联样式，无外部资源）
- 部署：Cloady Git 部署，nginx 监听 **3000**（Cloady 给 Git 部署服务分配的端口，写 8080 会起不来）
- 自定义域名：待用户选定子域名后再绑（2026-12-03 用户已否决 `about.linverse.us.ci`，新名字待定；**不要绑 about，也不要在 DNS 加 about 的记录**）
- 正式应用入口不受影响：`linverse.us.ci` 仍指 Cloady 的 Linverse 应用反代，不要动它

相关链接：

- Linverse 应用：https://linverse.us.ci
- 原站：https://linverse.vercel.app
- 源码：https://github.com/KevinLin-Luozhidong/Linverse
