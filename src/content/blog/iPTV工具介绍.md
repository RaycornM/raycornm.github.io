---
title: 'iPTV：把分散的直播源，变成自己的频道系统'
description: 'iPTV 是一个面向家庭影音与 NAS 用户的模块化、自托管 IPTV 直播源管理与分发系统。它负责接入、聚合、去重和编排不同来源的频道，再输出 M3U、TXT 播放列表与 EPG 节目单。'
pubDate: 'Dec 17 2026'
tags: [iptv, NAS, 自托管, 工具, 教程]
heroImage: 'https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261217174315268.png'
---

> 本文依据 [akiralereal/iptv](https://github.com/akiralereal/iptv) 的 README 整理，核对时 README 标注版本为 **v5.22.0**。频道数量、平台接口、默认开关和功能细节会随版本及网络环境变化，实际使用时请以[官方 README](https://github.com/akiralereal/iptv#readme)为准。

## 一、工具定位与适用场景

iPTV 是一个面向家庭影音与 NAS 用户的**模块化、自托管 IPTV 直播源管理与分发系统**。它负责接入、聚合、去重和编排不同来源的频道，再输出 M3U、TXT 播放列表与 EPG 节目单。

它**不是电视或手机上的播放器**。部署完成后，可将订阅地址导入 Ceau Player、索映或其他支持相应格式的播放器。

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261217174427606.png)

*网页播放实况 · 在管理台直接预览频道*

适合以下场景：

- **家庭影音与 NAS 用户**：在 NAS 或服务器上统一部署，让电视、手机和电脑共享频道列表。
- **直播源较多、需要集中整理的人**：统一管理内置抓取模块、公开独立源、自定义直链和外部订阅。
- **重视频道编排的人**：在浏览器中完成分组、排序、重命名、隐藏和批量管理。
- **多设备、多用户需求**：通过配置档和用户令牌，为不同电视或用户准备各自的频道组合。
- **播放器兼容性要求不同的环境**：根据设备能力选择标准版、兼容版或全代理版订阅。

## 二、核心特点

### 1. 开箱即用，同时保留自定义空间

默认配置即可使用免费公开频道；需要账号权限或更高画质时，再在「源管理」中为相应平台配置本人合法持有的账号。也可以从空白配置开始，只接入自己的来源。

### 2. 模块化源管理

央视频、咪咕、B 站、抖音、斗鱼及各广电等抓取模块可独立开关和配置，并能查看健康状态。平台临时不可达时，可检查对应模块或将其关闭，避免影响其他来源。

### 3. 可视化频道编排

「我的频道」支持分组、隐藏、排序、重命名、搜索、批量管理和多线路调整；修改源后，播放列表通常会在 1～2 秒内自动重新生成。

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261217174602961.png)

*频道分组、频道列表与订阅入口集中在一个页面。*

### 4. 多种接入与输出方式

- 接入：网页自动提取、M3U8 直链、M3U/M3U8/TXT 订阅，以及项目内置或精选来源。
- 输出：M3U、TXT 与 XMLTV EPG。
- 分发：标准版、兼容版、全代理版，并可生成回看兼容写法。

### 5. 自托管与数据持久化

服务运行在自己的 NAS 或服务器上。账号、令牌和浏览器登录态应按敏感凭据保护；Docker 部署需要挂载数据目录，避免重建容器或升级镜像时丢失配置。

## 三、主要功能

| 后台页面 | 主要用途 |
| --- | --- |
| **我的频道** | 分组、隐藏、排序、重命名与批量管理；集中试播和调整同台的多个线路；搜索频道；设置屏蔽规则；检查缺失台标；建立配置档；复制不同订阅地址。 |
| **源管理** | 开关和配置抓取模块、内置源与精选频道；添加网页提取、手动直链或订阅源；检测失效频道并调整多源优先级。 |
| **设置** | 调整系统参数、网络代理、频道别名、自动分组规则、EPG 聚合和用户令牌；配置登录失效、EPG 源失败等提醒；导出或导入完整配置。 |

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261217174701106.png)

*不同内容来源可独立管理和启停。*

其基本数据流如下：

