# 虾米伙伴 .cn 域名跳转

将 `xiamimate.cn` 与 `www.xiamimate.cn` 的访客引导至 [xiamimate.com](https://xiamimate.com/)。通过 GitHub Pages 托管，无需原阿里云服务器。

## 上线状态（2026-11-29）

- 已将阿里云 DNS 中的主域名 A 记录与 `www` CNAME 迁至 GitHub Pages，TTL 为 10 分钟。权威 DNS 和公网 DNS 查询均已返回新配置。
- 已在浏览器验证主域名和 `www` 的 HTTP、HTTPS 入口自动前往 `https://xiamimate.com`，并保留查询参数和 `#applications` 锚点。
- 移除后重新绑定自定义域名，已完成证书签发；证书覆盖 `xiamimate.cn` 与 `www.xiamimate.cn`，两个 HTTPS 地址均通过证书校验并正常响应。
- GitHub Pages 已开启强制 HTTPS，HTTP 请求会先升级为 HTTPS，再由跳转页面前往主站；无需阿里云服务器。

证书排障参考：[GitHub Pages HTTPS 官方说明](https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https)。

## 行为

- 浏览器自动前往固定目标 `https://xiamimate.com`，保留原路径、查询参数和页面锚点。
- GitHub Pages 默认项目地址中的仓库前缀会被移除。
- `404.html` 提供同样的跳转逻辑，兼容历史深层链接。
- 禁用 JavaScript 时通过 HTML 刷新前往主站首页，并保留可点击的入口。
- 这是浏览器静态跳转，不是 HTTP 301/308。未知路径在 GitHub Pages 上先返回 404，再由页面跳转。

## 部署

GitHub Pages：`main` 分支根目录，自定义域名 `xiamimate.cn`，已启用强制 HTTPS。

阿里云 DNS 中仅调整网站记录，保留邮件、域名验证等其他记录：

| 主机记录 | 类型 | 记录值 |
| --- | --- | --- |
| @ | A | 185.199.108.153 |
| @ | A | 185.199.109.153 |
| @ | A | 185.199.110.153 |
| @ | A | 185.199.111.153 |
| www | CNAME | cherler.github.io |

更新页面时同步 `index.html` 与 `404.html`。先在 GitHub Pages 绑定域名，再修改 DNS，避免域名指向未绑定的站点。
