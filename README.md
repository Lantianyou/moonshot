# lantianyou.com

最合理的方案不是 React、Next.js 或 Vue，而是纯静态页部署到 Cloudflare Pages。

原因：

- 需求只有一个：访问域名时展示一张图片。
- 不需要前端路由、SSR、API、构建产物管理。
- Cloudflare Pages 直接托管静态文件，配置最少，后续维护成本最低。

当前目录就是可部署内容：

- `index.html`
- `moon.0352.jpg`

## 本地预览

```bash
python3 -m http.server 8000
```

然后访问 `http://localhost:8000`。

## 部署到 Cloudflare Pages

如果你现在只是想尽快把图片挂到 `lantianyou.com`，建议用 Direct Upload。
如果你以后希望 `git push` 自动发布，那就应该一开始直接选 Git integration，因为 Direct Upload 项目后续不能切换成 Git integration。

### 方案 1：Dashboard 直接上传

1. 打开 Cloudflare Dashboard。
2. 进入 `Workers & Pages`。
3. 创建 Pages 项目。
4. 选择直接上传（Direct Upload / Drag and drop）。
5. 上传当前目录中的静态文件。
6. 在项目里把自定义域绑定到 `lantianyou.com`。

注意：

- 如果 `lantianyou.com` 已经在当前 Cloudflare 账号下作为 zone 托管，Pages 绑定 apex 域名时会自动处理对应 DNS。
- 不要只手动加一条指向 `*.pages.dev` 的记录而不在 Pages 项目里先绑定这个域名，否则 Cloudflare 文档说明这种方式可能导致域名解析失败或出现 `522`。

### 方案 2：Wrangler 命令行

```bash
npx wrangler pages project create
npx wrangler pages deploy .
```

部署完成后，在 Pages 项目的 `Custom domains` 中添加 `lantianyou.com`。
