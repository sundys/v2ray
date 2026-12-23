# v2ray-agent

- [感谢 JetBrains 提供的非商业开源软件开发授权](https://www.jetbrains.com/?from=v2ray-agent)


[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![Telegram Channel](https://img.shields.io/badge/Telegram-Channel-blue)](https://t.me/v2rayAgentChannel)
[![Telegram Group](https://img.shields.io/badge/Telegram-Group-blue)](https://t.me/technologyshare)
[![Official Website](https://img.shields.io/badge/Website-v2ray--agent.com-blue)](https://www.v2ray-agent.com/)
[![English Version](https://img.shields.io/badge/English-Version-blue)](documents/en/README_EN.md)

基于 Bash 的 Xray-core / sing-box 安装与管理脚本，支持普通主机部署和 Docker Reality 独立部署。

## 功能

*   **多核心支持:** 支持 Xray-core 和 sing-box，可按需安装单核心或组合使用.
*   **多协议支持:** 支持 VLESS（TLS、Reality、XHTTP）、VMess、Trojan、Hysteria2、Tuic、NaiveProxy、AnyTLS，以及独立 SOCKS5 入站.
*   **TLS 与 Reality:** TLS 协议可通过 acme.sh 自动申请和续订证书；Reality 支持无域名部署.
*   **易于管理:** 提供菜单管理用户、配置、核心版本、日志和证书，并支持二维码及客户端节点信息输出.
*   **订阅支持:** 生成和管理订阅链接，支持远程订阅配置.
*   **分流管理:** 提供 WARP/WireGuard（IPv4/IPv6）、IPv6、SOCKS5、DNS、VMess+WS、SNI 反向代理等分流能力，可用于流媒体等场景.
*   **网络策略管理:** 支持 Hysteria2 端口跳跃、域名黑名单和 BT/P2P 下载限制.
*   **Docker Reality:** 无需域名即可通过 Docker 部署 VLESS-Reality，支持 Vision、XHTTP 或同时启用两种模式，并提供交互式和命令行参数模式.
*   **更多内容请访问[官方网站](https://www.v2ray-agent.com/categories/jiao-cheng)、[备用](https://www.592083.com/categories/jiao-cheng)、[X](https://x.com/v2rayagent)**

## 环境要求

*   **脚本版:** Linux、root 权限，支持 CentOS、Debian、Ubuntu 和 Alpine；支持 amd64/x86_64、arm64/aarch64.
*   **Docker Reality:** Linux、root 或 sudo 权限，以及正在运行的 Docker；脚本可在交互模式下提示安装 Docker.

## 快速开始

### 安装脚本版

```
wget -P /root -N --no-check-certificate "https://raw.githubusercontent.com/sundys/v2ray/master/install.sh" && chmod 700 /root/install.sh && /root/install.sh
```

### 使用

安装后，运行以下命令可再次打开管理菜单:

```
vasma
```

### 安装Docker版
```
wget -P /root -N --no-check-certificate "https://raw.githubusercontent.com/sundys/v2ray/master/shell/docker_reality.sh" && chmod 700 /root/docker_reality.sh && /root/docker_reality.sh
```

### 使用 

* [Docker Reality 使用说明](https://www.v2ray-agent.com/archives/019e1b57-92b3-70ab-8919-cdf8c0bb4fe9)
 
安装后，运行以下命令可再次打开管理菜单:

```
vasmad
```

## 文档和指南

*   [SOCKS5 入站与分流出站：简明教程](https://www.v2ray-agent.com/archives/01a1b212-d16c-743c-a4b1-d6150a948bda)

*   [八合一脚本从入门到精通](https://www.v2ray-agent.com/archives/1710141233)
*   [脚本快速搭建教程](https://www.v2ray-agent.com/archives/1682491479771)
*   [脚本使用注意事项](https://www.v2ray-agent.com/archives/1679931532764)
*   [脚本异常处理](https://www.v2ray-agent.com/archives/1684115970026)   
*   [VPS选购攻略](https://www.v2ray-agent.com/archives/1679975663984)
*   [垃圾VPS大救星，hysteria2最新协议一键搭建](https://www.v2ray-agent.com/archives/1697162969693)
*   [RackNerd低价 联通AS4837套餐，年付10美起](https://www.v2ray-agent.com/archives/racknerdtao-can-zheng-li-nian-fu-10mei-yuan)
*   [搬瓦工优质套餐推荐](https://www.v2ray-agent.com/archives/2023nian-ban-wa-gong-ji-fang-tui-jian)
*   [DMIT优质套餐推荐](https://www.v2ray-agent.com/archives/1679159868033)

## 社区与支持

*   **Telegram:** [频道](https://t.me/v2rayAgentChannel) | [群组](https://t.me/technologyshare)
*   **网站:** [官网](https://www.v2ray-agent.com/) | [备用](https://www.592083.xyz/)
*   **反馈:** [提交 issue](https://github.com/sundys/v2ray/issues)
*   **X:** [链接](https://x.com/v2rayagent)

## 捐赠

感谢您对开源项目的关注和支持。如果您觉得这个项目对您有帮助，欢迎通过以下方式进行捐赠。

*   [购买VPS捐赠](https://www.v2ray-agent.com/categories/vps)
*   [通过虚拟币向我捐赠](https://www.v2ray-agent.com/1679123834836)

## 本 fork 的定制与上游同步

本仓库是 v2ray-agent 的 fork，在保持上游功能的前提下做了本地化定制。安装与使用方式与上游一致，见上文「快速开始」。

### 分支约定

| 分支 | 内容 | 说明 |
| --- | --- | --- |
| `master` | 上游代码 + 一个定制提交 | 发布分支，安装脚本与伪装站模板由此提供 |
| `upstream-master` | 纯上游代码 | 上游镜像，零定制，用于比对差异与跟进 |

`master` 保持线性历史：跟进上游时只在上游最新提交之上叠加一个「应用定制」提交，不使用合并提交。

### 定制点

所有脚本定制均以 `# fork-lock` 注释标记，可用 `grep -n 'fork-lock' install.sh` 快速定位：

*   伪装站菜单 1-9 标题改为与 `fodder/blog/unable/html1-9.zip` 对应的分类（weather、music、tech…）
*   移除主菜单「推广区 / Promotion area」广告段
*   nginx 伪装站目录改为 `/var/www/html/`
*   伪装站模板、脚本自更新、`sing-box.json` 的下载地址及项目链接指向本 fork
*   `fodder/blog/unable/html1-9.zip` 替换为本项目定制模板

### 跟进上游更新

```bash
# 1. 拉取上游最新代码
git fetch upstream

# 2. 更新纯上游镜像分支
git switch upstream-master
git merge --ff-only upstream/master
git push origin upstream-master

# 3. 把上游更新并入发布分支（rebase，保持线性历史，不产生合并提交）
git switch master
git rebase upstream-master

# 3.1 若出现冲突：冲突文件先取上游版本，再重放定制
git checkout --ours install.sh shell/install_en.sh
bash fork-patch.sh
git add install.sh shell/install_en.sh
git rebase --continue

# 4. 上游覆盖了定制时，重放定制
bash fork-patch.sh

# 5. 校验并发布
bash -n install.sh
git push origin master
```

注意：rebase 过程中 `--ours` 指上游侧（当前基底），`--theirs` 指本仓库的定制提交，冲突时务必取 `--ours` 再重放定制，否则会丢掉上游更新。

`fork-patch.sh` 是幂等的：重复执行结果一致，只处理确有变化的文件；改动前保留 `.forkpatch.bak` 备份，并对 shell 脚本做 `bash -n` 语法校验。定制已全部就位时输出「无需改动」。

### 版本标签

*   `v3.5.x`：指向 `master` 上对应的发布提交
*   `upstream-v3.5.x`：上游原始标签存档，避免与上游同名标签冲突

## 许可证

本项根据 [AGPL-3.0 许可证](LICENSE) 授权.
