# NapCat × Linux QQ 3.2.36-55539 补丁（x64）

NapCat 4.18.42 是官方最后一个版本，只认到 Linux QQ `3.2.34-53644`。本仓库提供一份两行兼容数据，把支持范围推到 **Linux QQ 3.2.36-55539（x64）**，并已在真实账号上跑通登录、收消息、发消息和 OneBot 接口。

> 没有改任何业务逻辑，只补了版本识别和函数偏移两类数据。非官方补丁，自用分享。QQ 客户端升级后偏移会失效；使用风险自负。

## 文件

| 文件 | 说明 |
| --- | --- |
| `linuxqq_3.2.36-55539_amd64.deb` | 官方 Linux QQ 安装包原版（未修改），Release 直接下载 |
| `napcat-3.2.36-x64-patch.zip` | 补丁包：改好的 `napcat.mjs` + 安装说明 + SHA256 |
| `napcat.mjs` | 打好补丁的 NapCat Shell 主文件（send `6FC9520` / recv `3ACA840`） |
| `安装说明.md` | 改动内容与用法 |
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

1. 安装官方 Linux QQ `3.2.36-55539`：直接用 Release 里的 `linuxqq_3.2.36-55539_amd64.deb`（原版未改，SHA256 `1fe79bc980a022f9d0770fd89320773f709dbb796bb10abd3b3dd70ccc2453bd`），或从官方 CDN 下载
2. 用本仓库的 `napcat.mjs` 覆盖 NapCat Shell 里的同名文件
3. 照原方式启动

## 验证结果

- Ubuntu 云主机 + Xvfb 无头，客户端正常启动，NapCat 正常加载
- 扫码登录成功，Hook 初始化成功，无 Worker 256 崩溃
- 群消息接收正常；OneBot `send_private_msg` 返回 `message_id`，发送链路通
- `get_login_info` / `get_status` 正常，`online: true`

## 已知限制

- 仅 x64，arm64 未适配
- 启动日志会出现 `NativePacketClient: 未找到对应版本的偏移数据: 3.2.36-55539-x64`，这是 MoeHoo（packet.json）通道的提示，官方 Linux 版同样存在，不影响主流程
- QQ 强制升级后补丁失效
