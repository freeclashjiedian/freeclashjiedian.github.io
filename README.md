# 免费Clash节点：Clash订阅、免费节点与小火箭节点导入教程站

**免费Clash节点**（freeclashjiedian.github.io）是一个围绕 Clash 订阅、免费节点与客户端导入教程的整理站。很多人第一次接触 Clash 时，最先卡住的不是「要不要买节点」，而是「这个免费节点怎么用」「Clash 订阅链接导入后为什么全是红色超时」「小火箭节点和 Clash 节点是不是一回事」「换到 Windows、Mac 或手机上还要不要重新配置」。本站把这类高频问题按「认识免费节点 → 导入 Clash 订阅 → 连接节点 → 排查故障 → 进阶配置」五条主线整理成 47 篇攻略，从 Windows、macOS、Android、iOS 到 Clash Verge、OpenClash、Stash、Mihomo Party、小火箭（Shadowrocket），每个平台都有对应的订阅导入说明和故障排查思路。

在线地址：<https://freeclashjiedian.github.io/>

> 免责声明：本站订阅入口、节点名称、协议与延迟均为示例数据，不提供真实可连接配置。内容仅用于展示整理方式和通用排查思路，请遵守所在地法律法规与网络服务条款。

## 免费节点、Clash节点与小火箭节点到底是什么关系

很多人把「免费节点」「Clash 节点」「小火箭节点」当成三个不同的东西，其实它们指向同一套逻辑：

- **免费节点**：通常指公开分享的代理服务器，可能以单条节点链接（ss://、vmess://、trojan:// 等）或订阅链接（订阅 URL）的形式出现。
- **Clash 节点**：指能被 Clash 内核识别的节点，通常通过订阅链接批量导入，包含协议、服务器地址、端口、加密方式、策略组等完整配置。
- **小火箭节点**：小火箭（Shadowrocket）是 iOS 上的代理客户端，它支持的节点格式与 Clash 有重叠但不完全一致。很多用户说的「小火箭节点」，本质上也是订阅链接或单节点配置，只是客户端换成了 Shadowrocket。

所以核心问题不是「找哪种节点」，而是「怎么把订阅链接变成客户端里能用的节点列表」。这也是本站内容的主线：先讲清楚订阅和节点的区别，再讲各平台怎么导入，最后讲连不上怎么排查。

![小火箭首页服务器订阅界面](assets/images/xiaohuojian-04-home-subscribe-cover.webp)

## 免费节点怎么用：从订阅链接到客户端

拿到一个免费节点订阅链接后，第一步是确认链接格式，第二步是选对客户端，第三步才是导入。

### 订阅链接长什么样

常见形式是 https 开头的地址，路径里带 subscribe 或 client，后面跟一个 token 参数。浏览器直接打开会返回一段 YAML 或 base64 文本，而不是网页。如果返回 404、登录页或普通 HTML，说明链接失效或不是订阅地址。