```text
B站 / 抖音 / 斗鱼 / 咪咕 ────────┐
广电与景观抓取模块 ──────────────┤
iPanda 直播模块 ─────────────────┤
亚洲与国际直播模块 ──────────────┤
内置网页抓取源 ──────────────────┼─→ iPTV 聚合 / 去重 / 编排 ─→ M3U / TXT / EPG ─→ 电视 · 手机 · 电脑
精选公开独立源 ──────────────────┤
自定义直链与外部订阅 ────────────┘
```

频道覆盖包括央视与卫视、地方频道、广播、景观直播、体育赛事、亚太与国际频道，以及 B 站、抖音、斗鱼等平台直播。具体频道、登录要求、清晰度、回看能力和地区限制差异较大，应以官方 README 的「频道覆盖」「内容来源与抓取能力」及各模块说明为准。

## 四、安装与部署

### 方式一：Docker Compose（官方推荐）

官方推荐使用 Docker Compose，镜像为 [`akiralereal/iptv:latest`](https://hub.docker.com/r/akiralereal/iptv)。

#### 1. 创建 `docker-compose.yml`

```yaml
services:
  iptv:
    image: akiralereal/iptv:latest
    container_name: iptv
    init: true                    # 回收 Chromium 僵尸进程
    ports:
      - "1905:1905"
    environment:
      - mport=1905                # 容器监听端口，与 ports 对应
      # - mhost=                  # 可选：外部访问地址（如 http://192.168.1.100:1905）
      # - mpass=                  # 可选：访问密码，设置后访问 http://ip:port/密码/...
    volumes:
      - ./data:/iptv/data         # 数据持久化，不挂载则重建容器 / 升级镜像会丢配置
    restart: always
```

#### 2. 启动服务

在 `docker-compose.yml` 所在目录执行：

```bash
docker compose up -d
```

#### 3. 打开管理后台

部署后访问：

```text
http://your-ip:1905/admin
```

如果设置了 `mpass`，后台地址变为：

```text
http://your-ip:1905/密码/admin
```

使用 NAS 图形化容器管理器时，也可以搜索 `akiralereal/iptv`，参照上述配置设置端口和数据目录。

#### 4. 升级服务

在 Compose 文件所在目录执行：

```bash
docker compose pull && docker compose up -d
```

如果提示 `docker: 'compose' is not a docker command`，官方建议将命令换成旧版写法：

```bash
sudo docker-compose pull && sudo docker-compose up -d
```

### 方式二：Node.js 本地运行

要求 **Node.js 20+，推荐 22 LTS**。官方还说明：收听广播需要 Python 3.9+、curl 和 FFmpeg，广东电台另需 Chromium；Docker 镜像已包含这些依赖。

```bash
git clone https://github.com/akiralereal/iptv.git && cd iptv
node app.js
```

指定监听端口和访问地址的示例：

```bash
mport=1905 mhost="http://localhost:1905" node app.js
```

Windows PowerShell 示例：

```powershell
$Env:mport=1905; node app.js
```

> 部分平台频道需要中国大陆网络环境。具体依赖和地区要求以官方文档为准。

## 五、基础与进阶使用流程

### 基础流程：从部署到电视或手机播放

1. **启动服务并进入后台**  
   用播放设备能够访问的服务器地址打开 `/admin`。

2. **启用来源**  
   在「源管理」启用需要的电视或直播模块，或在「自定义源」中添加自己的订阅，等待频道更新完成。平台账号与画质等配置通常在对应模块卡片中完成，无需全部写进 Compose 文件。

3. **整理频道**  
   在「我的频道」中分组、排序、重命名或隐藏不需要的条目；如需长期排除某个名称，优先使用「屏蔽规则」。

4. **复制订阅地址**  
   点击订阅地址旁的「普通版」复制链接，导入支持网络订阅的播放器。

5. **按需添加 EPG**  
   播放器要求单独填写节目单时，复制「节目单 EPG」地址并保存。

默认接口如下（设置 `mpass` 后需在路径中加入密码）：

| 用途 | 地址 |
| --- | --- |
| M3U 播放列表 | `http://your-ip:1905/interface.m3u` |
| TXT 播放列表 | `http://your-ip:1905/txt` |
| EPG 节目单 | `http://your-ip:1905/playback.xml` |
| 管理后台 | `http://your-ip:1905/admin` |

### 按播放器选择订阅

| 播放器或场景 | 推荐订阅 |
| --- | --- |
| DIYP / 百川影音 | TXT：`/txt` |
| TiviMate / APTV / OK 影视 | 标准 M3U：`/interface.m3u` |
| Kodi（IPTV Simple）/ IPTVnator | 回看兼容版：`/interface.m3u?catchup=shift` |
| 飞牛影视 | 标准 M3U，必须保留 `.m3u` 后缀 |
| Emby / Jellyfin | M3U 调谐器：`/interface.m3u`；XMLTV：`/playback.xml` |
| 极空间极影视、部分老电视盒 | 兼容版：`/interface.m3u?relay=1` |
| 兼容版仍无法播放的设备 | 全代理版：`/interface.m3u?relay=2` |

三种常规订阅的区别：

| 版本 | 播放清单 | 视频分片 | 带宽特点 |
| --- | --- | --- | --- |
| 标准版 | 服务器返回 302 跳转，播放器获取官方清单 | 播放器直连官方 CDN | 几乎不占服务器视频带宽 |
| 兼容版 `relay=1` | 服务器取好后直接交给播放器 | 播放器直连官方 CDN | 占用很少 |
| 全代理版 `relay=2` | 服务器转发 | 服务器转发 | 支持频道的视频流量经过服务器 |

建议按 **标准版 → 兼容版 → 全代理版** 的顺序排查，不要一开始就使用全代理版。部分模块因官方请求头或防盗链要求，会固定由服务器代理，与所选订阅版本无关。

### 进阶一：为不同设备建立配置档

在「我的频道」标题行右侧新建或切换配置档。每个配置档可独立维护隐藏、分组、排序和重命名，共享底层频道与 EPG。示例：

```text
http://你的IP:1905/interface.m3u?profile=woshi
```

### 进阶二：只保留自己的来源

全新部署可使用 `mblank=true` 关闭默认自带内容，再添加自己的直链或订阅。已有部署若只想保留部分模块，可在「源管理 → 内置抓取模块 → 批量开关」中统一调整。

> `mblank` 对全新部署和已有部署的作用不同；已有实例的精简操作以官方 README 的「空白部署 / 纯频道管理」为准。

### 进阶三：配置公网地址与访问密码

- `mhost`：反向代理、域名访问或对外分享时，填写外网访问订阅所用的完整地址；仅内网使用可留空。
- `mpass`：设置后，后台、订阅和播放列表内的频道链接都会使用密码路径，未授权访问返回 403。

请勿公开包含访问密码或用户令牌的订阅链接。

### 进阶四：自定义源代理与回看

- 自定义订阅或直连源需要代理时，先在「设置 → 网络代理」填写并测试，再在该来源卡片中启用「经网络代理转发」，保存后刷新播放器订阅。
- 自定义源能否回看，取决于源是否声明回看模板。可在来源卡片中填写「回看模板」和可选的「回看天数」；不支持回看的源可标记为「本源不支持回看」。
- Kodi、IPTVnator 需要回看兼容写法时，使用 `?catchup=shift`；已有其他参数时用 `&catchup=shift` 拼接。

## 六、常见问题与排查建议

### 1. 频道一直转圈或无法播放

按以下顺序检查：

1. 在频道详情选择「在页面里播放」，关闭试播后展开「播放诊断」。
2. 确认部署机器和播放设备到官方服务的网络是否符合模块要求。
3. 标准版失败时换 `?relay=1`，排查播放器是否不跟随 302 跳转。
4. 兼容版仍失败时再换 `?relay=2`，并注意服务器带宽占用。
5. 在「源管理」查看对应模块状态，必要时刷新频道并更新播放器订阅。

反馈问题时，可复制播放诊断的脱敏摘要，并附上频道名和所用播放器；不要公开敏感订阅地址。

### 2. 只有声音，没有画面

这通常与 **H.265（HEVC）兼容性**有关。进入「源管理」的对应模块，取消「启用 H.265 原画」后保存并重试；使用环境变量时可设置 `menableH265=false`。个别频道仍有问题时，可以尝试 `menableHDR=false` 的排查选项。

### 3. 海外部署或播放设备使用代理后，部分频道仍不可用

需要区分由谁连接官方服务：

- 服务端换签或代理取流：主要看 NAS／VPS 的网络。
- 播放器直连：主要看电视、盒子或手机的网络。
- 某些模块需要服务端和播放设备两端都能访问相应服务。

各模块的地区限制并不相同，不要用一个频道的结果推断全部频道。详细实测以 [OVERSEAS.md](https://github.com/akiralereal/iptv/blob/main/OVERSEAS.md) 为准。

### 4. 隐藏频道后来又出现

「隐藏」绑定频道 ID，源地址路径或域名变化后，原隐藏可能失效。若希望长期排除，使用「我的频道」中的「屏蔽」或「屏蔽规则」。第三方订阅只想保留少数频道时，可使用「只保留匹配项」。

### 5. 缺少台标或节目单

- 台标：在「我的频道 → 缺台标」中检查并上传，或将 `<频道名>.png` 放入数据目录的 `logos/`。
- 节目单：在「设置 → EPG 聚合」中添加 XMLTV 源。部分频道或直播场次没有公共节目单，属于文档说明的正常情况。
- 详细覆盖与来源见 [EPG.md](https://github.com/akiralereal/iptv/blob/main/EPG.md)。

### 6. 服务卡死、硬盘持续读写，日志反复出现 Chromium 会话信息

官方将这类现象与多个无头 Chromium 同时运行、低内存机器进入交换分区联系起来。可关闭不需要的网页抓取源或模块；内存较小时，可在 Compose 中设置：

```yaml
environment:
  - mbrowserConcurrency=1
```

完整并发、退避和浏览器会话机制以官方 README 的对应问答为准。

### 7. 升级时提示找不到 Compose 配置

确认命令是在 `docker-compose.yml` 所在目录执行。使用 NAS 图形界面创建的项目，可先运行：

```bash
docker compose ls -a
```

查看项目配置路径。带横杠的旧版 Compose 没有该命令时，可以：

```bash
sudo docker inspect iptv --format '{{ index .Config.Labels "com.docker.compose.project.working_dir" }}'
```

### 8. 央视频节目单里点击回看，仍然进入直播

央视频模块只做直播，各省台、城市台和景观模块同样如此。需要回看同名卫视频道时，可在播放器中切换到咪咕线路；实际回看能力以来源和播放器支持为准。

## 七、相关链接

- **项目仓库**：[https://github.com/akiralereal/iptv](https://github.com/akiralereal/iptv)
- **官方 README**：[https://github.com/akiralereal/iptv#readme](https://github.com/akiralereal/iptv#readme)
- **Docker Hub**：[https://hub.docker.com/r/akiralereal/iptv](https://hub.docker.com/r/akiralereal/iptv)
- **版本标签**：[https://hub.docker.com/r/akiralereal/iptv/tags](https://hub.docker.com/r/akiralereal/iptv/tags)
- **更新日志**：[https://github.com/akiralereal/iptv/blob/main/CHANGELOG.md](https://github.com/akiralereal/iptv/blob/main/CHANGELOG.md)
- **GitHub Releases**：[https://github.com/akiralereal/iptv/releases](https://github.com/akiralereal/iptv/releases)
- **问题反馈**：[https://github.com/akiralereal/iptv/issues](https://github.com/akiralereal/iptv/issues)
- **EPG 说明**：[https://github.com/akiralereal/iptv/blob/main/EPG.md](https://github.com/akiralereal/iptv/blob/main/EPG.md)
- **海外网络实测**：[https://github.com/akiralereal/iptv/blob/main/OVERSEAS.md](https://github.com/akiralereal/iptv/blob/main/OVERSEAS.md)
- **Telegram 公告频道**：[https://t.me/iFansClub](https://t.me/iFansClub)
- **Telegram 用户交流群**：[https://t.me/iFansClubChat](https://t.me/iFansClubChat)
- **开源许可证**：[GPL-3.0](https://github.com/akiralereal/iptv/blob/main/LICENSE)

---

> **使用提醒**：iPTV 是自托管软件工具，公开可访问或技术上可播放不等于内容已经获得复制、转播或商业使用授权。请只接入本人拥有、合法订阅或已获明确授权的来源，并遵守所在地法律、内容授权范围和平台协议。项目代码采用 GPL-3.0 许可；第三方内容与账号的权利边界以官方免责声明及权利人的要求为准。
