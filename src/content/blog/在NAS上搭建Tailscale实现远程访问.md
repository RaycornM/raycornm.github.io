---
title: '在NAS上搭建Tailscale实现远程访问'
description: 'Tailscale 是一款基于 WireGuard 技术的网络连接工具，旨在帮助用户快速构建安全的私有网络。通过其高效的点对点技术，Tailscale 提供了安全、可靠的网络连接。它支持多种操作系统，包括 Linux、Windows、macOS、iOS 和 Android。'
pubDate: 'Dec 14 2026'
tags: [NAS, 自托管, 工具, 教程, 网络]
heroImage: 'https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/c0f4aaa3-989f-4609-842f-0e42e07ffa1b.png'
---

### **应用简介**

Tailscale 是一款基于 WireGuard 技术的网络连接工具，旨在帮助用户快速构建安全的私有网络。通过其高效的点对点技术，Tailscale 提供了安全、可靠的网络连接。以下是其主要特点：

- 基于 WireGuard 协议，所有数据传输均经过强加密处理，确保传输过程中的数据安全。
- 无需复杂的网络配置，只需安装客户端并登录账户，即可轻松实现设备间的直接连接。
- 支持多种操作系统，包括 Linux、Windows、macOS、iOS 和 Android。
- 利用点对点连接，绕过中心节点，降低延迟并提升传输效率。
- 支持构建私有云服务，例如文件服务器、游戏服务器等。

Tailscale 适用于多种场景，例如当你在外出需要访问家里或公司的电脑、NAS、等设备时，可以在手机或电脑安装 Tailscale 客户端后，登录同一个 Tailscale 账号，所有设备都会自动连接到同一个虚拟局域网内，你可以像在本地一样访问这些设备。

### **准备工作**

#### **注册 Tailscale 账号**

1. 打开 [Tailscale 登录页面](https://login.tailscale.com/)。
2. 选择一种方便的登录方式，例如使用微软账号或苹果账号，也可尝试其他选项。

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/c0f4aaa3-989f-4609-842f-0e42e07ffa1b.png)

#### 下载客户端

登录后点击 **Skip this introduction** 跳过初始引导。点击 **Download** 按钮，可以根据需要选择客户端版本。

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261214202327483.png)

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261214202409834.png)

#### 生成身份验证密钥

1. 在 **“Settings”** 页面，点击“​**Generate auth key**”生成身份验证密钥。

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261214202441382.png)

2. 打开 **Reusable** 开关，点击 ​**Generate key**。

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261214202500926.png)

3. 复制生成的密钥，并将其保存到记事本中，供后续操作使用。
4. 保存完成后，点击 ​**Done**。

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261214202537642.png)

### **Docker Compose 配置部署**

在 NAS 系统上，推荐使用项目 **Docker Compose** 快速部署容器，适合需同时管理多个容器的场景，这种方法简化了容器的部署与管理工作。以下是使用 Docker Compose 部署的详细步骤。

1. 打开 **“Docker”** 应用，点击【项目】 \> 【创建】，启动项目创建向导。
2. 在项目创建向导中，输入以下容器的 Docker Compose 配置信息。这些配置仅供参考，您可以根据自己的需求进行调整。

```gcode
services:
  tailscale:
    container_name: tailscale
    image: tailscale/tailscale:latest # 镜像名
    restart: always #重启策略
    volumes:
      - ./tun:/dev/net/tun  
      - ./lib:/var/lib  
    environment:
      - TS_AUTH_KEY=tskey-auth-k5msULvKo511CNTRL-odJfJb2aQcKSprp9JpLwcKd58Fws4Pje # 填写刚才生成的密钥
      - TS_STATE_DIR=/var/lib/tailscale # 固定值，无需进行修改
      - TS_ROUTES=192.168.31.0/24 #填写你的路由网关
    network_mode: host # 使用主机网络模式
    privileged: true # 特权模式
```

3. 填写好配置文件后，点击“立即部署”，系统会自动拉取镜像并启动容器。

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261214202825784.png)

#### Compose 配置参数说明

