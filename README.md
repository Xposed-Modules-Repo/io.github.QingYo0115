# 元宝自动日常（YuanbaoAutoDaily）

[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![QQ 群](https://img.shields.io/badge/QQ%E7%BE%A4-1072876614-12B7F5?style=flat-square)](#交流与反馈)
[![Telegram](https://img.shields.io/badge/Telegram-qing__yo__666-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/qing_yo_666)
[![Release](https://img.shields.io/github/v/release/QingYo0115/YuanbaoAutoDaily?style=flat-square)](https://github.com/QingYo0115/YuanbaoAutoDaily/releases/latest)

> 交流反馈：QQ 群 **1072876614**（[入群指引](#交流与反馈)）｜Telegram：<https://t.me/qing_yo_666>

当前为 v1.1.7（应用名：元宝自动日常），同时适配 **腾讯元宝 2.93.0（versionCode 70092103）** 与 **2.98.0（versionCode 70312178）** 的 LSPosed 模块。它把调度器、任务执行器和消息发送逻辑注入元宝进程，直接复用元宝自己的登录态、消息组件与福利中心 HTTP 通道，在后台完成签到与每日任务，**不使用无障碍服务，也不模拟屏幕点击**。

> 仅适配并验证了元宝 2.93.0 与 2.98.0；其余版本请自行测试，不保证可用。版本不匹配时会在日志中提示，但默认继续尝试。

## 下载

- **模块 v1.1.7（2.93.0 / 2.98.0 双版本）**：[`YuanbaoAutoDaily-1.1.7.apk`](https://github.com/QingYo0115/YuanbaoAutoDaily/releases/download/v1.1.7/YuanbaoAutoDaily-1.1.7.apk)（测试签名）
  - SHA-256：`60fbb2de3aa6ce37096ac18e78c4d12c0118fc49c14d2f955fc052a02391c5c5`
- **适配宿主：腾讯元宝 2.98.0**：[`Yuanbao-2.98.0.apk`](https://github.com/QingYo0115/YuanbaoAutoDaily/releases/download/yuanbao-2.98.0/Yuanbao-2.98.0.apk)
  - 包名 `com.tencent.hunyuan.app.chat`，versionCode `70312178`，SHA-256：`4f51d5533bbe24ec4be58d6f4cd92e5a1417e60556752485b540909f13055854`
  - 该 APK 为腾讯官方发布的客户端安装包，版权归腾讯公司所有；本仓库仅作适配版本存档，建议优先从官方渠道获取。
- **适配宿主：腾讯元宝 2.93.0（旧版备份）**：[`Yuanbao-2.93.0.apk`](https://github.com/QingYo0115/YuanbaoAutoDaily/releases/download/yuanbao-2.93.0/Yuanbao-2.93.0.apk)
  - 包名 `com.tencent.hunyuan.app.chat`，versionCode `70092103`，SHA-256：`bc5291da87a4b19699f2e1b2beffe9a5262829341d3a224c9865c9262b86bad1`
- v1.1.6 及更早版本见 [Releases](https://github.com/QingYo0115/YuanbaoAutoDaily/releases)。

## v1.1.7 更新内容

- 版本号升级为 v1.1.7（versionCode 10）。
- 首页新增「QQ交流群」卡片，并置于 Telegram Channel、GitHub Repository 两张卡片之上；点击后打开加群链接。
- 没啥用的更新，就是想更新了


## v1.1.6 更新内容

- 将 1.1.5 对腾讯元宝 2.93.0 的适配与 2.98.0 的适配合并进同一 APK：模块按宿主内部类结构自动判断版本并加载对应 Hook，应用版本名为 **v1.1.6**；
- 2.98.0 链路：捕获 `hs2` / `shh`，消息发送使用 `hs2.i0` / `shh.i0`，拍题发送使用 `hs2.e0` / `shh.e0`，普通消息使用 `xaz.z`，模板使用 `qd0` / `qrn` / `SlotItem` / `MessageOptions`，拍题标记覆盖 `hs2.i0`、`shh.i0`、`yzy.X`、`aah.p0`、`shh.i1`、`shh.v0`；
- 2.93.0 链路：保留 1.1.5 的 `ss2` 会话捕获、`g0` / `d0` 发送、`zm1.M` 拍题标记、`wbx.q` 普通消息、`og0` / `fkm` / `rf0.a` 模板消息与 `p85.c` 上下文桥；
- HTTP 桥在 2.98.0 使用 `rs2.c` / `kpa.d`，在 2.93.0 使用 `dt2.c` / `k4a.d`；
- 宿主版本支持、页面提示与日志适配目标更新为 2.93.0 / 2.98.0，版本不匹配时仍给出提示。

## v1.1.5 更新内容

- 包名由 `com.yuanbao.autodaily` 更换为 `io.github.QingYo0115`；应用名去掉「测试版」，显示为「元宝自动日常」；
- 由于包名变化，本版本是一个新的应用：旧包名模块请停用或卸载，并在 LSPosed 中重新启用「元宝自动日常」、作用域勾选「腾讯元宝」；旧设置和日志不会自动迁移。

## v1.1.4 更新内容

- 首页底部新增「Telegram Channel」和「GitHub Repository」两个引导卡片，分别跳转到 Telegram 频道与 GitHub 仓库；
- 两个卡片适配浅色 / 深色主题，点击后由系统打开对应链接。

## v1.1.3 更新内容

本版本内置了用于排查“日志显示已发出拉起请求，但元宝不执行 / 闪退 / 不加载模块”的诊断日志，并修复了 TrendingTask：

- 修复 `task_type=16`（TrendingTask，「做同款模板得积分」）未被识别的问题：现在会读取 `aigc_template_task_param.template_list`，跳过已完成模板，使用模板的 `redirect_info.path` 解析 `activityInfo`，并通过模板消息发送；「模板」开关同时控制该任务与每日的「使用推荐模板做同款」。
- 新增「任务明细」日志：每次运行逐条打印 `task_type`、`sub_type`、进度、状态、模板数与标题，便于判断 API 返回了哪些任务。
- 日志上限提高到 1500 行 / 200000 字符；每条日志带 `[模块]` 或 `[宿主]` 来源标签。
- 模块侧：记录应用启动和点击「立即执行」时的设备/ROM/Android/模块/宿主版本，悬浮窗、精确闹钟、电池优化与开关状态，拉起模式、目标组件、Root 命令及结果，并在 20 秒、45 秒后检查是否收到宿主日志。
- 宿主侧：记录注入入口、Runtime 启动、Hook 报告、宿主环境、接收器注册、配置同步成功/超时、调度器初始配置、收到立即执行广播、未捕获异常，以及等待会话组件的耗时。
- 模块界面在前台时每 2 秒自动刷新日志。
- 本版本面向腾讯元宝 2.93.0（70092103）。

### 日志排查

1. 安装本版本，强制停止元宝后再打开一次，使其加载新的宿主侧日志代码；
2. 打开模块，保持「后台静默启动（实验性）」关闭（除非专门排查该开关）；
3. 清空日志，只点一次「立即执行」复现；
4. 用「自选路径导出」导出模块日志；
5. 从 LSPosed 管理器导出元宝主进程日志，搜索 `YuanbaoAutoDaily`；
6. 如果元宝闪退，再提供崩溃日志。iQOO / OriginOS 设备请同时尝试开启「使用 Root 唤醒」，并允许自启动、关联启动、后台弹出界面、悬浮窗和后台高耗电。

## 功能

- 自动签到（福利中心签到任务）；
- 每日任务：问元宝问题、使用写作能力、使用 P 图能力、使用拍题能力、使用推荐模板做同款；另支持「做同款模板得积分」（TrendingTask，`task_type=16`）；
- 趣味内容得积分（goodcase）；
- 每个任务类型独立开关；可选择是否同时处理重复任务组；
- 每日定时执行；错过定时后可在启动时补跑；
- 定时唤醒元宝：支持 Root（`su`）或悬浮窗权限方式，并配合精确闹钟；
- 独立开关「后台静默启动（实验性）」（仅 Root、默认关闭）：通过 Root 辅助进程创建受信任且关闭焦点抢占的隐藏虚拟屏，让元宝首页与会话页在其中运行，不切换当前前台、不弹出元宝界面；Root 不可用或启动失败只写日志，不回退到可见启动；
- 主页显示适配宿主版本，以及当前实际安装的腾讯元宝版本（含 versionCode，版本不一致时以警示色显示）；
- 应用内显示最近一次执行状态与任务日志，支持刷新和清空日志；
- 日志记录更详细的执行阶段、任务开关/待办统计、发送耗时、进度变化、接口请求结果与异常堆栈，并保留最近 1500 行（最多 200000 字符），每条带 `[模块]` / `[宿主]` 来源标签；
- 支持一键复制日志；支持通过系统文件选择器自选保存路径，将日志连同版本/时间信息导出为 UTF-8 文本文件；
- 全新卡片式首页，自适应系统深浅色主题；状态、宿主版本、任务设置与日志分区展示，日志区固定高度并支持在框内滚动查看；
- 首页底部提供 QQ交流群、Telegram 频道与 GitHub 仓库入口，点击后通过系统浏览器或对应 App 打开；
- 所有配置与日志保存在模块应用内，通过显式广播在模块 UI 与元宝宿主进程之间同步。

## 已验证结果

测试环境：Android 14，KernelSU + LSPosed；同一模块 v1.1.6 分别在腾讯元宝 2.93.0（70092103）与 2.98.0（70312178）上实测，2026-12-22。

v1.1.6 双版本实测：

- 2.98.0：自动识别 `host=2.98`，Hook 报告显示 `hs2`、`shh`、`yzy.X`、`aah.p0`、`shh.i1`、`shh.v0`、`hs2.i0`、`shh.i0` 均已安装；任务接口、普通消息、拍题消息、模板构造均通过；
- 2.93.0：自动识别 `host=2.93`，Hook 报告显示 `ss2=ok(1);zm1.M=ok(1);`；任务接口、普通消息、拍题消息、模板构造均通过；
- 会话组件均可捕获：2.98.0 实机捕获到 `oow` / `xkd` 等 `hs2` 子类，2.93.0 实机捕获到 `wzu` / `dzc` 等 `ss2` 子类；
- 普通文本消息与拍题图片消息在两个宿主版本上均通过元宝自身会话发送成功；
- 模板消息构造在两个宿主版本上均成功：`skillId=ai_image`、`msgScene=13`、`promptParam` 含模板 ID / 名称、`extraJson` 含 `is_aigc_template`；
- 两个宿主版本的测试账号当日任务在适配前均已完成，因此未能复跑完整「发送 8 次」流程；完整任务链路仍需次日或新账号确认；
- 验证结束后设备已恢复并停留在腾讯元宝 2.98.0。

v1.1.5 及更早版本在腾讯元宝 2.93.0 上的历史验证记录：

- 一次完整执行中，拍题、推荐模板、趣味内容等剩余任务全部推进到完成，最终日志为 `发送 8 次；今日任务已完成`；
- 再次触发时，接口返回今日任务已完成，模块立即以 `发送 0 次；今日任务已完成` 结束；
- 模块 UI 与宿主进程之间的“配置下发”“日志回写”“运行状态回写”均已实测；
- 关闭总开关后，宿主下一次触发会记录 `自动任务总开关已关闭` 并停止执行；
- 拍题任务发送前会等待上一条回复生成完成（`k1()` 空闲检查）；
- 元宝进程被强制停止后，Root 唤醒与“悬浮窗 + 系统闹钟”唤醒均已实测可以拉起元宝并执行任务；
- 后台静默启动（实验性）已在 Android 14 上实测；
- 诊断日志、v1.1.3 新增的 TrendingTask（`task_type=16`）支持，以及 v1.1.4 的 Telegram / GitHub 引导卡片均已在 2.93.0 上验证。

## 安装

1. 下载 `YuanbaoAutoDaily-1.1.7.apk`（见[下载](#下载)），或按下方「构建」一节自行编译；
2. 在 LSPosed 管理器中启用「元宝自动日常」，作用域勾选「腾讯元宝」（`com.tencent.hunyuan.app.chat`）；
3. 强制停止并重新打开一次元宝，使模块在宿主进程中加载；
4. 打开「元宝自动日常」，设置任务开关和定时时间，点击「保存并应用」。

## 定时与后台运行

模块的调度线程运行在元宝进程内，因此：

- 只要元宝进程仍在后台，到达设定时间即会执行；若此前错过了当日定时，下次打开元宝并加载模块后会补跑；
- 如果元宝进程被杀，需要在模块中开启「定时唤醒元宝」，并选择以下任一方式：
  - **悬浮窗唤醒**：授予悬浮窗权限；模块用系统闹钟到点拉起元宝。建议同时授予「精确闹钟」权限，否则触发时间可能被系统延后；
  - **Root 唤醒**：在 KernelSU / Magisk 中允许「元宝自动日常」获取 Root；未授权时 `su` 调用会失败，无法定时拉起元宝。

首次使用建议点击「立即执行（默认会打开元宝）」确认链路正常，再依赖定时执行。若开启 Root 唤醒，首次触发 Root 时请在 KernelSU / Magisk 弹窗中允许本应用，否则后台 `su` 会失败；应用内会在日志中记录 Root 唤醒失败原因。

### 后台静默启动（实验性，仅 Root）

位于「定时唤醒」卡片内的「后台静默启动（实验性）」是独立开关，默认关闭。开启后，当模块需要拉起元宝时：

1. Root 辅助进程创建一个受信任的隐藏虚拟屏（同时启用独立焦点、禁止抢占顶层焦点），并持续持有该虚拟屏；
2. 模块通过 Root 在该虚拟屏上启动元宝 Launcher，再通过广播让宿主运行时在同一个虚拟屏上打开会话页；
3. 主屏上的应用显示与输入焦点保持不变，不出现元宝的可见界面，也不会产生前台服务通知；
4. 如果 Root 未授权、受信任虚拟屏创建失败或宿主无法启动，只记录日志，不会回退到可见启动。

实验性限制：该模式依赖元宝内部非导出页面与隐藏虚拟屏能力。模块内部 Hook 仅适配腾讯元宝 2.93.0 与 2.98.0；其他宿主版本即使能拉起界面，也可能因内部接口变化而无法执行任务。首次启用时请查看模块日志。

## 工作原理（简要）

- 模块 Hook 元宝进程，捕获会话 ViewModel（`hs2` / `shh` 及其子类）和消息构造/发送链路；
- 通过福利中心任务接口读取当日任务和进度，按任务类型组装消息并交给元宝自己的消息发送方法；
- 拍题任务会生成一张 `2+3=?` 的本地图片，并以拍题场景字段注入消息；
- 用模块 UI 的显式广播完成配置下发和日志/状态回写，不依赖系统弹窗或屏幕操作；
- 模块自身用 `AlarmManager` 设置每日定时；到点由 Root（`su`）或悬浮窗权限放行后台启动，通过元宝公开的 Launcher 入口拉起宿主进程。

由于依赖内部类与接口，元宝升级后可能需要重新适配。

## 构建

项目使用 shell 脚本直接调用 Android SDK 工具构建，无需 Gradle。原开发环境为 Termux（aarch64）+ JDK 17。

所需依赖：

- JDK 8 或更高版本（已验证 JDK 17）；
- Android SDK：`android.jar`（API 34）与 build-tools（需包含 `aapt2`、`d8.jar`、`apksigner.jar`）；
- Python 3（用于把 `classes.dex` 写入 APK）；
- 签名 keystore（仓库不包含签名文件）；
- Xposed API 82：已随仓库提供 [`libs/api-82.jar`](libs/api-82.jar)（下载自 <https://api.xposed.info/de/robv/android/xposed/api/82/api-82.jar>）。

```bash
cd YuanbaoAutoDaily

# 路径按本机环境修改，也可以通过同名环境变量传入 build.sh
export AAPT2="$HOME/Android/Sdk/build-tools/35.0.0/aapt2"
export ANDROID_JAR="$HOME/Android/Sdk/platforms/android-34/android.jar"
export D8_JAR="$HOME/Android/Sdk/build-tools/35.0.0/lib/d8.jar"
export APKSIGNER_JAR="$HOME/Android/Sdk/build-tools/35.0.0/lib/apksigner.jar"
export KEYSTORE="$HOME/.android/debug.keystore"
export KEYSTORE_PASS=android
export KEY_ALIAS=androiddebugkey
export KEY_PASS=android

bash build.sh
```

不设置环境变量时，`build.sh` 会使用文件顶部的默认路径（原开发环境的 Termux 工作区 `.tmp` 路径）；Xposed API 的位置可通过 `XPOSED_API_JAR` 覆盖。

产物：`YuanbaoAutoDaily/YuanbaoAutoDaily-1.1.7.apk`（使用测试签名，勿用于正式分发）。

## 交流与反馈

- **QQ 群：1072876614**
- **入群指引**：打开手机 QQ → 右上角「+」→「加群/创建群」→ 搜索群号 `1072876614` → 填写申请（建议备注「元宝自动日常」）→ 等待管理员通过。
- **Telegram**：<https://t.me/qing_yo_666>
- 群内用于使用交流、问题反馈和版本通知，请勿发布广告或违规内容。
- 反馈 Bug 时请尽量提供：机型、Android 版本、元宝版本、模块版本以及模块日志；也可以在 GitHub Issues 中提交。

## 开源协议

本项目以 [MIT License](LICENSE) 开源。本项目为非官方第三方模块，与腾讯公司无关；「腾讯元宝」及相关商标、客户端权利归其权利人所有。

## 注意

- 本模块通过元宝客户端内部接口完成任务，可能违反平台使用条款，并存在账号风控风险；仅建议用于个人学习与研究；
- 请勿高频触发或同时运行多份自动化任务；
- 本项目不会读取、导出或上传账号凭证；实际请求由元宝进程以自身登录态发出。
