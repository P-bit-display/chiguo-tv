# 更新记录

## 2026-12-12 (二) · 红蓝军对抗审计、老人零弹窗全链路加固与 390MB 内存释放

- **老人零弹窗全链路加固（防升级弹窗与误触安装）**：
  - 固化并补全 `deploy.sh` 系统弹窗/静默更新停用名单：新增 `com.mitv.codec.update`、`com.xiaomi.tvqs`、`com.xiaomi.mitv.tvpush.tvpushservice`、`com.xiaomi.mitv.appstore`、`com.xiaomi.mitv.tvmanager`、`com.mitv.alarmcenter`、`com.xiaomi.mitv.calendar`、`com.mitv.screensaver`、`com.xiaomi.mibox.lockscreen`。
  - 全生态影音应用统一剥夺 `POST_NOTIFICATION`、`SYSTEM_ALERT_WINDOW` 与 `REQUEST_INSTALL_PACKAGES` 权限（彻底阻断老人误点升级弹出安装器死循环；维护者通过 `adb install -r` 静默升级不受影响）。
  - **SmartTube** 应用内关闭「通知更新（禁用）」防止启动弹出 Modal 更新框。
- **架构级内存瘦身（释放 ~390MB RAM）与 VPN 弹窗根除**：
  - 实测电视端 FlClash 常驻占用近 `292MB` RAM 且冷重启易弹系统 VPN 授权确认框；现推荐（并实测验证）通过 **SmartTube 内置 HTTP 代理直连局域网 NAS/旁路由代理**，彻底停用电视端 FlClash，同时优化 `tools/clash_template_androidtv.yaml`（`log-level: error`、`geodata-loader: memconservative`、`interval: 1800`）。
- **超大相册稳定性与 MStar CMA 防黑屏治理**：
  - 实测 **Immich TV `v8.0.0`** 全新 Bento 首页在 20 万+ 照片库下会因并发解析超大 JSON 触发低配电视 ANR，超大照片库推荐锁定 **`Immich TV v7.0.0`**（实测 5 秒内秒开且无内置自动更新弹窗）。
  - 针对 MStar `m7642` Android 9 连续运行 ~10 天易出现 `media.codec` CMA 内存池死锁黑屏问题，收敛非核心影音 App 后台驻留（`RUN_IN_BACKGROUND=ignore`、`max_cached_processes=4`），并建议配合智能插座每周定时冷重启兜底。
- **EPG 国内高速压缩源升级**：
  - 将直播源 EPG 升级为国内免代理直连 `0.5s` 的 `.xml.gz` 压缩源，避免未压缩大 XML 触发低内存解析超时或 DNS 污染。

## 2026-12-12 · 核心生态全面焕新（MyTV 3.0 正式版 / Immich TV 8.0 / Aerial TV v2.28）与直连 EPG 修复

- **全套核心应用升级至 2026 年 12 月最新稳定版**：
  - **Aerial TV `v2.21` → `v2.28`**：修复小米电视连接手柄触发系统重启（#1882）、修复取消静音后控制中心仍显示静音（#1530）、修复连按返回键屏保反复开关（#1618）及 HDMI-CEC 切源被拉回（#1960）。
  - **MyTV `V2.2.0.219` → `V3.0.0.252`（3.0 正式稳定版）**：FFmpeg 升级至 9.0、更新 Media3 隧道解码与断流重连、网页面板新增备份管理，保留并复核老人 99 频道单列表直通与防误触按键配置。
  - **Immich TV `v7.0.0` → `v8.0.0`**：全新 Bento 大屏界面架构重构、新增收藏照片屏保、相册支持按收藏筛选、修复文件夹滚动闪退（#329）。
  - **Jellyfin TV `v0.20.1` → `v0.20.2`**：修复 5 处字幕交付、远程播放与 Live TV 崩溃。
  - **Nova Video Player `v6.6.6` → `v6.6.12`**、**FongMi `v5.9.0` → `v5.9.3`**、**newBV `v1.2.2` → `v1.2.3`**。
- **直播源与 EPG 节目单巡检**：
  - 99 频道 195 条江苏移动直连线路实测 **100% 存活（195/195 HTTP 200）**。
  - 排查发现原 `live.fanmingming.cn/e.xml` 节目单国内直连 SSL 握手超时，已切换为实测直连秒开的 `https://epg.112114.xyz/pp.xml`。
- **长期稳定性验证**：
  - 停用小米云控（`com.mitv.cloudcontrol`）两周实测验证：`0.5x` 动画倍率再未发生漂移，可用运存稳定在 ~780MB，CPU 空闲率 93%+，零应用闪退。

## 2026-11-29 · 全量组件升级、老人无障碍单一列表直播改造、第二轮深度瘦身与脚本重构

