<p align="center"><img src="assets/hero.gif" alt="NapCat Linux QQ" width="100%"></p>

<div align="center">

### [✦ 进入动态门户](https://jlhc1216.github.io/napcat-linux-336/)

**动画背景 · 滚动入场 · 悬浮联动 · 搜索筛选 · 版本弹窗 · 深浅主题**

</div>

<h1 align="center">NapCat 4.18.42 × Linux QQ 3.2.36-55539</h1>
<p align="center"><strong>只补两行兼容数据，让官方最后一版 NapCat 走到更新的 Linux QQ。</strong></p>

<p align="center">
[✨ 动态门户](https://jlhc1216.github.io/napcat-linux-336/) · [整合包下载](下载与校验.md) · [安装部署](安装说明.md) · [补丁原理](guides/补丁原理.md) · [测试记录](测试记录.md) · [故障排查](guides/故障排查.md)
</p>

> [!WARNING]
> **非官方补丁，仅 Linux x64。**没有修改业务逻辑；QQ 再升级后偏移可能失效。生产环境先备份，不要直接覆盖唯一可用实例。

## 下载整合包

| 内容 | 文件 / 状态 |
| --- | --- |
| 整合包 | [NapCat_4.18.42_LinuxQQ_3.2.36_x64.zip](https://github.com/jlhc1216/napcat-linux-336/releases/download/v0.1/NapCat_4.18.42_LinuxQQ_3.2.36_x64.zip) |
| 大小 | 215.1 MB（225,529,693 字节） |
| SHA256 | `b2ee8776b688f5e24b757afa8b2008c064778781b75b33b9ac004caabf71d626` |
| Release | [v0.1](https://github.com/jlhc1216/napcat-linux-336/releases/tag/v0.1) |
| 下一步 | [动态门户](https://jlhc1216.github.io/napcat-linux-336/) · [下载与校验](./下载与校验.md) → [安装部署](./安装说明.md) |


## 这个仓库解决什么

NapCat 4.18.42 官方支持到 Linux QQ `3.2.34-53644`。本仓库把兼容信息扩展到 **3.2.36-55539 x64**，并已在 Ubuntu 云主机 + Xvfb 环境验证启动、扫码登录、收发消息与 OneBot HTTP。

| 验证项 | 结果 |
| --- | --- |
| 客户端与 NapCat 加载 | 正常；Napi2NativeLoader 加载成功 |
| 原生 Hook | send `6FC9520` / recv `3ACA840`，返回 true |
| 扫码登录 | 成功；无 Worker 256 崩溃 |
| 消息收发 | 群消息接收正常；私聊发送返回 message_id |
| OneBot 状态 | `get_login_info` / `get_status` 正常，online: true |


## 两行补丁

| 表 | 新增内容 |
| --- | --- |
| napi2native 偏移表 | `"3.2.36-55539-x64": { send: "6FC9520", recv: "3ACA840" }` |
| appid / qua 表 | `"3.2.36-55539": { appid: 537391511, qua: "V1_LNX_NQ_3.2.36_55539_GW_B" }` |


> [!IMPORTANT]
> send 必须是 **`6FC9520`**，不是 `6FC9540`。后者是入口内部 +0x20 的代码块，不是函数入口；直接使用会在登录后触发 Worker 256。详见[补丁原理](./guides/补丁原理.md)。

## 文档地图

| 页面 | 用途 |
| --- | --- |
| [下载与校验](./下载与校验.md) | 整合包内容、SHA256 与解压结构 |
| [安装说明](./安装说明.md) | 安装 QQ、覆盖文件、启动与已知限制 |
| [补丁原理](./guides/补丁原理.md) | 为什么是两行、为什么地址不能错 |
| [测试记录](./测试记录.md) | 真实环境、通过项目、踩坑与未验证边界 |
| [故障排查](./guides/故障排查.md) | 登录、HOME、Hook、OneBot 与版本问题 |
| [变更与维护](./meta/维护说明.md) | 后续 QQ 升级时如何记录与回退 |


## 仓库文件

| 文件 | 职责 |
| --- | --- |
| `napcat.mjs` | 已补入两张表的 Shell 主文件 |
| `napcat-3.2.36-x64-patch.zip` | 仓库正文中的补丁附件 |
| `安装说明.md` | 部署步骤与版本边界 |
| `测试记录.md` | 2026-12-13 实测记录 |
| `SHA256.txt` | 仓库内 `napcat.mjs` 的校验值 |


> 本项目基于 NapCat 与腾讯 Linux QQ 做个人兼容研究，不代表 NapCat 或腾讯官方发布。相关权利归原作者与公司所有。
