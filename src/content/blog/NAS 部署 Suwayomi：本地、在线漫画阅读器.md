---
title: 'NAS 部署 Suwayomi：本地、在线漫画阅读器'
description: 'Suwayomi 是一套免费、开源的自托管漫画阅读服务。它可以在 NAS 上运行 Mihon（原 Tachiyomi）兼容扩展，也能直接管理 NAS 中已有的本地漫画，再通过浏览器或兼容客户端阅读。'
pubDate: 'Nov 02 2026'
tags: [自托管, 工具, NAS]
heroImage: 'https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261202124038096.png'
---

### **一、工具简介**

1. ** Suwayomi 是什么**

Suwayomi Server 是一个能够运行 Mihon／Tachiyomi 兼容扩展的漫画阅读服务器。它不是 Mihon 的简单分支，也不只是一个阅读器 App，而是由“服务器＋客户端”组成的自托管系统：

1. Suwayomi Server 负责运行扩展、请求图源、维护书库和下载章节；
2. 浏览器中的 Suwayomi-WebUI 负责展示和操作；
3. 书库数据库、扩展、配置、下载和备份保存在数据目录中；
4. iPad、Android 或其他客户端可以通过同一服务器访问书库。

官方列出的能力包括：

- 安装和运行 Mihon／Tachiyomi 兼容扩展；
- 搜索和浏览已安装图源；
- 书库、分类、阅读历史和自动更新；
- 自动下载新章节及离线阅读；
- Mihon 兼容备份、自动备份与恢复；
- MyAnimeList、AniList、MangaUpdates 等阅读追踪；
- FlareSolverr 兼容服务支持；
- WebUI 自动更新；
- OPDS／OPDS-PSE，接口路径为 `/api/opds/v1.2`。