- **老人无障碍直播体验彻底重构（消除分类换台壁垒）**：
  - 将本地直播源（`suzhou_mobile.m3u` / `.txt`）逐条实测剔除失效 404 链接、广播及购物台，重构为 **单一扁平化分组（`全部频道`，99 个实测秒开高清台）** 并赋予连续台号（`1~18` 央视全套 → `19~28` 苏州与江苏本地台 → `29~99` 全国主流卫视）。
  - 配合 MyTV 极简模式配置：开启「显示全部频道」「台号显示」「跨分组循环换台」，关闭多级左侧源栏、缩略图双解码预览及 `iptvHybridMode` 慢速 WebView 回退，并将长按上下键同样绑定为换台，彻底根治长辈被困在单一分类或误触进入技术设置页的问题。
- **核心应用全量升级与代际演进**：
  - **Aerial TV** 升级至 **v2.21**（引入 `MiTV-MFTP0` 待机唤醒修复、后台更新不抢焦点、开启「锁定主屏幕」防止家人长按误隐藏图标，并绑定 `HomeGuardService` + `RevivalListener` 双重保活）。
  - **Jellyfin TV** 升级至 **v0.20.1**（重构设置界面、海报异步加载移出主线程、修复首选字幕与杜比/DTS 本地解码预检）。
  - **SmartTube** 升级至 **32.80s**、**FlClash** 升级至 **v0.9.5**、**Immich TV** 升级至 **v7.0.0**。
  - 新增/引入新一代开源生态：**Nova Video Player v6.6.6**（4K 原盘硬件硬解 + 蓝光 PGS/VobSub 图形字幕缩放）、**FongMi（蜂蜜影视 v5.9.0）**（Media3 新内核替代易闪退的老版 TVBox OSC）、**newBV v1.2.2**（支持 SponsorBlock 空降助手跳过恰饭广告与 B 站直播弹幕）。
- **第二轮精准内存瘦身、防云控与 AOT 编译**：
  - 安全停用小米云控（`com.mitv.cloudcontrol`，根治 `0.5x` 动画被云端重置）、PatchWall 负一屏推荐（`com.xiaomi.mitv.smartpanel`）、时尚画报及系统相册推送（`com.xiaomi.tv.gallery` / `com.mitv.gallery`）等残留后台，保留无线投屏、蓝牙与系统设置。
  - 全部核心影音应用升级后统一执行 `cmd package compile -m speed -f` 全量本地机器码预编译，消除低配四核芯片 JIT 掉帧。
- **开源仓库工程化对齐与隐私脱敏**：
  - 重构 `deploy.sh` 与 `skills/chiguo-tv/SKILL.md`，默认桌面安全闸门与保活逻辑全面对齐至 **Aerial TV (`app.orchard.tv`)**；通过 `tests/smoke.sh` 自动化检验。
  - 全库完成隐私脱敏审计并扩展 `.gitignore`，确保不包含任何个人内网 IP、私有域名、Wi-Fi 名称或密钥凭证。

## 2026-10-24 (下午) · 桌面重构升级 Aerial TV、深度净化去广告、网络分流突破与性能调优

- **桌面迁移至 Aerial TV**：升级至 Apple TV tvOS 风格的开源 Aerial TV（v1.41，`app.orchard.tv`）。支持毛玻璃 Dock 栏、Top Shelf 顶部预览与控制中心，内置 114 个 Apple TV 4K 航拍屏保，替代并卸载了原本冗余的独立 AerialViews 屏保。
- **第二阶段深度去广告与系统瘦身**：
  - 彻底卸载清理 18 项小米电视系统级广告、埋点统计、游戏大厅、弹窗推送与收费组件（`com.miui.analytics`, `com.miui.tv.analytics`, `com.xiaomi.statistic`, `com.xm.webcontent`, `com.xiaomi.mitv.tvpush.tvpushservice`, `com.mitv.screensaver`, `com.xiaomi.mibox.lockscreen`, `com.cmgame.gamehall.xmtv`, `com.xiaomi.gamecenter.sdk.service.mibox`, `com.tencent.start.tv`, `com.mitv.shoplugin`, `com.xiaomi.mitv.pay`, `com.xiaomi.mitv.payment`, `com.xiaomi.mitv.karaoke.service`, `com.xiaomi.eetv.exhibition`, `com.xiaomi.mitv.handbook`, `com.xiaomi.mitv.healthdiagnosis`, `com.lutongnet.nldmxXiaomiChildren`, `com.tvbc.mddtv`）。
  - 清理多余第三方应用（AerialViews 屏保、Aurora Store、AccessibilityManager）。
  - 释放可用磁盘空间至 15 GB，空闲运行内存恢复至 740 MB+。
