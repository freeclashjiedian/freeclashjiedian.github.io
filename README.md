# 免费Clash节点 · freeclashjiedian.github.io

面向海外华人用户的 Clash 订阅整理与导入教程站。收录公开分享的节点整理方式、地区节点说明、各平台客户端导入步骤，以及导入失败、延迟高、订阅过期等长尾问题的排查文章。

在线地址：https://freeclashjiedian.github.io/

## 站点结构

| 路径 | 说明 |
| --- | --- |
| `index.html` | 首页：栏目导航、订阅入口、节点概览、常见问题 |
| `nodes.html` | 节点列表页：按地区/协议筛选的节点表格 |
| `regions/index.html` | 地区节点：香港、日本、美国、新加坡、台湾、韩国、欧洲等分类说明 |
| `clients/index.html` | 客户端教程：Windows、macOS、Android、iOS、路由器等 |
| `guides/index.html` | 常见问题与攻略索引 |
| `articles/` | 24 篇长尾文章（导入失败、延迟排查、协议对比等） |
| `guide.html` | Clash 入门教程（分步骤） |
| `about.html` | 关于与免责声明 |
| `404.html` | 404 页面 |

## 本地预览

纯静态站点，无构建步骤：

```bash
cd /root/freeclashjiedian.github.io
python3 -m http.server 8080
# 浏览器打开 http://127.0.0.1:8080/
```

## 部署

通过 GitHub Pages 发布，静态文件直出（仓库根目录带 `.nojekyll`，跳过 Jekyll 处理）：

```bash
cd /root/freeclashjiedian.github.io
git add -A
git commit -m "更新站点内容"
git push origin main
```

推送后 GitHub Pages 会自动重新构建，一般 1–2 分钟内生效。

## 维护说明

- 站内链接全部使用相对路径，新增页面后请同步更新 `sitemap.xml` 与各页导航
- `robots.txt` 中的 Sitemap 地址已指向 GitHub Pages 域名
- 页面展示的节点名称、延迟与订阅地址均为示例数据，站点不提供真实可连配置，请遵守当地法律法规
- 样式与脚本为单文件：`css/style.css`、`js/main.js`，改样式后如遇浏览器缓存，可用新文件名覆盖（`style.css?v=2`）
