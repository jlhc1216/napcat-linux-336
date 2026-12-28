<p align="center"><img src="assets/hero-ultra.gif" alt="NapCat Linux QQ · 动态主视觉" width="100%"></p>

<div align="center">

### [✦ 进入动态门户](https://jlhc1216.github.io/napcat-linux-336/)

**动画主视觉 · 粒子背景 · 滚动入场 · 悬浮联动 · 搜索筛选 · 版本弹窗 · 深浅主题**

</div>

# NapCat 4.18.42 × Linux QQ 3.2.36-55539 整合包（x64）

NapCat 4.18.42 是官方最后一个版本，只认到 Linux QQ `3.2.34-53644`。这里把它推到 **Linux QQ 3.2.36-55539（x64）**，并已在真实账号上跑通登录、收消息、发消息和 OneBot 接口。

> 没有改任何业务逻辑，只补了两行兼容数据。非官方补丁，自用分享；QQ 升级后偏移会失效。

## Release 资产

| 文件 | 说明 |
| --- | --- |
| `NapCat_4.18.42_LinuxQQ_3.2.36_x64.zip` | 整合包（216 MB）：已打补丁的 NapCat Shell + 腾讯官方 Linux QQ `3.2.36-55539` deb 原版 + 安装说明 + SHA256 |

解压后目录：

```
NapCat_4.18.42_LinuxQQ_3.2.36_x64/
├── napcat-shell/                     # NapCat 4.18.42 Shell（napcat.mjs 已打补丁）
├── linuxqq_3.2.36-55539_amd64.deb    # 官方 QQ 安装包原版，未修改
├── 安装说明.txt
└── SHA256.txt
```

## 仓库内文件

| 文件 | 说明 |
| --- | --- |
| `napcat.mjs` | 打好补丁的 Shell 主文件（send `6FC9520` / recv `3ACA840`） |
| `安装说明.md` | 改动内容、用法与验证 |
| `测试记录.md` | 实测过程、踩坑与结果 |
| `SHA256.txt` | `napcat.mjs` 校验值 |

## 改了什么

只动 `napcat.mjs` 里的两张表：

| 表 | 新增内容 |
| --- | --- |
| napi2native 偏移表 | `"3.2.36-55539-x64": { send: "6FC9520", recv: "3ACA840" }` |
| appid/qua 表 | `"3.2.36-55539": { appid: 537391511, qua: "V1_LNX_NQ_3.2.36_55539_GW_B" }` |

注意 send 是 `6FC9520`，不是 `6FC9540`——后者是前者的内部代码块（入口 +0x20），钩上去登录后必崩（退出码 256，PC 落在 `0x6FC9540+0xa` → `napi_typeof`）。

## 用法

1. 下载 Release 的整合包并解压
2. 安装里面的 Linux QQ deb
3. 按 `安装说明.txt` 把 `napcat-shell/loadNapCat.js` 挂进 QQ，然后启动

## 验证结果

- Ubuntu 云主机 + Xvfb 无头，客户端正常启动，NapCat 正常加载
- 扫码登录成功，Hook 初始化成功，无 Worker 256 崩溃
- 群消息接收正常；OneBot `send_private_msg` 返回 `message_id`，发送链路通
- `get_login_info` / `get_status` 正常，`online: true`

## 已知限制

- 仅 x64，arm64 未适配
- 启动日志会出现 `NativePacketClient: 未找到对应版本的偏移数据: 3.2.36-55539-x64`，这是 MoeHoo（packet.json）通道的提示，官方 Linux 版同样存在，不影响主流程
- QQ 强制升级后补丁失效

## 动态门户与文档地图

| 入口 | 用途 |
| --- | --- |
| [✨ 动态门户](https://jlhc1216.github.io/napcat-linux-336/) | 动画主视觉、兼容架构、下载与测试证据 |
| [下载与校验](./下载与校验.md) | 整合包内容、SHA256 与解压结构 |
| [补丁原理](./guides/补丁原理.md) | 两行兼容数据与真实函数入口 |
| [故障排查](./guides/故障排查.md) | 登录、HOME、Hook、OneBot 与版本问题 |
| [变更与维护](./meta/维护说明.md) | 后续 QQ 升级时的记录与回退 |

> 本项目基于 NapCat 与腾讯 Linux QQ 做个人兼容研究，不代表 NapCat 或腾讯官方发布。相关权利归原作者与公司所有。