- **系统性能提速调优**：
  - 全局动画缩放统一降至 0.5x，大幅消除芯片界面渲染粘滞感。
  - 对核心影音应用执行全量 AOT Speed 本地机器码编译（Aerial TV、我的电视、Jellyfin、BBLL、电视直播、LocalSend、Immich TV），冷启动速度提升约 30%~50%。
- **新增 Immich TV 私有云相册支持**：安装 Immich Android TV（v6.2.0），并完成本地 Docker 服务自动化配对与大屏照片浏览。
- **FlClash 代理与 Android TV 关键分流突破**：
  - 支持多协议节点合流导入 Clash Meta (Mihomo) 配置并提供 Android TV 专用模板（`tools/clash_template_androidtv.yaml`）。
  - **核心网络修复**：开启 FlClash 应用访问控制「白名单模式」，仅允许 SmartTube 走 VPN 代理，彻底根治此前 TUN 虚拟网卡黑洞阻断全局 IPv6、导致 Jellyfin 无法连接服务器与 IPTV 直播异常的痛点。
- **ADB 安全策略**：注销并停用 Aerial 的 `keep_adb` 自动保持守护，电视重启后不主动对外暴露 ADB 调试端口。
- **生态扩展调研**：增加鸿蒙电视（华为智慧屏）在桌面替换、单机代理及纯血鸿蒙演进下的可行性调研记录。

## 2026-10-24 (上午) · 播放兼容与无障碍恢复

- 安装官方网易爆米花 TV 2.6.23，用户确认连接后的画面和声音正常。
- MyTV 仅关闭“跳过渲染多帧”，用户确认测试频道恢复连续播放、不再循环。
- 用户明确授权后配置开源无障碍管理器 10.3；模拟移除约 0.5 秒自动恢复并保留小米语音。一次真实重启后绑定正常，DaemonService 的开机自启仍待最终核验。
- 记录第三方来源、哈希、权限范围与回滚顺序；不发布设备标识、原始日志、账号或家庭地址。详见 [实测补充](docs/调试记录-2026-10-24.md)。

## 2026-10-23 · 实机调试结果与隐私整理

- 修复 TVBox 配置推送使用错误的 `do=push`，改为 `do=api`；先打开配置弹窗、电视确认保存，并明确 HTTP 成功不代表已加载/可播放。此 HTTP 操作移到 ADB 连接之前，不再要求 ADB。
- 添加保留现有无障碍服务的 `repair-launcher`，读取失败即停止，检查当前服务绑定；部署与回滚避免覆盖小爱等其他服务。没有增加重启自动恢复。
- 保留电视端截图后拉取的流程，避免设备输出前缀损坏 PNG。
- 添加 TVBox 家庭、备用点播及独立本地直播配置；保留苏州移动 TXT/M3U；记录上游提交和插件 MD5。JAR 不新增分发，提供对应版本下载步骤。
- 记录 BBLL 修复包名与 MyTV 解码器占用排查、Jellyfin 用户确认播放结果；避免在已安装修复版时再次安装旧 BBLL 包。
- 部署在 Android 未确认新桌面启动、默认 Home 设置成功时停止停用原桌面；修正 ADB 持久化、屏保、开机直播与回滚的过度保证。
- 更新中英文说明，历史译文/设计稿添加状态提示。
- 当前文件去除家庭 IP、NAS 地址和个人本机路径；脚本要求显式目标与扫描网段。忽略设备截图、备份和本地缓存；发布提交使用 GitHub noreply 邮箱。同时按用户要求清理旧提交中的家庭地址、个人路径和提交身份；原历史仅在本地备份中保留。

本次验证以 [实机记录](docs/调试记录-2026-10-23.md) 为准。脚本更新使用离线模拟验证，未再次向电视执行全量部署或回滚。


### 同日后续修复与可复现配置

- 补齐实机已用 BBLL 1.5.5 安装包及哈希记录。
- 从当前直播列表移除电脑、电视均确认404的3个频道，保留112个有效清单和原件备份。
- 缓存同版本点播规则及核心依赖，绕过电视访问GitHub的TLS失败；修复公版影像视频ID提取，精简默认入口完成实际试播。
- AerialViews改用TextureView后恢复画面；仅确认手动预览，不宣称自动触发已解决。
- 本轮没有更改开机直播、自动恢复或登录信息，完整恢复文件保存在Git忽略的本地目录。

- 新增 prepare_tvbox.py：固定版本、SHA256 校验、网易规则修复、规则本地化及三套配置构建；支持现有缓存离线核对。公开精简配置与完整资源校验清单，生成文件和第三方缓存继续忽略。
- 自动屏保需要通知访问以避开媒体播放，尚未授权启用；重启无障碍恢复未部署，保留手动恢复与已验证的手动屏保设置。
