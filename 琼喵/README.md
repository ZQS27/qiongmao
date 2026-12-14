# 琼喵（时薪记账）还原工程

由 APK 逆向还原，包名 `com.example.shixing`，应用名「琼喵」，网页标题「时薪记账」。

## 结构

```
琼喵/
├── app/
│   ├── build.gradle
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/example/shixing/MainActivity.kt   // 原生层：WebView 壳
│       ├── assets/index.html                          // 前端主体（HTML+CSS+JS，未压缩）
│       └── res/                                       // 图标 + 主题 + 颜色
├── build.gradle
├── settings.gradle
├── gradle.properties
└── README.md
```

## 应用说明

这是一个「单 Activity + WebView + 本地网页」的记账 App：

- 原生层只有 `MainActivity.kt`：创建全屏 WebView，加载 `assets/index.html`，注入 JS 接口 `window.Android`（`vibrate()`、`saveFile(name, base64)`），隐藏系统栏，处理文件选择与保存到「下载」目录。
- 业务与界面 100% 在 `assets/index.html`（原生 JS，无框架、无压缩），可直接编辑继续开发。
- 数据保存在 WebView 的 localStorage（`domStorageEnabled=true`），卸载会清空，导出用「账单导入」页的 CSV/JSON/Excel 导出。

## 还原说明

- `MainActivity.kt` 由 dex（smali + Kotlin Metadata + 行号）手工还原，逻辑与命名已核对，但**未在本环境编译验证**。若在 Android Studio 中编译有出入，以 `smali`（可用 jadx 得到更权威的 Kotlin 源码）为准。
- 本 APK 为 debug 构建、未混淆（`debuggable=true`、保留类名/方法名/行号），因此可还原度高；注释与构建脚本无法还原，`build.gradle` 中的 AGP/Kotlin 版本为推断值（Kotlin 1.9、compileSdk/targetSdk 35、minSdk 23）。
- 想拿到官方风格的 Kotlin 源码：用 jadx（`jadx -d out 琼喵.apk`）反编译，`out/sources/com/example/shixing/` 下即完整 Kotlin/Java 源码；本环境无 JDK/外网，未代跑。

## 已包含的修复（v1.1）

底部弹窗（账单详情/修改消费、自定义展示框、分段收入）原为 `position:absolute`，相对整页高度定位，账记得多时弹窗出现在页面底部、需滚动才能看到。已在 `index.html` 末尾追加覆盖样式：

```css
.modal{position:fixed;justify-content:center}
.modal-card{max-width:430px;max-height:88vh;overflow:auto}
```

弹窗现在固定在屏幕显示区底部弹出，内容超高时内部滚动。

## 已包含的修复（v1.4）

> **v1.3 的补丁是文件末尾独立的第二个 IIFE**，作用域隔离、访问不到原版变量，全部修复**未生效**。
> **v1.4 将补丁并入原版业务 IIFE**：截断原文件到原 IIFE 结束的 `})();` 之前，再拼接补丁（同名函数自然覆盖原版），以下修复才**真正生效**。

### 收入口径修正
- 今日已赚按「时薪 = 日薪 ÷ 当日实际工作小时」计算：满勤一天恰好等于一日工资，不再超过日薪；下班后不再持续增长（此前按固定 8 小时折算时薪，实际工时 ≠ 8 时会算出超过日薪，且金额随时间增长）。
- 历史日与月度预估采用同一口径；法定节假日放假照发薪，调休补班日计为工作日，请假按时薪比例扣减。
- 加班仅在开启「加班」设置时按实际加班分钟追加，未开启则不累计。

### 月度统计
- 支出 / 收入 / 结余跟随统计页所选月份（mPrev / mNext），不再固定当前月。
- 每日支出柱状图点击显示该日金额，再次点击或点击外部取消。

### 请假
- 假期类型新增「丧假」；时长支持「天 / 小时」切换；按当天工时扣减收入。
- 统计页新增「请假记录」列表（按所选月份过滤，可修改）；「补录 / 日历」可补录或修改任意历史日期请假。
- 保存 / 取消请假按钮已清理残留 onclick，避免新旧逻辑重复执行。
- 旧版字符串请假数据兼容。

## 版本

- 当前 `versionName = 1.2`，`versionCode = 3`（文件名标注 1.4；MT 工具集无法修改 axml 内的 versionName / versionCode 字段，故内部仍为 1.2 / 3。功能已为 v1.4 修复版，同签名可覆盖安装已装的 1.2）。

## 打包与签名注意

- 原 APK 签名 SHA256：`53e19cd6…`；MT MCP 默认签名密钥不同，因此用 MT 直接重签的包**不能覆盖安装**原 1.0（会提示 `INSTALL_FAILED_UPDATE_INCOMPATIBLE`），需先卸载旧版，或在 MT 设置中配置与原包一致的签名 keystore 后再打包。

## 开源协议

本项目以 **GNU General Public License v3.0（GPLv3）** 开源，完整条款见仓库根目录的 `LICENSE`。

- 允许自由使用、修改、分发本软件及其衍生作品。
- 分发衍生作品时需同样以 GPLv3 开源，并保留本许可证全文与版权声明。
- 源码获取：https://github.com/ZQS27/qiongmao
