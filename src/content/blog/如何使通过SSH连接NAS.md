---
title: '如何使通过SSH连接NAS'
description: '> **Stirling PDF** 是 GitHub 上排名第一的开源 PDF 处理平台，提供 50+ 种 PDF 工具'
pubDate: 'Dec 07 2026'
tags: [NAS, 自托管, 工具, 教程, 网络]
heroImage: 'https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261207115300995.png'
---

<span style="color: rgb(51, 51, 51)">NAS开启SSH后可以使用电脑自带的终端用命令行连接，也可以用专门的客户端来连接。如果是在</span>外网状态还可以通过webssh容器<span style="color: rgb(51, 51, 51)">来连接。</span>

### 一、命令行连接
<span style="color: rgb(51, 51, 51)">语法：</span>

```plaintext
ssh \[options\] \[user@\]hostname \[command\]
```

<span style="color: rgb(51, 51, 51)">参数说明：</span>

- user : 要连接的远程主机的用户名
- hostname  远程主机的名称或IP地址。
- \[command\]：可选的在远程主机上执行的命令。

<span style="color: rgb(51, 51, 51)">常用选项：</span>

- -l <user>：指定要登录的用户。
- -p <port>：指定连接到远程主机的端口号，默认是22。
- -i <identity\_file>：指定身份验证文件（私钥文件）。
- -v/-vv/-vvv：调试模式（Verbose），输出连接细节（排错用：-v 基础，-vvv 最详细）

```plaintext
# 如果你的用户名是X，NAS的IP地址是192.168.XX.XX
ssh X@192.168.XX.XX
ssh -l X 192.168.XX.XX

# 如果指定了ssh端口为1145
ssh -p 1145 X@192.168.XX.XX

# 指定私钥文件
ssh -i ~/.ssh/my_key X@192.168.XX.XX
```

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261207111627881.png)

### 二、客户端连接

<span style="color: rgb(51, 51, 51)">安装一个你喜欢的客户端，比如mobaxterm，我以Termius为例:点击new host后填写主机的地址和端口，以及登录的用户名与密码，然后点击connect连接。</span>

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261207112142527.png)

### 三、webssh容器

<span style="color: rgb(51, 51, 51)">如果是在外网状态，也没有穿透等的情况下，也想使用ssh的话，可以安装个容器来实现，比如webssh。</span>
<span style="color: rgb(51, 51, 51)">webssh是一个</span><span style="color: rgb(31, 35, 40)">简易在线ssh和sftp工具, 可在线敲命令和上传下载文件。</span>

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261207112530651.png)

![](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261207112536200.png)

#### 命令行

```plaintext
Usage of ./webssh_linux_amd64:
  -a string
        开启账号密码登录验证, '-a user:pass'的格式传参
  -p int
        服务运行端口 (default 5032)
  -t int
        ssh连接超时时间(min) (default 120)
  -s    保存ssh密码
  -v    显示版本号
```

#### 原理

```plaintext
+---------+     http     +--------+    ssh    +-----------+
| browser | <==========> | webssh | <=======> | ssh server|
+---------+   websocket  +--------+    ssh    +-----------+

```

#### 运行

1. 下载[Github仓库](https://github.com/jrohy/webssh)的++[releases](https://github.com/Jrohy/webssh/releases)++里不同平台的包来执行即可
2. docker运行:
   ```plaintext
   docker run -d --net=host --log-driver json-file --log-opt max-file=1 --log-opt max-size=100m --restart always --name webssh -e TZ=Asia/Shanghai jrohy/webssh
   ```
   支持添加的环境变量:
   ```plaintext
   port: web使用端口, 默认5032
   savePass: 是否保存密码, 默认true
   authInfo: 开启账号密码登录验证, 'user:pass'的格式设置
   ```
3. docker compose运行：

```plaintext
services:
  webssh:
    image: jrohy/webssh:latest
    container_name: webssh
    restart: always
    network_mode: host
    environment:
      - TZ=Asia/Shanghai
      - savePass=true #是否保存密码，不想保存就改成false
      - authInfo=test:test123 #登录web的用户名和密码
      - port=5032 #访问web应用的端口号，取个未被占用的
```

<span style="color: rgb(51, 51, 51)">部署成功后通过nas的ip:port参数配置的端口号打开web端，填入环境变量里【authInfo】的设置的用户名密码进行登录，就来到了主页。</span>  
<span style="color: rgb(51, 51, 51)">输入ip，端口号，用户名，密码即可进行远程ssh登录。</span>

[https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261207114857475.png](https://gh-proxy.org/https://raw.githubusercontent.com/RaycornM/person-picture-bed/main/img/20261207114857475.png)

#### 切换root权限

**sudo su**<span style="color: rgb(51, 51, 51)"> 或 </span>**sudo -i**<span style="color: rgb(51, 51, 51)"> 命令可用于切换到超级用户（root）权限</span>

1. 输入命令后按回车键
2. 输入密码，密码不显示，输入完成后按回车
3. **输入的符号从【$】变成【#】就代表有权限了**

```plaintext
USER_ID@NAS_NAME:~$ sudo -i[sudo] 
password for USER_ID:
root@NAS_NAME:~#
```
