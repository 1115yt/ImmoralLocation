<h2 align="center">
  ImmoralLocation
</h2>

<p align="center">
  基于 LSPosed 系统框架层注入的 Android 多源位置模拟模块（个人定制增强 Fork）
</p>

<p align="center">
  <a href="https://github.com/1115yt/ImmoralLocation/releases"><img src="https://img.shields.io/badge/Releases-6750A4?style=for-the-badge&logo=android&logoColor=white" alt="Releases"></a>
  <a href="https://github.com/TwTwilight/ImmoralLocation"><img src="https://img.shields.io/badge/Upstream-TwTwilight-1f6feb?style=for-the-badge&logo=github&logoColor=white" alt="Upstream"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-GPLv3-green?style=for-the-badge" alt="GPLv3"></a>
</p>

> **重要提示**：本模块仅需在 LSPosed 中勾选 **`系统框架 (android)`** 与 **`电话服务 (com.android.phone)`**，对目标 App 零注入且全程保持 `SELinux Enforcing`（严格模式），**请勿在 LSPosed 模块作用域内勾选目标 App**。

---

## 本 Fork 增强改动

在上游 [TwTwilight/ImmoralLocation](https://github.com/TwTwilight/ImmoralLocation) 基础上，本仓库补充了以下实用改进：

1. **全量应用独立模拟选择器**
   - 将独立模拟应用列表从 `queryIntentActivities(..., MATCH_DEFAULT_ONLY)` 改为 `getInstalledApplications(MATCH_ALL)`，修复部分第三方应用与无桌面图标的系统服务（如 `Google Play 服务`、`Google 服务框架`、`Google 位置记录`）无法在列表内搜索勾选的问题。
   - 弹窗顶部新增 **「系统应用」** 筛选开关（默认开启，已勾选应用始终置顶保留），图标改为按需异步加载，打开不卡顿。
2. **台湾 (`466`) 与香港 (`454`) 基站合成支持**
   - 在 `CellSynth` 中新增台湾地区（中华电信 `466/92`、台湾大哥大 `466/97`、远传电信 `466/01`）与香港地区（CSL `454/00`、SmarTone `454/06`、CMHK `454/12`）运营商表，并在区域匹配中优先于中国大陆范围判定，避免台湾/香港坐标被误合成大陆 `460` 基站。
3. **异步基站查询接口 Hook**
   - 在 `TelephonyHooks` 中新增对 Android 10+ 异步基站刷新接口 `requestCellInfoUpdate*`（`ICellInfoCallback#onCellInfo`）的拦截，兼容通过异步回调读取基站的应用。
4. **应用内实时预览模拟基站与 Wi-Fi 列表**
   - 在状态面板及 **设置 → 模拟项目 → 查看模拟的基站与 Wi-Fi** 中新增可切换的详细列表，实时展示当前坐标合成的**主/邻小区（`MCC-MNC / TAC / ECI / PCI / dBm`）**与**虚拟 Wi-Fi 热点（`SSID / BSSID / 频段 / dBm`）**。
5. **黑名单（排除模式）三段式范围切换**
   - 在 **设置 → 独立模拟** 中支持 **全局模拟 / 白名单 / 黑名单** 三种模式一键切换；黑名单模式下仅勾选的应用（如银行、导航、本地生活）保持真实位置，其余应用全部自动模拟，日常增删名单实时生效无需重启。
6. **内置运行日志查看器**
   - Hook 层新增限容内存环形缓冲区（最多保留最近 500 条关键事件、自动过滤 1 Hz 心跳、不写磁盘），通过 Binder 拉取并在 **设置 → 关于 → 运行日志** 中查看，支持按 **全部 / 警告与错误 / 定位与拦截** 筛选、刷新、一键复制和清空。
7. **独立模式传输层包名传递修复**
   - 修复 `LocationListenerTransport#deliverOnLocationChanged` 无法解析包名导致独立模式下模拟定位被丢弃的问题。

---

## 核心特性

- **系统框架级运行**：定位引擎常驻 `system_server`，划掉 App 卡片或后台回收也不会中断已启动的静态模拟。
- **多源环境同步模拟**：支持 GNSS 经纬度与抖动、24 颗卫星信号与 NMEA、基站小区、周围 Wi-Fi 列表及步数传感器的同步合成，`isMock = false`。
- **独立模拟（白名单 / 黑名单隔离）**：在 `system_server` 内按调用方 UID 精细过滤，支持仅模拟白名单应用或排除黑名单应用（如导航、银行、本地生活），其余应用按策略保持真实或模拟定位。
- **灵活操控**：支持地图选点、自定义经纬度、收藏地点、悬浮摇杆、多档速度、路线巡航与 GPX 导入导出。

---

## 使用方法

1. 确保设备已获取 Root（Magisk / KernelSU / APatch）并安装激活 **LSPosed**。
2. 安装本模块 APK，打开 **LSPosed 管理器 → 模块 → ImmoralLocation** 并启用。
3. 在作用域中**仅勾选**以下两项（需在右上角开启“显示系统应用”）：
   - `系统框架` (`android`)
   - `电话服务` (`com.android.phone`)
4. **重启手机**使系统框架加载模块。
5. 打开 **ImmoralLocation**：
   - 确认顶部显示 **「模块已激活」**；
   - 进入 **设置 → 独立模拟** 开启独立模拟并勾选目标应用；
   - 按需开启 **GPS 信号模拟**、**基站模拟**、**WIFI 模拟** 及适度的 **GPS / 高度抖动**；
   - 在地图或自定义页选定坐标并点击 **开始**。

---

## 本地构建

本仓库需要 **JDK 17 / 21** 与 **Android SDK (`compileSdk = 37`)**（仓库已内置预编译 `arm64-v8a` 的 `libimmoralhook.so`，无需额外编译 NDK）：

```bash
# 编译 Release APK（可选通过环境变量传入签名配置）
./gradlew :app:assembleRelease
```

---

## 界面预览

<table align="center">
  <tr>
    <td align="center"><img src="assets/09-status-cells.png" width="340" alt="状态面板与模拟基站预览"></td>
    <td align="center"><img src="assets/10-scope-blacklist.png" width="340" alt="独立模拟黑名单模式"></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/11-logs.jpg" width="340" alt="内置运行日志"></td>
    <td align="center"><img src="assets/02-quick.png" width="340" alt="快捷启动"></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/03-search.png" width="340" alt="搜索"></td>
    <td align="center"><img src="assets/04-joystick.png" width="340" alt="摇杆"></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/05-route.png" width="340" alt="路线规划"></td>
    <td align="center"><img src="assets/06-place.png" width="340" alt="落针卡片"></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/07-settings.png" width="340" alt="设置"></td>
    <td align="center"><img src="assets/08-dark.png" width="340" alt="深色模式"></td>
  </tr>
</table>

---

## 免责声明与许可

- 本项目基于 [TwTwilight/ImmoralLocation](https://github.com/TwTwilight/ImmoralLocation) 二次修改，遵循原项目 **GNU General Public License v3.0 (GPLv3)** 开源协议。
- 本程序仅供学习研究、技术交流以及个人合法合规测试（如开发者定位测试、设备兼容性调试）使用。使用者请勿将本工具用于任何违法违规或违反相关平台服务协议的活动（包括但不限于虚假打卡、网络考试作弊、商业欺诈等）。使用本模块造成的任何账号封禁、数据丢失、法律纠纷或其他直接/间接损失，均由使用者自行承担，作者不对此承担任何责任。
