# 华硕魔盒科学上网插件

![冥镰 REAPER](images/cover.png)

**冥镰 REAPER v1.0.6** 是为华硕 ROG 魔盒 GS7 标准版制作的家庭网络分流插件。路由器独立运行，手机、电脑和电视接入主网络后即可按规则分流。

**[下载安装包 · 约 27 MiB](https://github.com/mxd610764388-ctrl/asus-gs7-reaper/releases/download/v1.0.6/flowlan_1.0.6.tar.gz)**　[版本说明](https://github.com/mxd610764388-ctrl/asus-gs7-reaper/releases/tag/v1.0.6)　[反馈问题](https://github.com/mxd610764388-ctrl/asus-gs7-reaper/issues)

> 社区测试版，非华硕官方产品。请使用自己的订阅。插件不提供账号、节点或代理服务。

## 兼容范围

仅面向 **ROG 魔盒 GS7 标准版**，需为 ARM64、带 KoolCenter 软件中心的 MTK 官改固件，并以主路由模式运行。目前透明接管 IPv4。原厂固件、AP 中继模式及其他魔盒型号不适用。

## 安装

1. 下载 **`flowlan_1.0.6.tar.gz`**。保留文件名和压缩格式，在华硕后台「软件中心 → 离线安装」中上传。GitHub 自动生成的仓库压缩包无法安装。
2. 在「已安装」点击「冥镰」，使用当前华硕后台会话进入网络概览。首次如遇证书提示，请先按下方说明核对指纹。
3. 在「订阅」导入自己的 Clash / Mihomo YAML 或兼容的 HTTPS 订阅，回到「概览」开启规则分流。首次安装默认关闭接管。

升级前请备份设置，直接覆盖安装，避免先卸载。卸载会删除配置，完整升级会短暂重启插件服务。建议至少留出 40 MiB JFFS 可用空间，安装时 /tmp 需有 140 MiB 可用空间。

![网络概览，演示数据](images/overview.png)

## 分流与选线

- 内置 615 条有效小火箭规则，支持导入新的 `.conf` 规则文件或粘贴规则。DNS 默认跟随分流表。分流页可输入域名查看命中规则。
- 国内网站默认直连，其他网站按规则选择出口。优先直连已识别的游戏与 UU 流量，支持手工补充游戏服务器 IP。
- 提供规则分流、全局代理和全部直连。可自动优选或手动指定节点，分别为 WhatsApp 和 Meta 选线。
- 支持查看当前连接、流量和运行日志。规则导入不会执行脚本或 URL 改写，部分手机端规则无法直接移植。

![规则及预览，演示数据](images/rules.png)

<details>
<summary>查看节点测速与手机界面</summary>

![节点与测速，演示数据](images/nodes.png)

<img src="images/mobile.png" alt="手机管理台，演示数据" width="390">

</details>

## 手动登录与恢复直连

在已登录的华硕后台另开一个标签页，保留后台的协议、主机名和端口，将路径换成 `/Module_flowlan.asp#help`。点击「获取登录码」，展开「管理地址与证书指纹」核对 SHA-256 指纹。如无法核实或不一致，请关闭页面。取新码后旧码失效，核对后从该页打开管理台即可。

网络异常时，在「概览」点「停止接管」。进不了管理台时，可在上述手动页点「紧急恢复直连」。请勿将管理端口映射到公网，反馈问题时请遮住订阅地址、登录码和设备信息。

## 测试与校验

已完成离线安装、规则解析、浏览器和本地内核联调测试。当前版本尚未完成不同固件的实机验收。截图使用演示数据。

`flowlan_1.0.6.tar.gz` 的 SHA-256

```text
8507a694fe82d53c5cbb78ed35eed532085c676aad169f9fc26bf8bae42f5976
```

### 组件与致谢

使用未修改的 [Mihomo v1.19.36](https://github.com/MetaCubeX/mihomo/releases/tag/v1.19.36) Linux ARM64 内核，按 GPL-3.0 分发。[对应版本上游源码](https://github.com/MetaCubeX/mihomo/tree/v1.19.36) · [上游源码归档](https://github.com/MetaCubeX/mihomo/archive/refs/tags/v1.19.36.zip) · [地理规则库及构建项目](https://github.com/MetaCubeX/meta-rules-dat)。第三方组件的许可及署名见安装包内的 LICENSE 与 NOTICE 文件。

This product includes GeoLite2 data created by MaxMind, available from [MaxMind](https://www.maxmind.com/).