具体功能还取决于所用客户端和扩展。++[Suwayomi Server 官方仓库](https://github.com/Suwayomi/Suwayomi-Server)++

2. ** 优点与限制**

| **方面**       | **说明**                                          |
| -------------- | ------------------------------------------------- |
| 自托管         | 书库、配置和下载内容保存在自己的 NAS 上            |
| 本地与在线兼顾 | 内置 Local source，也可安装在线图源扩展           |
| 客户端灵活     | 自带 WebUI，也可连接兼容客户端                    |
| 原文件独立     | 本地漫画目录可以单独挂载，不与数据库混在一起      |
| 维护成本       | 需要处理 Docker、目录权限、网络和扩展失效问题       |
| 图源依赖       | 网站改版、访问限制或频率限制都可能导致扩展不可用   |
| 不自带内容     | Suwayomi 本身不是内容提供商，不会自动获得漫画资源 |

### **二、工具与配套组件**

| **组件**                 | **是否必装**         | **作用**                              |
| ------------------------ | -------------------- | ------------------------------------- |
| Suwayomi Server          | 必装                 | 核心服务，管理书库、扩展、下载和备份    |
| Suwayomi-WebUI           | 本文使用，镜像已集成 | 浏览器管理界面，无需单独部署          |
| Local source             | 内置                 | 读取挂载到容器 `local` 目录的本地漫画 |
| 扩展商店与图源扩展       | 仅在线图源需要       | 提供可安装的扩展列表和在线图源        |
| 漫阅 ManYue              | 可选                 | 本文使用的 iPhone／iPad 客户端示例    |
| Byparr                   | 可选                 | 处理部分图源的 Cloudflare 验证        |
| Mihon 中的 Suwayomi 扩展 | 可选                 | 在 Android 客户端中访问 Suwayomi 书库 |
| PostgreSQL               | 可选                 | 替代默认 H2 数据库，本文不使用        |

需要区分两类扩展：

- **Suwayomi 的图源扩展**：安装在服务器上，用来访问漫画来源；
- **Mihon 的 Suwayomi 扩展**：安装在 Android 客户端上，用来连接已有的 Suwayomi 服务器。

新版 Suwayomi 使用“Extension stores”，配置项为 `server.extensionStores` 或 `EXTENSION_STORES`。旧文章中的 `extensionRepos`、`EXTENSION_REPOS` 属于旧称。++[来源：官方配置说明](https://github.com/Suwayomi/Suwayomi-Server/wiki/Configuring-Suwayomi%E2%80%90Server)++

### **三、部署前准备**

- 已启用 Docker 的 NAS；
- 一个独立的服务器数据目录，例如：

```text
/volume1/docker/suwayomi/data
```

- 一个本地漫画目录，例如：

```text
/volume1/manga
```

- 可供宿主机使用的 TCP `4567` 端口（可自行修改；
- 能访问 GHCR、WebUI 更新地址及扩展商店的网络；
- 如果需要其他设备接入，先让其他设备与 NAS 连接同一局域网。

`/volume1` 只是示例卷路径。请通过nas的文件管理器或 SSH 确认实际路径，不要在不同卷上直接照抄。

服务器数据目录用于配置、数据库、扩展和 WebUI，建议与漫画原文件分开，便于分别备份和迁移。

### **四、安装与部署**

1. Docker Compose（普通部署）

```plaintext
services:
  suwayomi:
    image: ghcr.io/suwayomi/suwayomi-server:stable
    container_name: suwayomi
    user: "0:0"
    ports:
      - "4567:4567"
    volumes:
      - /volume1/docker/suwayomi/data:/home/suwayomi/.local/share/Tachidesk
      - /volume1/manga:/home/suwayomi/.local/share/Tachidesk/local
    environment:
      - TZ=Asia/Shanghai
      - AUTH_MODE=basic_auth
      - AUTH_USERNAME=replace_with_your_username
      - AUTH_PASSWORD=replace_with_a_strong_password
      - BACKUP_TIME=00:00
      - BACKUP_INTERVAL=1
      - BACKUP_TTL=14
    restart: unless-stopped
```

启动前需要修改：

| **项目 ** | **修改方法** |
| --------- | ------------ |

| `user`                                  | 替换为实际账号的 `UID:GID`；如暂不使用，也可先删除该行，出现权限问题后再配置 |
| --------------------------------------- | ---------------------------------------------------------------------------- |
| 第一个宿主机路径                        | 替换为实际 Suwayomi 数据目录                                                 |
| 第二个宿主机路径                        | 替换为实际漫画目录                                                           |
| `AUTH_USERNAME`                         | 替换为自己的登录用户名                                                       |
| `AUTH_PASSWORD`                         | 替换为独立的强密码                                                           |
| `4567:4567`                             | 如果宿主机 4567 被占用，只修改左侧端口                                       |
| SOCKS\_PROXY\_ENABLED（环境变量，可选） | 设置为 true 时启用代理                                                       |
| <br>（环境变量，可选）                  | 指定 SOCKS 代理的主机地址                                                    |
| SOCKS\_PROXY\_PORT（环境变量，可选      | 代理主机的端口号                                                             |

**两个容器内路径不要修改：**

```text
/home/suwayomi/.local/share/Tachidesk
/home/suwayomi/.local/share/Tachidesk/local
```

虽然项目已经更名为 Suwayomi，容器内仍保留历史上的 `Tachidesk` 路径。

2. Docker Compose（<span style="color: rgb(36, 41, 46)">带 FlareSolverr 版本）</span>  
   <span style="color: rgba(0, 0, 0, 0.9)"><strong>yaml</strong></span>
   ```yaml
   services:
     suwayomi:
       image: ghcr.io/suwayomi/suwayomi-server:stable
       container_name: suwayomi
       user: "0:0"
       ports:
         - "4567:4567"
       volumes:
         - /volume1/docker/suwayomi/data:/home/suwayomi/.local/share/Tachidesk
         - /volume1/manga:/home/suwayomi/.local/share/Tachidesk/local
       environment:
         - TZ=Asia/Shanghai
         - AUTH_MODE=basic_auth
         - AUTH_USERNAME=replace_with_your_username
         - AUTH_PASSWORD=replace_with_a_strong_password
         - BACKUP_TIME=00:00
         - BACKUP_INTERVAL=1
         - BACKUP_TTL=14
         - FLARESOLVERR_ENABLED=true
         - FLARESOLVERR_URL=http://flaresolverr:8191
       restart: unless-stopped
   flaresolverr:
       image: ghcr.io/thephaseless/byparr:latest
       container_name: flaresolverr
       environment:
         - TZ=Asia/Shanghai
       restart: unless-stopped
   ```

<span style="color: rgb(36, 41, 46)">FlareSolverr 主要用于帮助绕过网站的反爬虫机制（如 Cloudflare 等服务的验证码或浏览器验证），确保 Suwayomi-Server 能够正常访问和抓取那些启用了反爬虫措施的漫画源内容。</span>

修改参数：

| FLARESOLVERR\_ENABLED（环境变量，可选） | 设置为 true 时启用 FlareSolverr |
| --------------------------------------- | ------------------------------- |
| FLARESOLVERR\_URL（环境变量，可选）     | FlareSolverr 的 URL             |

### **关于本文的 **`0:0`** 运行方式**

官方容器镜像默认按非 root 方式设计，但本文根据实际绿联部署选择：

```yaml
    user: "0:0"
```

这会让容器内进程以 root 身份运行，从而减少宿主机共享目录 UID/GID 不一致导致的读写问题，但需要注意：

- 容器生成的配置、数据库和下载文件可能属于 root；
- 普通 NAS 账号后续可能无法直接修改或移动这些文件；
- 容器对挂载目录具有较高操作权限；
- 不应把无认证服务直接暴露到局域网之外；
- 本地漫画目录应使用 `:ro` 只读挂载，降低误修改原文件的风险。

数据目录必须保持可写，不能添加 `:ro`。

3. ** 为什么主配置使用 **`basic_auth`

官方支持 `none`、`basic_auth`、`simple_login` 和 `ui_login` 等认证模式。为了后文的漫阅接入示例复用同一组用户名和密码，本文采用 `basic_auth`。

原绿联教程对漫阅接入的说明是：服务器书库连接使用匿名或 HTTP Basic 认证，不能直接复用网页表单登录的 Cookie 或会话状态。++[来源：绿联社区原教程](https://club.ugnas.com/forum.php?mod=viewthread&tid=7542)++

如果只使用浏览器，也可以根据实际需要评估 `ui_login`，但不要在切换认证方式后仍假设旧客户端能够沿用网页登录状态。

HTTP Basic 不等于传输加密。局域网之外访问时，应使用反向代理和 HTTPS，或通过可信的私有组网方式连接，不要直接把 4567 端口暴露到公网。++[来源：官方认证说明](https://github.com/Suwayomi/Suwayomi-Server/wiki/Configuring-Suwayomi%E2%80%90Server#authentication)++

4. **启动项目**

保存 Compose 后，在绿联 Docker 中启动项目，等待镜像拉取和初始化完成。

如果通过 SSH 管理，并将文件保存为：

```text
/volume1/docker/suwayomi/compose.yaml
```

可以执行：

```bash
cd /volume1/docker/suwayomi
docker compose config
docker compose pull
docker compose up -d
```

命令作用：

1. `docker compose config`：检查 YAML 和配置能否正确解析；
2. `docker compose pull`：拉取稳定版镜像；
3. `docker compose up -d`：后台创建并启动容器。

> `docker compose config` 会显示配置中的认证信息，不要把完整输出发到公开论坛或 issue。

5. **其他安装方式简述**

官方还提供 Windows、macOS、Linux 桌面套件，以及直接运行 JAR 的方式。直接运行当前服务器 JAR 需要 **JRE 21 或更新版本**：

<span style="color: rgba(0, 0, 0, 0.9)"><strong>bash</strong></span>

```bash
java -jar Suwayomi-Server-vX.Y.Z-rxxxx.jar
```

将文件名替换为实际下载文件。桌面套件与 Docker 的目录和权限规则不同，不要把本文的绿联容器路径套用到桌面安装中。++[来源：官方运行说明](https://github.com/Suwayomi/Suwayomi-Server#downloading-and-running-the-app)++

### **五、初始配置**

1. **登录与中文界面**

在同一局域网的电脑或移动设备浏览器中打开：

```text
http://<NAS_IP>:4567
```

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261202121942274.png)

输入 Compose 中设置的用户名和密码。

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261202122124851.png)

需要中文界面时，可进入：

```text
Settings → Appearance
```

在语言选项中选择中文。菜单名称可能随 WebUI 更新而变化；如果当前版本没有所需语言，可以暂时使用浏览器翻译。

2. **环境变量与 WebUI 设置的关系**

首次启动后，数据目录中会生成 `server.conf`。该文件采用 HOCON 格式，但 Docker 部署通常不需要手工编写整份配置。

需要特别注意：**Compose 环境变量会在容器启动时覆盖对应设置。**

例如，Compose 中已经设置：

```yaml
      - AUTH_MODE=basic_auth
      - AUTH_USERNAME=replace_with_your_username
      - AUTH_PASSWORD=replace_with_a_strong_password
```

那么对应账号设置应以 Compose 为准。修改后需要重新应用配置：

```bash
cd /volume1/docker/suwayomi
docker compose up -d
```

仅执行 `docker compose restart`，不会把编辑后的 Compose 配置重新应用到容器。

3. **下载与自动备份**

默认下载目录为：

```text
/volume1/docker/suwayomi/data/downloads
```

如果希望下载时自动打包为 CBZ，可以在 `environment` 中增加：

```yaml
      - DOWNLOAD_AS_CBZ=true
```

本文示例还配置了：

- 每天 `00:00` 自动备份；
- 每天创建一次；
- 自动备份保留 14 天。

默认备份位于：

```text
/volume1/docker/suwayomi/data/backups
```

建议把备份再复制到其他磁盘或设备。应用恢复备份并不等同于恢复全部下载文件，官方故障恢复说明明确指出，恢复备份不会恢复已下载章节。++[来源：官方恢复说明](https://github.com/Suwayomi/Suwayomi-Server/wiki/Troubleshooting#general-troubleshooting)++

### **4. 可选：单独挂载下载目录**

如果希望把下载内容放到另一个共享目录，可以使用三个挂载，并把 `downloads` 放在父数据目录之前：

```yaml
    volumes:
      - /volume1/downloads/suwayomi:/home/suwayomi/.local/share/Tachidesk/downloads
      - /volume1/docker/suwayomi/data:/home/suwayomi/.local/share/Tachidesk
      - /volume1/manga:/home/suwayomi/.local/share/Tachidesk/local
```

第一个宿主机路径需要按实际情况修改。官方特别提醒：单独配置 `downloads` 挂载时，顺序不能随意颠倒。++[来源：官方 Downloads Folder 说明](https://github.com/Suwayomi/Suwayomi-Server-docker#downloads-folder)++

### **六、基本使用**

1. **按官方规则整理本地漫画**

不要把若干作品的压缩包直接堆在 `/volume1/manga` 根目录。每个作品应有独立子文件夹。

#### **方式一：每话一个压缩包**

```text
/volume1/manga/
├── 作品A/
│   ├── cover.jpg
│   ├── ch001.cbz
│   └── ch002.cbz
└── 作品B/
    ├── cover.jpg
    └── Chapter 01.cbz
```

规则如下：

- 第一层目录是作品；
- 压缩包文件名会成为章节名；
- `cover.jpg` 放在作品目录根目录；
- 章节、页码建议使用统一排序和补零命名，如 `ch001.cbz`、`page01.jpg`。

#### **方式二：每话一个图片目录**

```text
/volume1/manga/
└── 作品A/
    ├── cover.jpg
    ├── Chapter 01/
    │   ├── page01.png
    │   └── page02.png
    └── Chapter 02/
        ├── 01.jpg
        └── 02.jpg
```

官方支持的章节格式包括图片目录、ZIP/CBZ、RAR/CBR 和 EPUB。目录与 ZIP/CBZ 通常有更好的性能；RAR5 格式的 RAR/CBR 不受支持，可以尝试先解压，再重新打包为 CBZ。++[来源：Local Source 官方文档](https://github.com/Suwayomi/Suwayomi-Server/wiki/Local-Source)++

还可以在作品目录中添加 `details.json` 补充标题、作者和简介，但这不是必须的，具体字段以官方 Local Source 文档为准。

2. **将本地作品加入服务器书库**

整理好文件后：

1. 打开 `http://<NAS_IP>:4567`；
2. 进入 `Browse`；
3. 打开 `Sources`；
4. 找到 `Local source`；
5. 确认作品和章节已经出现；
6. 打开一部测试作品；
7. 将作品加入服务器书库；
8. 打开一章，检查封面、页序和翻页。

**只把文件复制进目录，不等于作品已经加入服务器书库。**部分客户端主要读取服务器书库，因此网页中能看到 Local source 文件，并不代表客户端一定已经能列出该作品。

以后向作品中追加新章节时，需要在 WebUI 的作品详情中手动刷新章节列表。本地内容较多时，首次扫描可能需要等待。

3. **添加在线扩展商店**

在 `Settings → Browse` 设置页找到 `Extension stores`，添加：

```text
https://github.com/keiyoushi/extensions/raw/repo/index.pb
```

Suwayomi 官方支持 JSON 或 Protocol Buffers 格式的 Mihon 兼容扩展商店。部分旧文章使用 `index.min.json`，本文优先采用 Keiyoushi 当前入门文档中的 `index.pb`。++[来源：Keiyoushi 入门文档](https://keiyoushi.github.io/docs/guides/getting-started)++

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261202122504161.png)

也可以写入 Compose：

```yaml
      - EXTENSION_STORES=["https://github.com/keiyoushi/extensions/raw/repo/index.pb"]
```

但这会让环境变量在启动时覆盖对应设置。通过 UI 或环境变量管理即可，不建议同时维护两处。

添加后：

1. 打开 `Browse → Extensions`；
2. 安装所需扩展；
3. 切换到 `Sources`；
4. 按需要设置语言筛选；
5. 搜索作品并加入书库；
6. 阅读或下载章节。

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261202122616722.png)

书库搜索主要用于已收藏作品；寻找新作品时，应进入具体 `Sources` 搜索。找不到作品时，可以尝试原名、英文名或日文罗马音，不一定是扩展故障。

4. **可选：配置 Byparr**

只有日志明确提示 Cloudflare bypass 时才需要这部分。它不能保证所有网站都可访问，也不能修复已经失效的扩展。

在 `suwayomi.environment` 中合并：

```yaml
      - FLARESOLVERR_ENABLED=true
      - FLARESOLVERR_URL=http://byparr:8191
```

然后在顶层 `services:` 下增加：

```yaml
  byparr:
    image: ghcr.io/thephaseless/byparr:latest
    container_name: byparr
    environment:
      - TZ=Asia/Shanghai
    restart: unless-stopped
```

重新应用并检查：

```bash
cd /volume1/docker/suwayomi
docker compose up -d
docker compose ps
docker compose logs --tail=100 byparr
```

两个服务位于同一 Compose 网络，因此不需要把 Byparr 的 8191 端口映射到宿主机。

官方模板可能将服务命名为 `flaresolverr`，但实际镜像仍是 Byparr。服务名可以不同，只要 `FLARESOLVERR_URL` 中的主机名与服务名一致即可。++[来源：官方 Compose 模板](https://github.com/Suwayomi/Suwayomi-Server-docker/blob/main/docker-compose.yml)++

### **常见问题与故障排查**

1. **NAS无法拉取镜像**

- **问题现象：**项目停留在拉取镜像，或提示连接 GHCR 失败。
- **可能原因：**NAS 无法访问 `ghcr.io`，或 DNS、网络连接存在异常。
- **排查步骤：**查看 Docker 项目日志，并检查 NAS 的网络和 DNS。
- **解决办法：**换用能够访问 GHCR 的网络；如果已有可信的镜像流转流程，也可以转到自己控制的仓库。不要随手替换为来源不明的第三方 Suwayomi 镜像。

2. **镜像已下载，但日志停在 **`libcef.so`** 或 **`LD_PRELOAD`

- **问题现象：**容器反复退出，日志末尾只有相关内容。
- **可能原因：**官方 Docker 文档指出，镜像下载异常有时会导致这类启动失败。
- **排查步骤：**

```bash
docker ps -a --filter name=suwayomi
docker logs --tail=200 suwayomi
```

- **解决办法：**确认绑定挂载数据已保留后，可以尝试删除并重新拉取镜像：

```bash
cd /volume1/docker/suwayomi
docker compose down
docker image rm ghcr.io/suwayomi/suwayomi-server:stable
docker compose pull
docker compose up -d
```

++[来源：官方 Docker 故障说明](https://github.com/Suwayomi/Suwayomi-Server-docker#memory)++

3. **网页能打开，但看不到本地作品**

- **问题现象：**WebUI 正常，Local source 为空或部分作品不可见。
- **可能原因：**挂载路径错误、漫画直接堆在根目录、权限不足，或目录结构不符合规则。
- **排查步骤：**
  1. 确认漫画挂载到容器内 `.../Tachidesk/local`；
  2. 确认每个作品都有独立子文件夹；
  3. 检查目录 UID/GID；
  4. 检查 Compose 的 `user`；
  5. 在 WebUI 中刷新章节列表。
- **解决办法：**修正目录结构，并让 `user` 对应具有读取权限的账号。不要先通过递归开放所有写权限来掩盖路径问题。

4. **容器提示 **`Permission denied`

- **问题现象：**无法生成 `server.conf`，或无法写入下载、备份目录。
- **可能原因：**数据目录所有者与 Compose 的 `user` 不一致。
- **排查步骤：**

```bash
stat -c '%u:%g %n' /volume1/docker/suwayomi/data
id <NAS用户名>
```

- **解决办法：**假设实际使用 `1000:1000`，可以修正数据目录：

```bash
sudo chown -R 1000:1000 /volume1/docker/suwayomi/data
```

然后重新启动项目。对已有漫画目录只需确保读取权限，不要随意递归修改所有权。

5. **4567 端口冲突**

- **问题现象：**项目启动时提示端口绑定失败或 `address already in use`。
- **可能原因：**NAS上已有服务使用 4567。
- **排查步骤：**

```bash
sudo ss -lntp | grep ':4567'
```

- **解决办法：**只修改端口映射左侧：

```yaml
    ports:
      - "4568:4567"
```

重新创建项目后，访问：

```text
http://<NAS_IP>:4568
```

容器内部仍使用 4567，不需要同时修改 `BIND_PORT`。

6. **修改配置后服务无法启动**

- **问题现象：**编辑 Compose 或 `server.conf` 后，容器退出并出现配置解析错误。
- **可能原因：**YAML 缩进错误、HOCON 格式错误，或环境变量与 UI 设置冲突。
- **排查步骤：**

```bash
cd /volume1/docker/suwayomi
docker compose config
docker compose logs --tail=200 suwayomi
```

- **解决办法：**先修正报错项。如果确认是 `server.conf` 损坏，可以停止服务后备份并删除该文件，让程序重新生成：

```bash
cd /volume1/docker/suwayomi
docker compose down
cp data/server.conf data/server.conf.bak
rm data/server.conf
docker compose up -d
```

这会重置文件中的手工配置，不要同时删除数据库或整个数据目录。++[来源：官方配置故障说明](https://github.com/Suwayomi/Suwayomi-Server/wiki/Configuring-Suwayomi%E2%80%90Server#troubleshooting)++

7. **压缩包能读取目录，但章节无法打开**

- **问题现象：**作品和章节已经出现，打开压缩包章节时失败。
- **可能原因：**压缩包格式不受支持，例如 RAR5。
- **排查步骤：**换用一个已知正常的 ZIP/CBZ 测试。
- **解决办法：**优先使用 ZIP/CBZ；RAR5 的 RAR/CBR 可以先解压，再重新打包为 CBZ。

8. **扩展商店为空或扩展超时**

- **问题现象：**商店列表为空、图源未出现，或日志包含 `Timed out waiting for page list`。
- **可能原因：**商店不可达、语言筛选影响显示、扩展与网站不兼容，或 WebView 组件异常。
- **排查步骤：**
  1. 核对商店索引地址；
  2. 检查 NAS 能否访问商店和图源网站；
  3. 检查语言筛选；
  4. 在问题作品页面使用 `Open in WebView`。
- **解决办法：**如果 WebView 能打开，优先排查扩展和图源；如果 WebView 也报错，官方建议停止服务后删除 `bin` 和 `cache`：

```bash
cd /volume1/docker/suwayomi
docker compose down
rm -rf data/bin data/cache
docker compose up -d
```

这里只删除官方指定的组件和缓存目录，不要删除整个 `data`。++[来源：官方扩展排错](https://github.com/Suwayomi/Suwayomi-Server/wiki/Troubleshooting#extension-times-out)++

9. **返回 **`HTTP error 429`

- **问题现象：**搜索、更新或下载时收到 HTTP 429。
- **可能原因：**图源或追踪服务限制了请求频率。
- **排查步骤：**确认是否刚进行过批量迁移、全库更新或大量下载。
- **解决办法：**减少请求量，暂停批量操作并等待，不要持续重试。++[来源：官方 429 说明](https://github.com/Suwayomi/Suwayomi-Server/wiki/Troubleshooting#http-error-429)++

10. **数据库报错**

- **问题现象：**日志包含 SQL、字段不存在或 H2 数据库读取错误。
- **可能原因：**数据库损坏、异常关机，或 preview 与 stable 之间降级。
- **排查步骤：**确认前后镜像通道，并检查近期备份。
- **解决办法：**如果问题出现在 preview 降级后，官方建议恢复原来的 preview；其他损坏情况需要先备份，再按官方通用恢复流程处理。不要在未备份时删除整个数据目录。++[来源：官方数据库排错](https://github.com/Suwayomi/Suwayomi-Server/wiki/Troubleshooting#broken-database)++
