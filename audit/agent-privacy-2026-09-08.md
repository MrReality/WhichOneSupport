# Agent 隐私与条款更新核对（2026-09-08）

> 后续变更（2026-09-11）：Agent 已移除 WeatherKit。国内及海外全部语言的隐私政策、服务条款与 Flutter 内置副本已删除相关服务说明及链接，生效日期更新为 2026-09-11；本文其余内容保留为历史核对记录。

## 交付范围

更新选啥隐私政策、服务条款及 WhichOne 隐私政策、服务条款。WhichOne 的英文、简体中文、繁体中文、日文、韩文、西班牙文、法文、葡萄牙文同步新增说明；日期统一为 2026-09-08。

同时同步 `flutterSheepProject/LDBizSheep/assets/html/` 下同名的四份 HTML。`LDLegalDocumentManager` / `LDSheepLegalWebViewCtrl` 实际加载的是这些内置文件，而非自动读取网站最新版。没有发布网站、提交 Git 或修改商店后台。

## 实现核对

- `iOSSheep/LinkDora/code/Flutter/Agent/Tools/LDAgentNativeTools.swift`：Core Location 使用期间权限、当前天气查询、无位置/失败兜底。
- `Tools/LocalLife/LDAppleMapsLocalLifeProvider.swift`：将搜索文本及坐标区域用于 MapKit；手动输入区域也会查询 Apple 服务，不能写成“拒绝定位后不联网”。
- `Core/LDAgentModelRouter.swift` / `LDAgentFoundationModelPlanner.swift`：设备端模型、条件启用的 PCC、请求上下文和记忆、失败降级。PCC 受编译器和系统版本保护，因此文案表述为“启用该能力的版本及兼容系统”，不宣称所有已发布版本都支持。
- `Speech/LDAgentSpeechController.swift`：支持时要求设备端识别，旧识别路径不支持本机时可能使用 Apple 在线识别；不能承诺音频永不离开设备。本应用不保存原始音频文件。
- `LDBizSheep/lib/agent/history/`、`memory/`：本地数据库、分别删除/清空、容量清理；喜欢/不喜欢影响排序，删除会话不等于删除长期记忆。位置字段净化不等于自动移除用户文本中的地名或地址。
- `Core/LDAgentEngine.swift`：地图图片在本地缓存；初始化时按 24 小时阈值清理，不是定时器保证到期立即删除。
- 隐私授权管理控制广告/统计 SDK，与主动调用的 Apple 功能不是同一开关；文案区分这些用途和权限。

## 官方参考（核对日期：2026-09-08）

- [Apple Maps 与隐私](https://www.apple.com/legal/privacy/data/en/apple-maps/)：地图查询、位置处理及中国大陆地图服务提供方。
- [WeatherKit](https://developer.apple.com/weatherkit/)：天气服务及位置用途。没有将 Apple Weather 独立 App 的联系人、通知等功能误写为本应用行为。
- [Apple Intelligence 与隐私](https://www.apple.com/legal/privacy/data/en/intelligence-engine/)：设备端与 PCC 的区别；本次没有替 Apple 作出超出其政策的保留或处理地域承诺。
- [Speech 实时识别](https://developer.apple.com/documentation/speech/recognizing-speech-in-live-audio)：结合实际 supportsOnDeviceRecognition / requiresOnDeviceRecognition 分支披露。
- [Apple 隐私政策](https://www.apple.com/legal/privacy/)：第三方处理入口。

文档更新本身不代表新增权限弹窗、同意状态版本迁移或 App Store 隐私申报已经变更。iOS 保留适用的广告、支付、TrueDepth 条款和公司联系信息；Android / HarmonyOS 使用各自的平台文本。

## 验证

- 四份 HTML 标签结构完整，分别存在 1 / 8 个 Agent 说明区。
- WhichOne 两份文档的 8 种语言入口、下拉切换、未知语言回落英文通过；新增条款到隐私政策的链接携带并读取语言参数。
- 四份网站 HTML 与四份内置 HTML 逐字节一致。
- 本地协议链接均有目标文件；新增 Apple 参考链接已访问核对。
- 两个仓库的 `git diff --check` 通过。


## Android / HarmonyOS 平台隔离补充

- 选啥隐私政策、条款分为 iOS / Android / HarmonyOS；WhichOne 的 8 种语言分为 iOS / Android（鸿蒙宿主仅国内版）。
- Android / HarmonyOS 明确不提供 VIP、Plus、购买、恢复购买、付费去广告及 Agent；不将 iOS 的 MapKit、WeatherKit、语音和 PCC 处理描述为这些平台的能力。
- 非 iOS 的 SDK 披露移除 RevenueCat 交易处理说明，保留对应平台实际使用的广告、统计、崩溃服务以及本地数据说明。共享构建仍可能包含未启用的购买插件类，文案不承诺 APK 完全不包含该依赖。
- 网站允许选择平台，并支持 `?platform=android` / `harmonyos` / `ios`；App WebView 按宿主设置并锁定平台。语言切换保留平台，条款到隐私政策链接保留平台及语言。
- 四份网站 HTML 与四份 App 内置 HTML 保持逐字节一致。

### 本轮验证

- 77 项 Flutter Agent、设置和平台隔离测试通过。
- Android `cnDebug` / `overseasDebug` 最终构建通过；合并 Manifest 不含 Billing 权限。
- iOS LinkDora Debug 真机目标免签名构建通过。
- 定向 Dart 静态分析无 error / warning，保留项目 LD 文件命名提示，以及直接构造聊天页时为避免初始化 Agent 状态而使用的平台状态选择提示。
- HTML 结构、8 种语言、平台选择、非法参数回落、App 平台锁定及内置文件一致性检查通过。
- 鸿蒙构建受本地环境限制：缺少指定的 `custom_ohos_3.41.9` SDK 链接和 DevEco 工具链，尚未编译验证。
- 未提交 Git、发布网站或修改商店后台。
