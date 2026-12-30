# ysp-live｜轻量级电视直播网关

[![GitHub Stars](https://img.shields.io/github/stars/tmxk2020/ysp-live?style=for-the-badge&logo=github&label=STARS)](https://github.com/tmxk2020/ysp-live/stargazers)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)
[![Docker](https://img.shields.io/badge/docker-ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://github.com/tmxk2020/ysp-live)
[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-tmxkweb%2Fysp--live-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://hub.docker.com/r/tmxkweb/ysp-live)
[![Platform](https://img.shields.io/badge/platform-OpenWrt%20%7C%20Linux-orange?style=for-the-badge)](https://github.com/tmxk2020/ysp-live)
[![Telegram](https://img.shields.io/badge/Telegram-TMXK%E3%81%AE%E5%88%86%E4%BA%AB-2AABEE?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/tmxktg)

> 为电视、手机及 IPTV 播放器打造的统一直播入口。整合多线路资源，兼顾**启动速度、播放稳定性与画面清晰度**，让直播管理更简单。

ysp-live 是一款基于 Docker 运行的轻量级直播网关，提供统一 M3U 订阅、线路调度、按需拉流和运行诊断等能力，适用于 OpenWrt 及常见 Linux 设备。

默认启用**严格媒体直连模式**：服务器负责订阅、解析、刷新播放地址和线路调度；播放器拿到上游 CDN 的媒体地址后，直接向 CDN 请求 M3U8 子列表及 TS 分片。正常视频码流不经过本服务器，避免把服务器出口带宽当作视频分发带宽。

## 效果预览

![ysp-live 在 APTv 中的实际播放效果：734 个频道、超高清分组与画中画播放](docs/preview-aptv.png)

> 实机截图：订阅加载后共 **734 个频道**，顶部「超高清」分组可直接筛选 4K/8K 频道，画面左下角为画中画播放。

一个订阅地址，央视、卫视、海外与超高清频道全部收录；把这台网关部署在路由器或 NAS 上，电视、手机、盒子打开即可看。

> **没有软路由 / NAS，不想自己部署？** 也有免设备的云订阅方案：国内、海外华语、全集三套接口，M3U / T4 直接填进播放器即可，详见 [无设备看 IPTV（国内 / 海外 / 全部）](https://tmxk.pp.ua/d/174)。本项目仍完全开源、可自行部署，按自己的条件选择即可。

## 核心特性

- **快速换台**：优化频道请求与切换流程，减少等待时间；线路异常时自动切换备用线路。
- **高码率与 4K**：支持高码率线路及 4K/8K 频道，在快速启动与清晰画质之间取得平衡。
- **超高清与组播分组**：内置「超高清」分组（央视 3 路 + 卫视 15 路 4K）与「智能组播」分组（自动识别本地运营商的最佳直连线路），详见 [频道与分组说明](docs/频道与分组.md)。
- **7 天回看与节目单**：订阅自带回看标签与 EPG 地址，并内置本地官方节目单 `/epg.xml` 兜底。
- **按需拉流与并发控制**：根据播放需求获取直播流，对高码率线路做并发管理，更合理利用上游资源。
- **严格媒体直连（默认）**：服务器只处理订阅、解析、播放地址刷新和线路调度；播放器直接从上游 CDN 获取媒体分片。兼容中转模式才启用服务器 TS 缓存。
- **统一 M3U 订阅**：一个地址获取全频道列表，兼容常见直播播放器。
- **运行状态与诊断**：提供健康检查、频道状态及运行诊断信息，方便排查问题。
- **Docker 部署**：支持 Docker 及 host 网络模式，可部署于 OpenWrt 和常见 Linux 设备。

## 项目热度

[![Star History Chart](https://api.star-history.com/svg?repos=tmxk2020/ysp-live&type=Date)](https://star-history.com/#tmxk2020/ysp-live&Date)

**如果您觉得项目对您有帮助，请给一个 Star 🌟，这是对我最大的鼓励！**

## 一键部署

**方式一：从本仓库构建严格直连版（推荐）**

```sh
git clone -b direct-cdn-only-20261230 https://github.com/3105138/ysp-live.git
cd ysp-live
docker compose up -d --build
```

该方式直接使用本仓库代码本地构建，默认 `YSP_DIRECT_MEDIA=1`。不要用上游仓库的旧 Docker 镜像替代本地构建，否则可能重新启用媒体中转。

**方式二：一键安装脚本**

安装脚本已指向本仓库，并使用专属构建标签；该标签未发布到 Docker Hub 时会自动回退为本地构建，确保构建的是本仓库的直连代码。

国内网络推荐（jsDelivr CDN）：

```sh
sh -c "$(wget -O- https://cdn.jsdelivr.net/gh/3105138/ysp-live@direct-cdn-only-20261230/install.sh)"
```

GitHub 直连：

```sh
sh -c "$(wget -O- https://raw.githubusercontent.com/3105138/ysp-live/direct-cdn-only-20261230/install.sh)"
```

> 安装后可访问 `/health`，确认 `media_delivery` 为 `direct`；访问 `/diag`，确认显示“直连（服务器不转发媒体分片）”。

## 访问入口

| 功能 | 地址 |
|---|---|
| 全频道 M3U 订阅 | `http://设备IP:8767/all.m3u` |
| 超高清分组订阅（18 路 / 22 条线路） | `http://设备IP:8767/all.m3u?group=超高清` |
| 组播分组订阅（央视 + 卫视直连） | `http://设备IP:8767/mc.m3u` |
| 官方本地节目单（XMLTV） | `http://设备IP:8767/epg.xml` |
| 海外扩展订阅（需华视界 token） | `http://设备IP:8767/overseas.m3u` |
| 健康检查 | `http://设备IP:8767/health` |
| 运行诊断 | `http://设备IP:8767/diag` |

将地址中的“设备IP”替换为运行 ysp-live 的设备局域网 IP。

## 常用环境变量

| 变量 | 默认 | 说明 |
|---|---|---|
| `YSP_DIRECT_MEDIA` | `1` | 严格直连模式：服务器负责订阅、解析和选线，播放器直接从 CDN 获取视频；`0` 恢复旧版媒体中转 |
| `YSP_HSJ_TOKEN` | 空 | 华视界海外扩展 token，留空则关闭 |
| `YSP_JCE_PROXY_TS` | `1` | 仅兼容中转模式有效；严格直连模式会强制关闭 |
| `YSP_TSLIVE_PROXY_TS` | `1` | 仅兼容中转模式有效；严格直连模式会强制关闭 |
| `YSP_LOG_FILE` | 数据目录 `logs/ysp-live.log` | 日志持久化路径，容器重建后仍保留（`0` 关闭） |
| `YSP_PLAYLIST_SWR_AGE` | `12` | 播放列表缓存复用秒数，一般无需调整 |
| `YSP_EPG_ENABLED` | `1` | 官方本地节目单开关（`0` 关闭） |
| `YSP_MC_ENABLED` | `1` | 智能组播分组开关（`0` 关闭） |
| `YSP_MC_REGION` | 空 | 手动指定组播地区与运营商（如 `河北联通`） |

严格直连模式默认开启：普通 HLS、JCE/BK/时移及支持直连的 4K 源会在播放列表中返回上游 CDN 地址；服务器不代理媒体分片，也不做后台 TS 预取。依赖服务器端解密/转封装的线路会从直连模式中排除（如网页版 DRM、歌华代理、RTMP-only 4K）；少数 CDN 还会校验 User-Agent/Referer 等请求头，播放器不支持相应请求头时可能返回 403。需要旧版中转行为时，将 `YSP_DIRECT_MEDIA=0` 后重建容器。

### 央视频道请求头下发（兼容现有 FongMi）

现有 FongMi 已支持标准 `#EXTHTTP`。严格直连模式下，服务器在生成全频道订阅时准备当前央视频会话的授权请求头，并将其写入各央视 VDN 频道的订阅项；播放器按频道携带请求头直接访问上游 CDN。服务器不转发 TS 分片。

当前方案利用同一央视频会话的 VDN 签名请求头跨频道复用。不同 CDN 域名或上游策略是否接受跨频道复用，需要以实际播放验证为准；若上游要求每频道独立签名且不能复用，则现有客户端无法在不重新拉取授权的情况下动态更新请求头。



完整变量说明见 [环境变量](docs/环境变量.md)。

## 常见问题

<details>
<summary>部署后订阅打不开或没有频道？</summary>

先访问 `/health` 确认服务就绪。若启用了华视界海外扩展，首次启动或重启后海外清单需 20~40 秒后台拉取，这期间 `/overseas.m3u` 可能只有文件头，稍等后重新加载订阅即可。全频道订阅 `/all.m3u` 的央视/卫视/超高清分组不受此影响。

</details>

<details>
<summary>为什么有的频道换台要等几秒？</summary>

海外频道打开时会逐条验证备用线路，首次启播通常多等 1~3 秒；主线路失效时网关最多筛选约 12 秒后切到可用线路，期间请耐心等待、不要频繁换台。被确认无信号的频道会临时隐藏 30 分钟。严格直连模式下，国内央视、JCE/BK/时移及支持直连的 4K 线路由播放器直接请求上游 CDN；需要网关解密、转封装或分片代理的线路会被排除。若播放器无法携带源站要求的请求头，个别 CDN 线路可能返回 403。

</details>

<details>
<summary>4K/8K 频道在哪里？</summary>

订阅末尾的「超高清」分组，包含 CCTV-4K、CCTV-16 4K、CCTV-8K 及多路卫视 4K；也可用 `/all.m3u?group=超高清` 单独获取。详见 [频道与分组说明](docs/频道与分组.md)。

</details>

更多问题见 [FAQ](docs/FAQ.md)。

## 更多文档

- [华视界扩展线路（可选）](docs/华视界扩展线路.md)
- [频道与分组说明（超高清 / 智能组播）](docs/频道与分组.md)
- [完整环境变量](docs/环境变量.md)
- [常见问题（FAQ）](docs/FAQ.md)

## 支持与赞助

项目长期维护需要服务器与线路资源。如果 ysp-live 帮到了你：

- ⭐ **点个 Star**：右上角 ⭐ 是最直接的鼓励，也帮助更多人发现这个项目；
- ❤️ **支持维护**：[爱发电 · 支持项目持续维护](https://afdian.com/a/tmxk2026/plan)（GitHub 页面右上角 **Sponsor** 按钮也指向这里）；
- 💬 **进群交流**：[Telegram 频道 TMXKの分享](https://t.me/tmxktg)；海外扩展 token 可向 [@DAHENGTMXK_BOT](https://t.me/DAHENGTMXK_BOT) 发送 `token` 获取，或参与 [B站抽奖](https://www.bilibili.com/toy/tmxktree/index.html)；
- 📺 **无设备也能看**：没有设备部署的朋友，可用 [国内 / 海外 / 全部云订阅接口](https://tmxk.pp.ua/d/174)，支持项目维护后自动获取专属 Key。

## 更多内容请关注

- **大亨分享**：[项目主页 / 社区](https://tmxk.pp.ua)
- **Telegram 频道**：[TMXKの分享](https://t.me/tmxktg)
- **本直连分支源码**：[GitHub - 3105138/ysp-live（直连分支）](https://github.com/3105138/ysp-live/tree/direct-cdn-only-20261230)；上游项目：[tmxk2020/ysp-live](https://github.com/tmxk2020/ysp-live)
- **官方镜像**：[Docker Hub - tmxkweb/ysp-live](https://hub.docker.com/r/tmxkweb/ysp-live)

## 免责声明

本项目仅供技术学习、个人研究及合法合规的技术交流使用。项目提供的是直播网关与播放管理功能，**不生产、不长久存储、不分发第三方直播内容**，也不保证任何第三方直播内容的合法性、准确性、持续可用性或完整性。本项目不在服务器端保存节目内容、不自建内容库、不提供点播分发；默认严格直连模式不在服务器中转或缓存直播媒体分片；仅在用户主动启用兼容中转模式时，才对媒体分片作短暂的内存缓存，缓存随服务重启即失效，不构成对内容的长期存储或再分发。用户应自行确认所使用的直播信号及内容来源具有合法授权，并遵守所在地法律法规及相关平台服务条款。因用户自行配置、传播、使用本项目或第三方内容而产生的任何责任与风险，由用户自行承担。项目按现状提供，作者不对服务中断、线路变化、播放效果或数据损失作出保证。


## 上游检测与鉴权看门狗（20261230g）

严格直连模式下，ysp-live 增加活跃频道看门狗和频道状态接口：

- 活跃频道的正常播放列表刷新会被记录为上游检查；JCE 签名播放列表地址和 BK 播放地址缓存的已知有效期会显示在状态中。
- 看门狗每 5 秒扫描一次最近 35 秒内有播放器播放列表请求的频道；如果该频道的后台刷新线程意外退出，会通过现有频道刷新流程重新拉起。
- `/health` 增加 `auth_watchdog` 摘要；`/channels/status` 返回逐频道状态，包括线路、上游最近检查时间、错误、刷新次数、可识别的地址剩余有效期和 CDN 主机名。
- 地址过期时间只能在上游 URL 明确提供可识别的过期字段时准确显示；未公开过期信息的源会标记为 unknown，不猜测 TTL。
- 监控只使用播放列表/鉴权控制面请求和已有刷新结果，不主动请求 TS 视频分片。无人观看的频道不会被强制高频刷新，以避免触发 JCE 上游限流。

可通过环境变量调整：`YSP_AUTH_WATCHDOG=0` 关闭；`YSP_AUTH_WATCHDOG_INTERVAL` 设置扫描间隔；`YSP_AUTH_WATCHDOG_ACTIVE_WINDOW` 设置活跃判定窗口。
