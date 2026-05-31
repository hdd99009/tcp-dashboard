# TCP Network Tuning Dashboard (Local Static Edition)

> **致谢与声明 (Credits)**
> 本项目 Fork 自 [@666shen] 的优秀开源项目 [https://github.com/666shen/tcp-dashboard]。原作者在 TCP 拥塞控制、网卡多队列 (RPS/RSS) 以及大流量并发调优方面的底层逻辑非常硬核且专业。在此向原作者的辛勤开源与技术分享表示感谢！

## 为什么会有这个分支？

原版脚本提供了非常便捷的 `curl` 在线一键更新和快捷键分发机制，非常适合个人快速部署。

但在**企业级生产环境**或**零信任安全架构 (Zero-Trust)** 下，服务器通常受到严格的网络审计控制，不允许脚本在运行时动态拉取外部未校验的代码（即存在单点依赖或供应链风险）。

为了让我自己和有类似需求的朋友能在生产环境（如业务反代节点、高防服务器）中安心使用这套优秀的内核调优逻辑，我制作了这个**纯静态、无网络依赖**的分支。

## 本分支做了哪些改动？

本分支**完全保留了原版的所有底层网络优化、内核参数调整 (sysctl) 和 iptables 规则**，仅对分发与运行机制进行了以下裁剪：

1. **移除在线自动更新逻辑**：剥离了原脚本中动态 `curl` 远程服务器拉取最新代码的步骤，确保脚本在服务器上运行的过程是 100% 静态、不可变且对运维完全透明的。
2. **移除外部域名依赖**：脚本运行不再依赖任何第三方域名，完全通过本地执行，杜绝了域名劫持或过期带来的潜在风险。
3. **保留纯粹的本地执行机制**：你可以直接通过 `bash tcp.sh` 运行本脚本，所有变更均在你眼皮底下发生。

## 使用方法

下载本仓库的 `tcp.sh` 到你的服务器上，赋予执行权限后直接使用 root 权限运行：

```bash
wget [https://raw.githubusercontent.com/hdd99009/tcp-dashboard/local-static/tcp.sh](https://raw.githubusercontent.com/hdd99009/tcp-dashboard/local-static/tcp.sh)
chmod +x tcp.sh
sudo bash tcp.sh