# 免费Clash节点

免费Clash节点是一个面向海外华人的 Clash 订阅整理与导入教程站。站点把公开分享节点的整理方式、地区节点说明、客户端导入步骤和常见故障排查集中在一个纯静态页面里，方便用户从「找到订阅」走到「导入客户端」再到「排查连接问题」。

在线地址：https://freeclashjiedian.github.io/

> 免责声明：本站订阅入口、节点名称、地区、协议和延迟均为示例数据，不提供真实可连接配置。内容仅用于展示整理方法和通用排查思路，请自行遵守所在地法律法规与网络服务条款。

## 站点导航

| 页面 | 地址 | 内容 |
| --- | --- | --- |
| 首页 | https://freeclashjiedian.github.io/ | 栏目入口、示例订阅、节点概览、最新攻略 |
| 免费节点 | https://freeclashjiedian.github.io/nodes.html | 港、台、日、韩、新、美、英、德等示例节点表，支持地区筛选 |
| 入门教程 | https://freeclashjiedian.github.io/guide.html | Clash 五步上手：准备客户端、添加订阅、更新配置、选择节点、开启代理 |
| 地区节点 | https://freeclashjiedian.github.io/regions/ | 地区线路特征与对应排查文章入口 |
| 客户端教程 | https://freeclashjiedian.github.io/clients/ | Windows、macOS、Android、iOS、OpenClash、Stash 等导入教程入口 |
| 常见问题 | https://freeclashjiedian.github.io/guides/ | 导入失败、更新失败、订阅过期、延迟高等问题入口 |
| 全部攻略 | https://freeclashjiedian.github.io/articles/ | 47 篇长尾攻略索引，按主题分组 |
| 关于与声明 | https://freeclashjiedian.github.io/about.html | 站点定位、内容来源、隐私说明与免责声明 |

## 内容结构

### 订阅导入与更新

覆盖各平台从粘贴订阅 URL 到更新配置的完整路径，以及地址错误、客户端版本过旧、订阅源不可用、本地缓存等常见失败点。

- Windows、macOS、Android、iOS 客户端导入
- Clash Verge、OpenClash、Stash、Mihomo Party 导入
- 订阅导入失败、更新失败、过期或为空排查
- 订阅链接格式与有效性判断

### 地区节点与延迟

按地区说明线路特征和排查顺序，帮助区分「节点本身不可用」和「本地网络导致的高延迟」。

- 香港、台湾、日本、韩国、新加坡节点说明
- 美国、英国、德国等跨洲线路延迟预期
- 高峰拥堵、订阅失效、单节点故障的排查思路

### 客户端与配置排查

围绕配置文件、策略组、系统代理和客户端兼容性展开，适合已经导入订阅但仍无法正常使用的情况。

- YAML 配置报错、未识别协议或字段
- Clash 与 Clash Meta / Mihomo 的区别
- 规则模式、全局模式、直连模式怎么选
- TUN 模式、策略组、负载均衡、日志排查

### Clash Verge 与新客户端

近期补充了 Clash Verge 与 Mihomo Party 的进阶使用问题。

- 允许局域网连接与手机共享网络
- 中文界面与汉化设置
- 证书不可信、启动闪退、节点不生效
- 配置备份、流量统计、开机自启、多 VPN 冲突

完整文章列表见：https://freeclashjiedian.github.io/articles/

## 技术说明

- 纯静态站点：HTML + CSS + JavaScript，无构建步骤
- GitHub Pages 部署：仓库根目录包含 `.nojekyll`，直接从 `main` 分支发布
- 样式文件：`css/style.css`
- 交互脚本：`js/main.js`，负责移动端菜单、示例筛选、复制按钮等
- SEO 文件：`robots.txt`、`sitemap.xml`、页面内 canonical / Open Graph / Twitter Card

## 目录结构

```text
.
├── index.html          # 首页
├── nodes.html          # 免费节点示例列表
├── guide.html          # Clash 入门教程
├── about.html          # 关于与免责声明
├── 404.html            # 自定义 404
├── articles/           # 47 篇长尾攻略 + 列表页
├── regions/            # 地区节点栏目页
├── clients/            # 客户端教程栏目页
├── guides/             # 常见问题栏目页
├── css/style.css       # 全站样式
├── js/main.js          # 全站交互
├── robots.txt          # 搜索引擎规则
├── sitemap.xml         # 站点地图
└── .nojekyll           # 跳过 GitHub Pages 的 Jekyll 处理
```

## 本地预览

无需安装依赖，直接用 Python 静态服务器预览：

```bash
cd /root/freeclashjiedian.github.io
python3 -m http.server 8080
```

然后打开：http://127.0.0.1:8080/

## 发布流程

```bash
cd /root/freeclashjiedian.github.io
git status --short
git add README.md
git commit -m "更新 README：重写站点说明与维护文档"
git push origin main
```

GitHub Pages 通常在推送后 1–2 分钟内完成更新。

## 新增文章检查清单

1. 在 `articles/` 下新增 `<slug>.html`，保持现有 head、面包屑、页脚结构一致。
2. 在 `articles/index.html` 对应分组添加文章卡片。
3. 首页「最新攻略」区域同步添加入口。
4. `sitemap.xml` 添加完整绝对 URL。
5. 检查页面内相对链接：文章页应使用 `../css/style.css`、`../js/main.js` 等路径。
6. 推送后验证首页、文章页、列表页和 `sitemap.xml` 均返回 200。

## 维护注意事项

- 页面中的订阅 URL 是占位示例，不要替换为真实节点配置。
- 节点名称、延迟和状态统一保留「示例」标记，避免误导访问者。
- 新增或移动页面后，必须同步更新导航、列表页、首页入口和 `sitemap.xml`。
- 修改样式或脚本时优先确认浏览器缓存；如长期缓存影响更新，可更换静态资源文件名。
- 文章标题和正文使用中文引号「」，避免在可见文案中使用英文双引号。
