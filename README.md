# 趣穿透（QCT）隧道 · 自建 frpc 部署方案

把「趣穿透 v1.5.5」Windows 客户端的穿透能力拆出来，改用**官方 frp 客户端**在 Linux
（树莓派 / 玩客云 / H618 / x86 小主机 / Docker）上常驻运行。

> 结论先行：趣穿透的网络内核就是 **frp v0.64.0 客户端**（fatedier/frp）。
> 它只是在外层套了个 Wails/WebView2 外壳，把 frpc 配置加密存在本地。
> 配置解出来后，官方 `frpc` + 4 个字段就能连上它的中转服务器 —— 不需要 Windows 客户端、
> 不需要 WebView2、不需要保持客户端在线。

---

## 目录

- [原理](#原理)
- [快速开始](#快速开始)
- [脚本说明](#脚本说明)
- [API 参考](#api-参考)
- [部署方式](#部署方式)
- [目录结构](#目录结构)
- [常见问题](#常见问题)
- [免责声明](#免责声明)

---

## 原理

```
┌──────────────────────┐      HTTPS        ┌───────────────────────┐
│  Windows 客户端      │  ──────────────►  │  op.xiequ.cn          │
│  (Wails + WebView2)  │  act=getTunnel    │  /ApiCt.aspx          │
│  ─ 登录 / 管隧道     │  act=getPara      │  账号 / 隧道 / 流量    │
└─────────┬────────────┘                   └───────────────────────┘
          │ 登录后把 frpc 配置（AES-256-GCM 加密）
          ▼ 写到 %USERPROFILE%\.xqtraversal\config.en.json
┌──────────────────────┐      frp 协议     ┌───────────────────────┐
│  /opt/qct/frpc       │  ──────────────►  │  xq0.cn:7000          │
│  (官方 frpc v0.64.0) │   token 认证      │  frps 中转服务器       │
└─────────┬────────────┘                   └───────────┬───────────┘
          │ 本地转发                                    │ 公网入口
          ▼                                             ▼
   ┌──────────────┐                          ┌────────────────────┐
   │ 本机服务      │                          │ TARGET_DOMAIN.xq0.cn         │
   │ 127.0.0.1:5244│                          │ (你的二级域名)      │
   └──────────────┘                          └────────────────────┘
```

关键事实（逆向确认）：

| 项 | 值 |
|---|---|
| 中转服务器 | `xq0.cn:7000`（解析到 `139.224.11.43` / `47.100.110.74`） |
| 认证方式 | `token`，`auth.token = www.xiequ.cn_CT_AUTH_20251101`（**客户端内置常量，所有用户相同**） |
| 隧道识别 | 服务端按 `[[proxies]]` 的 `name = "[tid]隧道名"` + `customDomains` 认账号 |
| 配置文件落盘 | `%USERPROFILE%\.xqtraversal\config.en.json` |
| 加密算法 | AES-256-GCM，key = `SHA256("K8pL3mN9qR2sT6wX0zY1aB4cD7eF5gH8jI")`，文件 = `12字节nonce + 密文 + 16字节tag` |
| 账号 API | `https://op.xiequ.cn/ApiCt.aspx`，认证头 `Authorization: Bearer <api_token>` |
| `api_token` | 存在 WebView2 localStorage（leveldb），key = `api_token`，40 位 hex；**每次客户端重启都会刷新** |
| 设备指纹 | `device.id`（`C:\ProgramData\xqtraversal\device.id`）、注册表 `HKLM\Software\xqtraversal\DeviceId` |
| 账号体系 | 免费版 3G/月、2 条通道、10 并发 |

> ⚠️ `auth.token` 是**公共常量**，不是谁的账号凭证。真正的账号归属看 `name`（含 tid）和 `customDomains`。

---

## 快速开始

### 1. 在 Windows 上登录一次（拿你的 identity 参数）

1. 安装并登录「趣穿透 v1.5.5」客户端
2. 新建一条 **HTTP** 隧道（内网 IP `127.0.0.1`，端口填你要暴露的服务端口）
3. 设置二级域名前缀（例如 `myname`，3 位以上，小写字母/数字/`-`）

### 2. 生成配置

**方式 A：全自动（推荐，Windows 上跑）**

```powershell
python qct_auto.py --local-port 5244 -o frpc.toml
```

自动完成：读 leveldb 里的 `api_token` → 调 `getPara` / `getTunnel` →
打印你的 tid / 域名 / 流量 → 写出 `frpc.toml`（4 个字段已经是你的值）。

**方式 B：图形界面（双击点两下）**

```powershell
powershell -ExecutionPolicy Bypass -File qct_helper.ps1
```

点「① 查询我的隧道」→ 选隧道、填端口 → 点「② 生成 frpc.toml 到桌面」。

**方式 C：纯手动**

```powershell
# 取 token
$dir = "$env:APPDATA\qct_360_v1.5.5.exe\EBWebView\Default\Local Storage\leveldb"
$best = $null
foreach($f in Get-ChildItem $dir -File){
  $t = [Text.Encoding]::ASCII.GetString([IO.File]::ReadAllBytes($f.FullName))
  $m = [regex]::Match($t, 'api_token[^\x00]{0,16}?([0-9a-f]{40})')
  if($m.Success){ $best = $m.Groups[1].Value }
}
"token=$best"
```

```powershell
# 查参数
curl.exe -s -H "Authorization: Bearer $best" "https://op.xiequ.cn/ApiCt.aspx?act=getPara"
curl.exe -s -H "Authorization: Bearer $best" "https://op.xiequ.cn/ApiCt.aspx?act=getTunnel"
```

### 3. 装到目标机器上

```bash
# 目标机（Linux，以 /opt/qct 为例）
sudo mkdir -p /opt/qct
sudo cp frpc_linux_arm64 /opt/qct/frpc      # 按架构选，见下表
sudo chmod +x /opt/qct/frpc
sudo cp frpc.toml /opt/qct/frpc.toml
```

或直接用脚本一键：

```bash
sudo python3 qct_auto.py --install --local-port 5244
```

启动并验证：

```bash
journalctl -u qct-frpc -f
# 看到 login to server success / start proxy success 即成功
curl -s -o /dev/null -w "%{http_code}\n" http://你的前缀.xq0.cn/
```

---

## 脚本说明

| 文件 | 平台 | 作用 |
|---|---|---|
| `qct_auto.py` | 全平台（纯标准库） | **全自动**：读 token → 查 `getPara`/`getTunnel` → 打印信息 + 生成 `frpc.toml`；`--install` 可直接写 `/opt/qct` 并装 systemd |
| `qct_helper.ps1` | Windows | **图形界面**：点「查询」列出隧道、流量；点「生成」写 `frpc.toml` 到桌面 + 复制到剪贴板。支持粘贴 token |
| `qct_domain.py` | 全平台 | 改二级域名：`get` / `set <前缀>` / `token` |
| `qct_gen_config.py` | 全平台 | 手动指定 `--token --tid --name --domain --local-port` 生成配置 |

常用参数（`qct_auto.py`）：

```
--token <40位hex>       手动指定 api_token
--leveldb <目录>        指定 WebView2 leveldb 路径
--tunnel-index 0        账号下多条隧道时选第几条
--local-ip 127.0.0.1    覆盖 localIP
--local-port 5244       覆盖 localPort
--out / -o frpc.toml    输出路径
--install               Linux root：写 /opt/qct + systemd 并启动
```

> 脚本只读本机客户端数据，不做上传、不存凭证。`api_token` 只在查参数/改域名时用，
> frpc 常驻运行时不需要它。

---

## API 参考

所有接口：`https://op.xiequ.cn/ApiCt.aspx?act=<xxx>`，
头 `Authorization: Bearer <api_token>`，`Content-Type: application/json;charset=UTF-8`。

### `getPara` — 账号参数（GET）

```json
{
  "status": 0, "code": 200,
  "protocol": "TCP,UDP,HTTP,FILE SHARE",
  "remote_ip": "xq0.cn", "remote_port": 7000,
  "remote_token": "www.xiequ.cn_CT_AUTH_20251101",
  "end_time": "1798732800", "max_tunnel": 2,
  "prefix": "TARGET_PREFIX", "user_status": 1,
  "dayuse": 21550460, "balance": 3199066664, "idok": 1
}
```

### `getTunnel` — 隧道列表（GET/POST）

```json
{
  "status": 0, "code": 200,
  "tunnels": [{
    "name": "WEB HTTP(S)", "protocol": "HTTP",
    "local_ip": "192.168.x.10", "local_port": 5700,
    "username": "", "password": "",
    "remote_port": 80, "fw_status": 0, "run_status": 1,
    "tid": TID, "folder_path": ""
  }]
}
```

### `setDomain` — 改二级域名（POST）

```json
{"prefix": "myname"}   →   {"status":0,"code":200,"message":"设置成功"}
```

改完新域名即时生效，旧域名立刻 404；一个账号只保留一个二级域名。

### 其他

| act | 说明 |
|---|---|
| `getPreset` | 预设模板（RDP / SSH / Minecraft / NAS / MySQL...） |
| `getBanner` | 首页横幅（含 `ct_token=` 的续费链接） |
| `getHelp` / `getSupport` / `getPayUrl` | 帮助 / 客服 / 支付链接 |

### 错误码

| code | message | 含义 |
|---|---|---|
| 200 | — | 成功 |
| 505 | 未知的操作类型 | `act` 拼错 |
| 502 | 缺少必要的参数 | 缺字段（如 `setDomain` 没给 `prefix`） |
| 504 | 无效的token | `api_token` 过期（客户端重启就换） |
| 501 | UUID验证失败 | 只在 `act=login` 出现，本方案不走登录，不影响 |

---

## 部署方式

### 架构 / 二进制对照

| 架构 | 用哪个 |
|---|---|
| x86_64 / amd64 | `frpc` |
| arm64 / aarch64 | `frpc_linux_arm64`（H618 / 树莓派 4/5 等） |
| armv7 | `frpc_linux_armv7`（玩客云 / 树莓派 3 等） |
| Windows | 官方 release `frp_0.64.0_windows_amd64.zip` |

frpc 为 **frp v0.64.0**（Apache-2.0，来自 `fatedier/frp`），静态编译、无依赖。
下载慢可用镜像：
`https://gh-proxy.com/https://github.com/fatedier/frp/releases/download/v0.64.0/frp_0.64.0_linux_arm64.tar.gz`

### 方式一：systemd（推荐，最省资源）

```bash
sudo tee /etc/systemd/system/qct-frpc.service >/dev/null <<'EOF'
[Unit]
Description=QCT frp tunnel
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
WorkingDirectory=/opt/qct
ExecStart=/opt/qct/frpc -c /opt/qct/frpc.toml
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload && sudo systemctl enable --now qct-frpc
```

### 方式二：Docker

```bash
docker build -f Dockerfile.h618 -t qct-tunnel:arm64 .   # 或 Dockerfile.armv7
docker run -d --name qct-tunnel --restart unless-stopped --network host qct-tunnel:arm64
```

`--network host` 时配置里 `localIP = "127.0.0.1"` 就是宿主机。
镜像基于 `alpine:3.20`（官方有 arm/v7 和 arm64 层）。

### 方式三：安装脚本

```bash
sudo ./install-h618.sh     # H618 / arm64
sudo ./install-hinas.sh    # 玩客云 / armv7
```

（脚本会复制 `/opt/qct/frpc`、`frpc.toml`、创建 systemd、启动并自动 `curl` 验证）

### 实测环境

| 机器 | 系统 | 结果 |
|---|---|---|
| H618（aarch64, 3.8G RAM） | Armbian 26.11 / Debian trixie | ✅ ran 1.4MB binary, 2.6MB RSS, `http://TARGET_DOMAIN.xq0.cn/` → 200 |
| 玩客云（armv7l, 1G/8G） | 海纳思 Ubuntu 20.04 | 二进制已编译，未启用 |
| Windows（x64） | — | frpc 客户端连 `xq0.cn:7000` 登录成功、`start proxy success` |

---

## 目录结构

```
qct-docker/
├── README.md                 # 本文件
├── REPORT.md                 # 详细部署报告（逆向结论、运维手册、踩坑）
├── 分享给别人说明.md          # 给别人的落地说明（v2）
├── 分享包/                    # 可直接打包发送给别人的子集
│   ├── 分享给别人说明.md
│   ├── qct_auto.py
│   ├── qct_helper.ps1
│   ├── qct_gen_config.py
│   ├── qct_domain.py
│   └── bin/{frpc_linux_amd64,frpc_linux_arm64,frpc_linux_armv7}
├── qct-share-pack.zip        # 以上内容的压缩包（17.5MB）
├── qct_auto.py               # 全自动脚本
├── qct_helper.ps1            # Windows GUI
├── qct_domain.py             # 改域名工具
├── qct_gen_config.py         # 参数化配置生成
├── frpc                      # linux-amd64 frpc v0.64.0
├── frpc_linux_arm64          # linux-arm64
├── frpc_linux_armv7          # linux-armv7
├── frpc.toml / frpc-h618.toml / frpc-hinas.toml
├── install-h618.sh / install-hinas.sh
├── Dockerfile / Dockerfile.armv7 / Dockerfile.h618 / Dockerfile.hinas
├── docker-compose*.yml
├── qct-h618-arm64.tar.gz / qct-hinas-armv7.tar.gz
├── .env
└── README-玩客云.md
```

---

## 常见问题

**Q：为什么不能直接跑原 Windows 客户端？**
A：PE32+ x64、依赖 WebView2 和 Win32 API；Linux 容器跑不了，Windows 容器也不支持 WebView2。
所以走「拆协议 + 官方 frpc」这条路。

**Q：`proxy ... already exists` 是什么？**
A：同一个隧道名（`[TID]WEB HTTP(S)`）同一时间只能有一个客户端连。停掉别的客户端，
或在账号里新建一条隧道换 tid/域名。

**Q：域名 404？**
A：看 `journalctl -u qct-frpc` 有没有 `start proxy success`；确认 `customDomains` 与
`getPara.prefix` 一致；`getTunnel` 里 `run_status` 应为 1。

**Q：`504 无效的token`？**
A：token 随客户端重启刷新，重新登录客户端再取一次。

**Q：能两个人共用一个账号吗？**
A：不建议 —— 一个账号只有一个二级域名，同一隧道名同一时间只能一个客户端，会互踢。
各自注册各自用（免费 3G/月、2 通道）。

**Q：配置文件的加密算法？**
A：AES-256-GCM。`key = SHA256("K8pL3mN9qR2sT6wX0zY1aB4cD7eF5gH8jI")`，文件 =
`12 字节 nonce` + `密文` + `16 字节 tag`。解密脚本见 `tools/decrypt_cfg.js`。

**Q：我拿到的是不是能直接连官方服务端？**
A：是。`auth.token` 是内置常量，服务端接受这个 token 登录；账号与流量归属按隧道名/域名算。

---

## 免责声明

- 本项目只做协议分析与**自用**部署，不提供破解、绕过付费或共享账号的能力。
- `auth.token`、`serverAddr` 等常量均来自公开安装包的静态分析，属于原厂客户端自带信息。
- 请自有账号使用，遵守原服务条款；产生的流量、封禁等后果自负。
- 内嵌的 `frpc` 二进制来自 [fatedier/frp](https://github.com/fatedier/frp)（Apache-2.0），
  本项目脚本为独立编写。

---

*最后更新：2026-12-24*