|<p><span data-type="strong">参数</span></p>&#10;|<p><span data-type="strong">说明</span></p>&#10;|
| :-| :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|<p><span data-type="strong">image</span></p>&#10;|<p>指定 Docker 镜像，<span data-type="code">latest</span>表示使用最新版本的镜像。</p>&#10;|
|<p><span data-type="strong">restart</span></p>&#10;|<p>设定重启策略为 <span data-type="code">always</span>，容器在崩溃或停止时会自动重启，确保服务持续运行。</p>&#10;|
|<p><span data-type="strong">environment</span></p>&#10;|<p>设置环境变量，以配置容器中的服务。</p>&#10;<p><span data-type="code">TS_AUTH_KEY</span>：身份验证的授权密钥，在 Tailscale 控制台生成。</p>&#10;<p><span data-type="code">TS_STATE_DIR</span>：Tailscale 的状态目录，容器内部固定为 <span data-type="code">/var/lib/tailscale</span>。</p>&#10;<p><span data-type="code">TS_ROUTES</span>：用于配置路由设置，以便通过 Tailscale 管理特定局域网的流量。请根据实际网络配置填写正确的子网范围。例如您的路由器网关地址是 <span data-type="code">192.168.31.1</span>，则应在此处填写 <span data-type="code">192.168.31.0/24</span>。</p>&#10;|
|<p><span data-type="strong">ports</span></p>&#10;|<p>端口映射：将 NAS 的 8096 端口映射到容器的 8096 端口，通过 <span data-type="code">http://NAS_IP:端口</span> 访问 Web 界面。</p>&#10;|
|<p><span data-type="strong">volumes</span></p>&#10;|<p>映射 NAS 本地文件夹到容器内的挂载路径。</p>&#10;<p><span data-type="code">./tun:/dev/net/tun</span>：TUN 虚拟网络，Tailscale 需要访问 TUN 虚拟网络设备。冒号左侧 <span data-type="code">./tun</span> 是 NAS 上的相对路径（相对于 Compose 文件所在目录）。右侧 <span data-type="code">/dev/net/tun</span> 是容器内部路径。</p>&#10;<p><span data-type="code">./lib:/var/lib</span>： Tailscale 的状态存储目录冒号左侧的<span data-type="code">./lib</span> 替换为你在NAS上存放影视的实际路径。</p>&#10;|
|<p><span data-type="strong">network</span><span data-type="strong">_</span><span data-type="strong">mode</span></p>&#10;|<p>主机网络模式，可直接访问主机网络资源，同时支持使用 NAS 的 IPV6 地址。</p>&#10;|
|<p><span data-type="strong">privileged</span></p>&#10;|<p>启用特权模式，允许容器访问主机的网络设备。</p>&#10;|
|<p><span data-type="strong">补充说明</span></p>&#10;|<p><span data-type="code">./</span> 表示路径是在当前创建的项目所选择的存放路径内</p>&#10;<p><span data-type="code">./:/</span>表示将 NAS 本地 <span data-type="code">./</span> 目录挂载到容器 <span data-type="code">/</span>目录。</p>&#10;<p>冒号前是 NAS 内文件夹的存储路径，冒号后是容器内对应的挂载映射路径。</p>&#10;|

### **使用指南**

容器部署运行后，登录 [Tailscale 管理控制台](https://login.tailscale.com/admin/machines)。检查 NAS 是否显示在 **Machines** 列表中。如果显示就表示 Tailscale 已成功部署。

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261214202913840.png)

#### 禁用设备密钥过期策略

默认情况下，设备密钥具有有效期。为减少重复配置，可在控制台中禁用密钥自动过期策略。

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261214202937673.png)

#### **设置组网路线**

在设备控制台点击“Edit route settings”勾选对应网关地址。

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261214202959011.png)

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261214203018635.png)

#### 使用 Tailscale 和 NAS 组网

1. 从 [Tailscale 下载页面](https://tailscale.com/download)下载客户端，以 Windows 为例，选择需要的客户端下载并安装。

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261214203112949.png)

2. 客户端安装完成后，在 Windows 系统中，右键任务栏中的 Tailscale 图标，选择 ​ **“Log in”** 。系统会在浏览器中打开Tailscale的登录界面。

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261214203138933.png)

3. 登录成功后，点击 ​ **“Connect”** ​，设备会显示在  **“Machines”**  列表中。

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261214203205428.png)

4. 为了简化管理，您可以选择禁用设备密钥的自动过期策略。这一操作与之前提到的在NAS设备上禁用密钥自动过期的方法相同。

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261214203245699.png)

#### 通过 Tailscale 访问 NAS

请确保客户端设备已登录并运行 Tailscale。在浏览器地址栏输入 NAS 的内网 IP 地址，即可访问 NAS 提供的 Web 服务。

#### 通过 Tailscale 映射网络驱动器远程访问 NAS 文件

1. 右键任务栏中的 Tailscale 图标，选择Network Devices -> My Devices -> 连接的NAS的名称，点击NAS名称自动复制Tailscale提供的ip地址。

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261214203927899.png)

2. 打开文件资源管理器，右键点击 **此电脑** ，选择映射网络驱动器。

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261215115625151.png)

3. 在弹出窗口粘贴从 Tailscale 复制得到的ip地址，在前面加上  **' \\ '**  ，末尾加上  **' \ '**  后接想要映射的文件夹名称，也可以点击浏览按钮，直接在窗口选择想要的文件夹。

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261215120008905.png)

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261215120425748.png)

4. 填好想要映射的地址后，勾选使用其他凭据连接，点击完成，会弹出输入网络凭据窗口，输入NAS的用户名和密码，点击确定，即可完成映射。

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261215120749654.png)

### **注意事项**

- 容器文件路径可自行设定，网页访问时，容器端口和本地端口需一致，不同容器的本地端口不能冲突。
- 容器网页链接仅在 bridge 桥接模式下可访问。

‍