- [Clash 订阅链接是什么格式？怎么判断链接有效](https://freeclashjiedian.github.io/articles/clash-subscription-url-format.html)

### 各平台客户端怎么导入

不同客户端的导入入口和按钮名称略有差异，但核心逻辑一致：新建订阅 → 粘贴 URL → 保存 → 更新。

- [Windows如何导入Clash订阅？通用步骤说明](https://freeclashjiedian.github.io/articles/windows-import-clash.html)
- [macOS ClashX / Mihomo 导入订阅教程](https://freeclashjiedian.github.io/articles/macos-clashx-import.html)
- [Android Clash 导入订阅步骤（通用说明）](https://freeclashjiedian.github.io/articles/android-clash-import.html)
- [iOS 客户端如何添加 Clash 订阅](https://freeclashjiedian.github.io/articles/ios-clash-subscribe.html)
- [Clash Verge 导入订阅教程（通用）](https://freeclashjiedian.github.io/articles/clash-verge-import.html)
- [OpenClash 导入订阅步骤说明](https://freeclashjiedian.github.io/articles/openclash-import.html)
- [Stash 等兼容客户端如何导入订阅（通用）](https://freeclashjiedian.github.io/articles/stash-import.html)
- [Mihomo Party Mac 导入订阅教程（Clash 替代方案）](https://freeclashjiedian.github.io/articles/mihomo-party-mac-import.html)

### 混合订阅与多订阅管理

有些免费节点来源会同时提供 Clash、Surge、Shadowrocket 三种格式，或者把多个机场的节点合并成一个订阅。这类「混合订阅」在 Clash 里导入时需要注意字段兼容性。

- [Clash 混合订阅是什么、怎么导入](https://freeclashjiedian.github.io/articles/clash-mixed-subscription-import.html)

## 小火箭节点怎么用：iOS 上的 Shadowrocket 导入

iOS 用户最常问的是「小火箭节点哪里找」「小火箭怎么添加订阅」。小火箭（Shadowrocket）与 Clash 的核心差异在于：

- 小火箭支持 ss://、vmess://、trojan:// 等单节点链接，也支持订阅 URL
- 小火箭的「服务器」页面可以手动添加节点，也可以通过订阅批量导入
- 小火箭的订阅更新逻辑与 Clash 不同，需要手动下拉刷新或设置自动更新

![小火箭添加节点三个界面截图](assets/images/xiaohuojian-03-add-node-screens.webp)

小火箭添加节点的三个典型界面：服务器列表、添加节点、订阅设置。很多用户卡在「订阅 URL 粘贴后没有反应」，通常是因为没有点「完成」或「更新」，或者链接本身不是订阅格式。

相关教程：

- [iOS 客户端如何添加 Clash 订阅](https://freeclashjiedian.github.io/articles/ios-clash-subscribe.html)
- [Stash 等兼容客户端如何导入订阅（通用）](https://freeclashjiedian.github.io/articles/stash-import.html)

## 免费节点常见问题：导入失败、更新失败、连不上

免费节点的不稳定性远高于付费机场，因此「导入失败」「更新失败」「连不上」是最高频的三类问题。本站的排查思路是：先分清是订阅地址问题还是客户端问题，再按步骤处理。

### 订阅导入失败

导入失败常见于地址不完整、链接格式错误，或客户端版本过旧。先核对 URL 有没有多余空格、协议头是否完整，再检查客户端日志里的 HTTP 状态码。

- [Clash订阅导入失败怎么办？先分清是地址错误还是客户端问题](https://freeclashjiedian.github.io/articles/clash-subscribe-import-fail.html)

### 订阅更新失败与过期

订阅更新失败可能是网络问题、订阅链接失效，或客户端缓存了旧配置。过期则通常意味着 token 失效或机场关闭了公开订阅。

- [Clash订阅更新失败常见原因与处理步骤](https://freeclashjiedian.github.io/articles/clash-subscribe-update-fail.html)
- [Clash订阅过期或无法更新怎么办？](https://freeclashjiedian.github.io/articles/subscription-expired.html)
- [Clash for Windows 订阅更新失败怎么处理](https://freeclashjiedian.github.io/articles/clash-for-windows-update-fail.html)

### 节点列表空白与全部超时

订阅更新成功但看不到节点，或所有节点都显示超时，通常是 YAML 配置解析失败、节点字段不兼容，或本地网络无法连接订阅服务器。

- [Clash 节点列表空白怎么办？](https://freeclashjiedian.github.io/articles/node-list-empty.html)
- [Clash节点全部超时连不上？五个排查方向](https://freeclashjiedian.github.io/articles/clash-nodes-all-timeout.html)
- [Clash YAML 配置报错怎么处理？](https://freeclashjiedian.github.io/articles/yaml-config-error.html)

## Clash节点延迟高：地区节点怎么选

延迟高不一定是节点本身的问题，也可能是本地网络、DNS 污染或线路拥挤。本站按地区整理了延迟特征与排查顺序：

- [香港节点延迟高？先分清是线路拥挤还是订阅失效](https://freeclashjiedian.github.io/articles/hongkong-latency.html)
- [日本节点打不开怎么办？排查清单](https://freeclashjiedian.github.io/articles/japan-node-fail.html)
- [美国节点延迟高怎么办？跨洲线路预期与优化建议](https://freeclashjiedian.github.io/articles/usa-latency.html)
- [新加坡节点连接失败怎么排查？](https://freeclashjiedian.github.io/articles/singapore-connect-fail.html)
- [台湾节点使用说明与常见问题](https://freeclashjiedian.github.io/articles/taiwan-node-guide.html)
- [韩国节点延迟参考与排查](https://freeclashjiedian.github.io/articles/korea-latency.html)
- [欧洲节点（英国/德国）延迟高先看这三点](https://freeclashjiedian.github.io/articles/europe-node-guide.html)
- [Clash节点延迟高怎么办？先分清是本地网络还是节点本身](https://freeclashjiedian.github.io/articles/clash-high-latency.html)

地区栏目入口：<https://freeclashjiedian.github.io/regions/>

## Clash 进阶：策略组、规则模式与 TUN 模式

已经能连上免费节点后，接下来是怎么用得更稳、更省心。

### 规则模式、全局模式与直连模式

Clash 的三种模式决定流量走不走代理、按不按规则走。日常使用选规则模式，排查时切全局模式，访问本地服务时切直连模式。

- [Clash 规则模式、全局模式和直连模式有什么区别？怎么选](https://freeclashjiedian.github.io/articles/clash-proxy-modes.html)

### 策略组与负载均衡

策略组决定「哪些流量走哪个节点」。自动选择、负载均衡、故障转移各有适用场景，免费节点通常建议手动选择延迟最低的节点，而不是依赖自动选择。

- [Clash 策略组怎么选？自动选择、负载均衡与延迟最低](https://freeclashjiedian.github.io/articles/clash-proxy-group.html)
- [Clash 节点负载均衡与故障转移怎么配置](https://freeclashjiedian.github.io/articles/clash-load-balance.html)
- [如何切换 Clash 节点？策略组与手动选择说明](https://freeclashjiedian.github.io/articles/how-to-switch-nodes.html)

### TUN 模式与系统代理

TUN 模式通过虚拟网卡接管全部流量，适合需要代理 UDP 或绕过系统代理限制的场景。但开启后可能与 VPN 软件冲突，或导致局域网共享失效。

- [Clash TUN 模式怎么开？虚拟网卡驱动安装说明](https://freeclashjiedian.github.io/articles/clash-tun-mode.html)
- [多个 VPN 软件同时开启，Clash 冲突怎么排查](https://freeclashjiedian.github.io/articles/clash-multi-vpn-conflict.html)
- [系统代理开启后网页打不开？排查顺序](https://freeclashjiedian.github.io/articles/proxy-on-but-no-web.html)

![小火箭节点列表与延迟显示](assets/images/xiaohuojian-08-nodes-tutorial.webp)

小火箭的节点列表会显示延迟和协议类型，延迟数值越小通常代表响应越快。但延迟低不代表稳定，免费节点经常出现「延迟低但丢包高」的情况，需要结合实际使用体验判断。

## Clash Verge 专项问题

Clash Verge 是目前 Windows 和 macOS 上最活跃的 Clash 客户端之一，但用户反馈的问题也最多：

- [Clash Verge 打不开或启动闪退怎么办](https://freeclashjiedian.github.io/articles/clash-verge-wont-start.html)
- [Clash Verge 订阅为空或添加失败怎么办](https://freeclashjiedian.github.io/articles/clash-verge-subscription-empty.html)
- [Clash Verge 证书不可信或 SSL 错误怎么处理](https://freeclashjiedian.github.io/articles/clash-verge-cert-error.html)
- [Clash Verge 订阅更新了，节点却不生效或不显示](https://freeclashjiedian.github.io/articles/clash-verge-node-not-effective.html)
- [Clash Verge 中文界面与汉化设置](https://freeclashjiedian.github.io/articles/clash-verge-chinese-ui.html)
- [Clash Verge 允许局域网连接，手机共享网络怎么开](https://freeclashjiedian.github.io/articles/clash-verge-lan-share.html)

## 其他高频问题

- [Clash 和 Clash Meta 有什么区别？该怎么选](https://freeclashjiedian.github.io/articles/clash-meta-vs-clash.html)
- [Clash 配置文件备份与恢复怎么做](https://freeclashjiedian.github.io/articles/clash-config-backup.html)
- [Clash 流量统计怎么看、怎么重置](https://freeclashjiedian.github.io/articles/clash-flow-stats.html)
- [Clash 日志怎么看、怎么排查报错](https://freeclashjiedian.github.io/articles/clash-log-debug.html)
- [Clash 内核版本不兼容怎么办](https://freeclashjiedian.github.io/articles/clash-kernel-version.html)
- [Clash 配置文件出现未识别协议/字段怎么处理](https://freeclashjiedian.github.io/articles/clash-unknown-protocol.html)
- [Clash 节点 IPv6 延迟高或连不上怎么办](https://freeclashjiedian.github.io/articles/clash-ipv6-issue.html)
- [Clash 开机自启与服务模式怎么设置（Windows）](https://freeclashjiedian.github.io/articles/clash-auto-start.html)
- [Clash 规则怎么写？直连、代理、拒绝常见示例](https://freeclashjiedian.github.io/articles/clash-rules-guide.html)

完整 47 篇文章索引：<https://freeclashjiedian.github.io/articles/>

## 写作约定

站内文章遵循统一约定，保证内容质量和检索友好：

- 一篇只解决一个核心问题，标题直接用用户的问法
- 排查型文章先给判断方法（区分「地址问题」还是「客户端问题」），再给步骤
- 全部使用中文引号「」，不出现英文双引号
- 内链只指向站内页面，锚文本用目标页真实标题
- 免费节点、Clash节点、小火箭节点、Clash订阅等关键词自然分布，不堆砌

## 仓库信息

- 纯静态站点：HTML + CSS + JavaScript，无构建步骤
- GitHub Pages 部署：`main` 分支直出，根目录 `.nojekyll` 跳过 Jekyll 处理
- 样式：`css/style.css`；交互：`js/main.js`（移动端菜单、示例筛选、复制按钮）
- SEO：`robots.txt`、`sitemap.xml`、各页 canonical / Open Graph / Twitter Card
- 图片：站内文章配图统一为 WebP 格式，已压缩至 50 KB 以内

### 本地预览

```bash
python3 -m http.server 8080
# 浏览器打开 http://127.0.0.1:8080/
```

### 发布

```bash
git add -A
git commit -m "更新站点内容"
git push origin main
```

推送后 GitHub Pages 约 1–2 分钟生效。新增文章需同步四处：`articles/<slug>.html`、`articles/index.html` 卡片、首页最新攻略、`sitemap.xml`。

## 反馈

内容纠错或补充话题，请通过本仓库 issue 提交。
