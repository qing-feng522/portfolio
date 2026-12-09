# 吕浩 · 个人网站

单页个人站，纯静态、零依赖、无构建。域名：[qingfeng-522.site](https://qingfeng-522.site/)。

- 页面：`index.html`（概览 / 关于 / 项目 / 技能 / 联系）
- 搜索：`robots.txt`、`sitemap.xml`
- 联系：19170280415@163.com · [GitHub](https://github.com/qing-feng522)

## 本地预览

在本目录启动静态服务后打开 http://127.0.0.1:8080/

```powershell
python -m http.server 8080
```

## 上线到 qingfeng-522.site

把本目录里的 `index.html`、`robots.txt`、`sitemap.xml` 放到任意静态托管的网站根目录。域名解析指向该托管后即可访问。

常见两种接法：

1. **GitHub Pages**：仓库设为公开，Pages 源选根目录，并在仓库根目录放一个内容为 `qingfeng-522.site` 的 `CNAME` 文件。域名服务商添加 `CNAME` 记录，主机记录 `@` 或 `www`，记录值按 GitHub 文档填写（自定义域通常是 `<用户名>.github.io`）。
2. **对象存储 / 云静态托管**：上传上述三个文件到网站根目录，在域名解析里把 `qingfeng-522.site` 指到托管商给出的 CNAME 或 A 记录。

HTTPS 一般由托管商自动签发。解析生效通常需要几分钟到几小时。
