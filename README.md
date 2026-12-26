# PS5 Payloads Mirror

基于 [itsPLK/ps5-payloads-mirror](https://github.com/itsPLK/ps5-payloads-mirror) 改进，每小时检查并同步上游发布的 PS5 payload。

## 自动更新

本仓库由 Cloudflare 在每小时第 7 分钟触发 GitHub Actions，GitHub 原生第 17 分钟定时任务保留作为备用，也可从 Actions 手动运行。下载、SHA-256 校验和上传成功后才更新目录；无变化时跳过下载。每个项目仅保留目录指向的当前版本。完整同步和目录提交成功后，核验全部当前文件，再清理本仓库自动上传的旧 ELF/BIN 文件。同版本替换文件使用带摘要的新文件名，旧文件在新文件发布成功后清理。同步或提交失败时跳过清理，保留原目录记录和文件；手工上传及未知项目的文件保留，运行报告列出原因与清理结果。

默认跟踪稳定版；ShadowMountPlus 和 kstuff-lite-drakmor 也跟踪预发布版。可在 `payloads.json` 为其他项目设置 `include_prereleases: true`。`SHA256SUMS` 列出当前文件的校验值。

Cloudflare 通过仅安装到本仓库的 GitHub App 自动签发短期令牌；配置与复现步骤见 [scheduler/README.md](scheduler/README.md)。2026-10-12 18:07（北京时间）的正式小时任务已自然触发并完成，检查 26 个来源，失败 0 个：[运行记录](https://github.com/yanlong1989/ps5-payloads-mirror/actions/runs/38234349086)。GitHub 原生定时可能延迟或漏跑。成功完整检查后，每 28 天刷新健康记录，以保持仓库活动。

## 使用与验证

Fork 后先在 Actions 启用工作流，再运行 **Hourly Payloads Mirror**。同步作业使用仓库自带的 `GITHUB_TOKEN`，无需另存个人令牌。外部 Cloudflare 调度需要按 `scheduler/README.md` 单独部署。

```bash
# 检查上游版本；不发布、不修改正式目录
python update_payloads.py --dry-run

# 下载并校验到 payloads/，拟定目录写入 reports/staged-payloads.json
python update_payloads.py --download-only

# 核验当前目录和 Release，列出旧文件；不删除、不修改发布说明
python update_payloads.py --plan-prune

# 在目录提交成功后清理旧文件；需要 contents:write 权限
python update_payloads.py --prune

# 启动真实命令及本地 HTTP 服务，生成 reports/e2e-report.json
python tests/e2e_mirror.py

# 注册新来源；下一次云端同步验证并发布
python add_payload.py --source https://github.com/OWNER/REPO --name NAME --asset-pattern '.*\.elf$'
```

支持 GitHub 和 Gitea Releases、明确的文件匹配规则和 ZIP 内文件选择。运行报告可从 Actions 的 artifacts 下载。

## Available Payloads

<!-- PAYLOADS_START -->
| Payload | Version | Description | Last Updated | Source | Download |
| --- | --- | --- | --- | --- | --- |
| **zftpd** | `v1.9.0-beta` | Zero-copy FTP/HTTP Server | `2026-12-26` | [Source](https://github.com/seregonwar/zftpd/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/zftpd_v1.9.0-beta.elf) |
| **ps5upload** | `v14.0.10` | Fast, reliable transfers from your computer to your PS5 (requires PC app) | `2026-12-26` | [Source](https://github.com/phantomptr/ps5upload/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/ps5upload_v14.0.10.elf) |
| **PSWloader** | `v1.4.22` | Boots a custom UEFI to run Windows 11 natively on PS5 | `2026-12-26` | [Source](https://github.com/mr-Native/PSWloader/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/PSWloader_v1.4.22.elf) |
| **WelcomeHubActivator** | `v1.4.0` | A PS5 ELF payload that enables the Welcome Hub. | `2026-12-26` | [Source](https://github.com/ghost1372/WelcomeHubActivator/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/WelcomeHubActivator_v1.4.0.elf) |
| **PrefBar** | `v0.4.2` | On-screen performance overlay: FPS, CPU/GPU, temperatures, fan, memory | `2026-12-26` | [Source](https://github.com/X1NONs/PrefBar/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/PrefBar_v0.4.2.elf) |
| **BFpilot** | `v0.5.2` | Lightweight PS5 file manager, browser based | `2026-12-26` | [Source](https://github.com/ItsBlurf/BFpilot/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/BFpilot_v0.5.2.elf) |
| **garlic-savemgr** | `v2.0.8-sdk-src` | PS5 save decrypt/encrypt/browse with embedded web UI. | `2026-12-25` | [Source](https://github.com/earthonion/garlic-savemgr/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/garlic-savemgr_v2.0.8-sdk-src.elf) |
| **kraken-mount** | `v0.6.3` | Mounts PS5 game dumps from PKG, folders, and compressed images. | `2026-12-25` | [Source](https://github.com/quer3q/kraken-mount/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/kraken-mount_v0.6.3.elf) |
| **ps5debug-NG** | `1.3.4` | PS5 debugger payload - userland TCP wire-protocol server hosted inside SceShellCore. | `2026-12-25` | [Source](https://github.com/Pharaoh2k/ps5debug-NG/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/ps5debug-NG_1.3.4.elf) |
| **nanoDNS** | `0.4a` | Local DNS proxy server | `2026-12-24` | [Source](https://github.com/drakmor/nanoDNS/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/nanoDNS_0.4a.elf) |
| **ps5-dump-forge** | `v0.7.2` | A toolkit for working with PS5 game dumps | `2026-12-23` | [Source](https://github.com/quer3q/ps5-dump-forge/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/ps5-dump-forge_v0.7.2.elf) |
| **ShadowMountPlus** | `1.7beta14a` | A fully automated, background 'Auto-Mounter' payload for Jailbroken PlayStation 5 consoles. | `2026-12-23` | [Source](https://github.com/drakmor/ShadowMountPlus/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/ShadowMountPlus_1.7beta14a.elf) |
| **ps5-web-file-manager** | `v1.18` | A file manager for PS5 with a web UI | `2026-12-22` | [Source](https://github.com/owendswang/ps5-web-file-manager/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/ps5-web-file-manager_v1.18.elf) |
| **ftpsrv-drakmor** | `1.16.1-ng` | drakmor's fork of ftpsrv | `2026-12-22` | [Source](https://github.com/drakmor/ftpsrv/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/ftpsrv-drakmor_1.16.1-ng.elf) |
| **onionHEN** | `v1.0.0-beta10` | A homebrew enabler and Toolbox for jailbroken PS5 consoles, built on etaHEN | `2026-12-21` | [Source](https://github.com/aydencharles/onionHEN/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/onionHEN_v1.0.0-beta10.elf) |
| **kstuff-ng** | `v1.05` | Next-generation kstuff with FPKG support (FW 1.00-13.60) | `2026-12-16` | [Source](https://github.com/EchoStretch/kstuff-ng/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/kstuff-ng_v1.05.elf) |
| **ftpsrv** | `v0.23` | A simple FTP server that accepts connections on port 2121 | `2026-12-16` | [Source](https://github.com/ps5-payload-dev/ftpsrv/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/ftpsrv_v0.23.elf) |
| **ps5-exporter** | `v0.3.2` | Prometheus exporter for a jailbroken PS5 | `2026-12-09` | [Source](https://github.com/Marice/ps5-exporter/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/ps5-exporter_v0.3.2.elf) |
| **NeoEnabler** | `v0.8.0` | Allows PS4 games with no PS4 Support to receive patches via illusionyy's ps-patch-system that can unlock higher resolutions | `2026-12-08` | [Source](https://github.com/gasb07/NeoEnabler/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/NeoEnabler_v0.8.0.elf) |
| **ps-patch-system** | `48007192576` | App patching system | `2026-12-08` | [Source](https://github.com/illusionyy/ps-patch-system/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/ps-patch-system_48007192576.elf) |
| **WebKit-Autoloader-Installer** | `v0.9.0` | Installs WebKit Autoloader on homescreen (FW 7.00-13.60) | `2026-12-07` | [Source](https://github.com/itsPLK/ps5-webkit-autoloader/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/WebKit-Autoloader-Installer_v0.9.0.elf) |
| **pldmgr** | `v0.6.6` | A modern, web-based dashboard to easily manage, import, and automatically load payloads on your PS5. | `2026-12-05` | [Source](https://github.com/itsPLK/pldmgr/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/pldmgr_v0.6.6.elf) |
| **ps5-disk-space-analyzer** | `v1.6.2` | Storage usage by folder, game and file; delete, move, export report | `2026-12-04` | [Source](https://github.com/igorwojda/ps5-disk-space-analyzer/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/ps5-disk-space-analyzer_v1.6.2.elf) |
| **PS5Save** | `v4` | USB save backup utility for jailbroken PS5’s | `2026-11-29` | [Source](https://github.com/heni0xyz/PS5Save/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/PS5Save_v4.elf) |
| **elfldr** | `v0.28` | An ELF loader for jailbroken PS5s that accepts payloads on port 9021 | `2026-11-19` | [Source](https://github.com/ps5-payload-dev/elfldr/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/elfldr_v0.28.elf) |
| **orbit-play-ps5** | `v0.8.1` | Remote Play helper for jailbroken PS5s (requires PC app) | `2026-11-14` | [Source](https://github.com/saawant12/orbit-play-ps5/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/orbit-play-ps5_v0.8.1.elf) |
| **ps4mount** | `v0.8.0` | Play PS4 fake PKGs on a jailbroken PS5 straight from a USB drive, without installing them. | `2026-11-13` | [Source](https://github.com/gasb07/ps4mount/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/ps4mount_v0.8.0.elf) |
| **LiveShell** | `v1.7.0` | Animated backgrounds for PS5 home screen. | `2026-11-10` | [Source](https://github.com/ZiZc3/LiveShell/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/LiveShell_v1.7.0_c16ddbdf5e84.elf) |
| **ps5-web-browser-fullscreen** | `v0.1b` | Make PS5 web browser opens in fullscreen mode | `2026-11-10` | [Source](https://github.com/owendswang/ps5-web-browser-fullscreen/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/ps5-web-browser-fullscreen_v0.1b.elf) |
| **CheatRunner** | `v0.18.1` | Web-based game cheat trainer | `2026-11-03` | [Source](https://github.com/notmaj0r/CheatRunner/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/CheatRunner_v0.18.1.elf) |
| **ps5-smbd** | `v0.3.0` | SMB (Windows file sharing) server for /data and /mnt; login ps5/ps5 | `2026-10-31` | [Source](https://github.com/Marice/ps5-smbd/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/ps5-smbd_v0.3.0.elf) |
| **ps5-homeassistant** | `v0.3.0` | Makes your PS5 a Home Assistant device over MQTT: sensors, notifications, controls | `2026-10-23` | [Source](https://github.com/Marice/ps5-homeassistant/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/ps5-homeassistant_v0.3.0.elf) |
| **PKG-Manager** | `v1.5.1` | Browse and install PKGs from USB, disc, or SMB shares directly on your PS5 | `2026-10-10` | [Source](https://github.com/itsPLK/ps5-pkg-manager/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/PKG-Manager_v1.5.1.elf) |
| **ps5-app-dumper** | `v2.10` | A small utility to dump PS5 application files from the console's pfsmnt to a connected USB storage device. | `2026-10-03` | [Source](https://github.com/EchoStretch/ps5-app-dumper/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/ps5-app-dumper_v2.10.elf) |
| **kstuff-lite** | `v1.11` | Lite version of kstuff | `2026-09-20` | [Source](https://github.com/EchoStretch/kstuff-lite/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/kstuff-lite_v1.11.elf) |
| **ps5-linux-loader** | `v2.5` | Linux payload implementing HV exploits to run a custom bootloader | `2026-09-05` | [Source](https://github.com/ps5-linux/ps5-linux-loader/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/ps5-linux-loader_v2.5.elf) |
| **ps5-date-time-sync** | `v1.0.0` | Automatically restores the system date and time using public NTP servers | `2026-08-24` | [Source](https://github.com/kerrdec97/ps5-date-time-sync/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/ps5-date-time-sync_v1.0.0.elf) |
| **websrv** | `v0.34` | A simple web server that accepts connections on port 8080 | `2026-08-02` | [Source](https://github.com/ps5-payload-dev/websrv/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/websrv_v0.34.elf) |
| **shsrv** | `v0.20` | A simple telnet-like shell server for jailbroken PS5s that accepts connections on port 2323 | `2026-08-02` | [Source](https://github.com/ps5-payload-dev/shsrv/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/shsrv_v0.20.elf) |
| **klogsrv** | `v0.9` | A simple socket server that redirects /dev/klog to sockets connected on port 3232 | `2026-08-02` | [Source](https://github.com/ps5-payload-dev/klogsrv/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/klogsrv_v0.9.elf) |
| **kstuff-lite-drakmor** | `1.2-dr-test2` | Drakmor's kstuff-lite variant (includes test builds) | `2026-06-11` | [Source](https://github.com/drakmor/kstuff-lite/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/kstuff-lite-drakmor_1.2-dr-test2.elf) |
| **Lapy-JB-Daemon** | `v1.2` | Standalone homebrew jailbreak daemon for PS5. Mimics etaHEN's jailbreak-on-demand API. | `2026-06-01` | [Source](https://github.com/itsPLK/PS5-Lapy-JB-Daemon/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/Lapy-JB-Daemon_v1.2.elf) |
| **BackPork** | `0.1` | Lets you sideload system libraries into PS5 games | `2026-04-30` | [Source](https://github.com/BestPig/BackPork/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/BackPork_0.1.elf) |
| **etaHEN** | `2.5B` | AIO HEN payload | `2025-12-25` | [Source](https://github.com/etaHEN/etaHEN/releases) | [Download](https://github.com/yanlong1989/ps5-payloads-mirror/releases/download/payloads-mirror/etaHEN_2.5B.bin) |
<!-- PAYLOADS_END -->

## Support & Suggestions

原始项目及 payload 作者保留各自的贡献与权利。新增来源或修复同步规则可通过本仓库 Pull requests 提交。
