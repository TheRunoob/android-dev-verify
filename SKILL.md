---
name: android-dev-verify
description: Android 应用开发的自动化验证工具集，支持 UI 验证、日志分析、崩溃检测，帮助快速验证代码修改是否符合预期
version: 1.1.0
---

# Android 开发验证 Skill

> **📌 最新更新（2026-06-04）**  
> ✅ 修复 `log_analyzer.py` 参数组合限制，现在支持 `--search`、`--level`、`--tag` 参数任意组合使用

## 使用场景

当 AI 助手或开发者修改 Android App 代码后，使用本 skill 进行**自动化验证**，确认修改是否符合需求。

## 核心验证流程

```
需求提出 → 代码修改 → 编译安装 → 自动验证 → 给出明确结论
```

---

## 第一步：需求分析与验证点提取

在开始修改代码前，先从用户需求中提取**可验证的检查点**。

### 需求分类与验证点映射

| 需求类型 | 验证点 | 验证方法 |
|---------|-------|---------|
| **UI 新增/修改** | 元素是否存在、位置、文字、样式 | UI Dump + XML 解析 |
| **功能交互** | 点击响应、页面跳转、数据变化 | 自动化操作 + 日志检查 |
| **数据展示** | 内容正确性、格式、刷新 | UI 文本提取 + 日志 |
| **Bug 修复** | 不再崩溃、错误日志消失 | 日志关键字反向检查 |
| **性能优化** | 启动时间、响应速度 | 时间戳分析 |
| **权限相关** | 权限弹窗、权限授予后行为 | UI 检查 + 操作流程 |

### 示例：需求 → 验证点提取

**需求示例 1**
```
用户："主页底部增加一个退出按钮，点击后弹出确认对话框"
```

**提取验证点：**
1. ✅ UI 存在性 - 搜索 `text="退出"` 的 Button 控件
2. ✅ 位置合理性 - bounds 坐标在屏幕底部区域
3. ✅ 可交互性 - `clickable="true"`
4. ✅ 功能正确性 - 点击后 UI 树中出现 Dialog 节点
5. ✅ 对话框内容 - Dialog 包含"确认"等关键文字

**需求示例 2**
```
用户："修复登录后闪退的问题"
```

**提取验证点：**
1. ✅ 不再崩溃 - 登录后 5 秒内日志无 `FATAL EXCEPTION`
2. ✅ 页面正常 - UI Dump 显示主页元素加载完成
3. ✅ 数据加载 - 日志包含 "UserData loaded" 等成功标志

---

## 第二步：环境准备与设备检查

在验证前，确保环境就绪：

```bash
# 检查 adb 是否可用
adb version

# 检查设备连接
adb devices

# 如果有多台设备，选择目标设备
export ANDROID_SERIAL=<device_id>

# 检查当前安装的 App 版本（如果已安装）
adb shell pm list packages | grep <package_name>
adb shell dumpsys package <package_name> | grep versionName
```

**常见问题处理：**
- 设备未授权：`adb kill-server && adb start-server`
- 端口占用：`adb kill-server`
- 设备离线：检查 USB 调试开关

---

## 第三步：编译与部署

```bash
# 方法 1：Gradle 编译（推荐）
cd <project_root>
./gradlew assembleDebug

# 安装（覆盖安装保留数据）
adb install -r app/build/outputs/apk/debug/app-debug.apk

# 方法 2：如果用户提供了 APK
adb install -r <path_to_apk>

# 强制停止旧进程
adb shell am force-stop <package_name>

# 清除日志缓冲（为新测试准备）
adb logcat -c

# 启动 App
adb shell am start -n <package_name>/.MainActivity

# 等待 App 启动完成
sleep 3
```

**注意事项：**
- 如果编译失败，先解决编译错误再验证
- 记录 APK 版本号用于验证报告
- 确认 `package_name` 和启动 Activity 名称正确

---

## 第四步：UI 验证

### 4.1 导出 UI 结构树

```bash
# 导出当前屏幕的 UI 树（XML 格式）
adb shell uiautomator dump /sdcard/ui.xml

# 拉取到本地
adb pull /sdcard/ui.xml ./ui_dump.xml
```

### 4.2 使用工具解析 UI

使用 `tools/ui_analyzer.py` 脚本：

```bash
# 查找指定文字的控件
python tools/ui_analyzer.py ui_dump.xml --find-text "退出"

# 查找指定 resource-id 的控件
python tools/ui_analyzer.py ui_dump.xml --find-id "com.app:id/btnExit"

# 列出所有可点击的控件
python tools/ui_analyzer.py ui_dump.xml --list-clickable

# 检查指定元素是否存在
python tools/ui_analyzer.py ui_dump.xml --check-exists "退出"
```

### 4.3 UI XML 结构示例

```xml
<node index="0" text="退出" resource-id="com.app:id/btnExit" 
      class="android.widget.Button" package="com.app"
      bounds="[100,1800][300,1950]" 
      clickable="true" enabled="true" visible="true" />
```

**关键属性解读：**
- `text` - 显示文字
- `resource-id` - 控件唯一标识
- `bounds` - 屏幕坐标 `[left,top][right,bottom]`
- `clickable` - 是否可点击
- `visible` - 是否可见
- `class` - 控件类型（Button、TextView、EditText 等）

### 4.4 验证判断示例

```python
# 示例验证逻辑（伪代码）
element = find_element(text="退出")

if element is None:
    return "❌ UI 验证失败：未找到'退出'按钮"

if element.visible != "true":
    return "❌ UI 验证失败：按钮存在但不可见"

if element.clickable != "true":
    return "⚠️ UI 部分通过：按钮存在但不可点击"

# 验证位置（屏幕下半部分）
bounds = parse_bounds(element.bounds)  # [100,1800,300,1950]
if bounds.top < screen_height / 2:
    return "⚠️ UI 部分通过：按钮位置不在底部"

return "✅ UI 验证通过：按钮存在、可见、可点击、位置正确"
```

---

## 第五步：功能验证

### 5.1 自动化操作

```bash
# 点击控件（使用 bounds 中心坐标）
# bounds="[100,1800][300,1950]" → 中心点 (200, 1875)
adb shell input tap 200 1875

# 输入文字
adb shell input text "测试内容"

# 滑动操作
adb shell input swipe <x1> <y1> <x2> <y2> [duration_ms]

# 模拟按键
adb shell input keyevent KEYCODE_BACK  # 返回键
adb shell input keyevent KEYCODE_HOME  # Home 键
adb shell input keyevent KEYCODE_ENTER # 回车键
```

### 5.2 验证流程示例：登录功能

```bash
# 1. 点击用户名输入框
adb shell input tap 200 400

# 2. 输入用户名
adb shell input text "testuser"

# 3. 点击密码框
adb shell input tap 200 600

# 4. 输入密码
adb shell input text "password123"

# 5. 点击登录按钮
adb shell input tap 200 800

# 6. 等待响应
sleep 2

# 7. 检查是否跳转到主页
adb shell uiautomator dump /sdcard/ui2.xml
adb pull /sdcard/ui2.xml
python tools/ui_analyzer.py ui2.xml --check-exists "欢迎"

# 8. 检查日志
adb logcat -d | grep "LoginSuccess"
```

### 5.3 验证对话框弹出

```bash
# 点击触发对话框的按钮
adb shell input tap 200 1875

# 等待动画
sleep 0.5

# 重新 dump UI
adb shell uiautomator dump /sdcard/ui_dialog.xml
adb pull /sdcard/ui_dialog.xml

# 检查是否有 Dialog 节点
python tools/ui_analyzer.py ui_dialog.xml --find-class "android.app.Dialog"
python tools/ui_analyzer.py ui_dialog.xml --check-exists "确认"
```

---

## 第六步：日志验证

### 6.1 抓取日志

```bash
# 清空旧日志
adb logcat -c

# 执行待验证的操作
adb shell input tap 200 1875

# 抓取日志（最近 500 行）
adb logcat -d -t 500 > logcat_output.txt
```

### 6.2 使用工具分析日志

使用 `tools/log_analyzer.py` 脚本：

```bash
# 检查是否有崩溃
python tools/log_analyzer.py logcat_output.txt --check-crash

# 搜索关键字
python tools/log_analyzer.py logcat_output.txt --search "LoginSuccess"

# 按级别过滤
python tools/log_analyzer.py logcat_output.txt --level E

# 按 tag 过滤
python tools/log_analyzer.py logcat_output.txt --tag "MainActivity"

# ✅ 新功能：参数组合使用（精确过滤）
# 搜索包含 "qqmusic" 的 ERROR 日志
python tools/log_analyzer.py logcat_output.txt --search "qqmusic" --level E

# 搜索 MainActivity 的 WARNING 日志
python tools/log_analyzer.py logcat_output.txt --tag "MainActivity" --level W

# 三参数组合：搜索特定模块的特定级别日志
python tools/log_analyzer.py logcat_output.txt \
  --search "network" \
  --level E \
  --tag "HttpClient"

# 限制输出行数
python tools/log_analyzer.py logcat_output.txt --search "error" --limit 10
```

**参数说明：**
- `--check-crash`: 检测崩溃（独立操作）
- `--search <关键字>`: 搜索包含关键字的日志
- `--level <E|W|I|D|V>`: 按日志级别过滤
- `--tag <标签>`: 按 Tag 过滤
- `--limit <数量>`: 限制输出行数（默认 100）
- `--stats`: 显示日志统计信息

**💡 参数可以任意组合，形成过滤管道，精确定位问题！**

### 6.3 关键日志模式

**崩溃检测：**
```
FATAL EXCEPTION: main
Process: com.app, PID: 12345
java.lang.NullPointerException
```

**成功标志：**
```
D/MainActivity: User login successful
I/DataLoader: Data loaded successfully
```

**错误标志：**
```
E/NetworkManager: Connection timeout
W/Database: Query failed
```

---

## 第七步：判断标准与报告

### 7.1 判断标准

根据验证结果，给出以下三种结论之一：

#### ✅ 完全符合预期
所有验证点都通过，功能正常。

**报告模板：**
```markdown
## ✅ 验证结论：需求已正确实现

### 验证通过的项目
1. UI 检查 ✅ - 在 MainActivity 中找到 text="退出" 的 Button
2. 位置验证 ✅ - bounds [100,1800][300,1950] 位于屏幕底部
3. 可交互性 ✅ - clickable="true", enabled="true"
4. 功能验证 ✅ - 点击后弹出 Dialog，包含"确认"按钮
5. 日志检查 ✅ - 无崩溃，无错误日志

### 验证环境
- 设备：<device_model>
- Android 版本：<version>
- APK 版本：<version_name>
- 测试时间：<timestamp>
```

#### ⚠️ 部分符合预期
主要功能实现，但有细节问题。

**报告模板：**
```markdown
## ⚠️ 验证结论：部分实现，存在以下问题

### 已实现 ✅
1. UI 元素存在且可见
2. 基本功能正常

### 待改进 ⚠️
1. 按钮位置偏上，建议调整到屏幕底部 margin-bottom
2. 对话框标题为空，建议添加"提示"
3. 日志中有 1 条 Warning："Database query slow"

### 是否需要修复？
这些问题不影响核心功能，但建议优化用户体验。
```

#### ❌ 不符合预期
核心功能未实现或存在严重问题。

**报告模板：**
```markdown
## ❌ 验证结论：未实现或存在严重问题

### 失败原因
1. UI 检查失败 ❌ - 未找到"退出"按钮
2. 功能验证失败 ❌ - 点击后 App 崩溃

### 错误日志
```
FATAL EXCEPTION: main
Process: com.app, PID: 12345
java.lang.NullPointerException: Attempt to invoke virtual method...
    at com.app.MainActivity.onExitClick(MainActivity.java:156)
```

### 需要修复的问题
1. 按钮未添加到布局文件中
2. onClick 方法中存在空指针异常

### 下一步建议
先修复空指针异常，然后重新验证。
```

### 7.2 证据附件

在报告中提供证据文件：

```bash
# 截图
adb screencap -p /sdcard/screenshot.png
adb pull /sdcard/screenshot.png ./verification_screenshot.png

# UI 结构文件
# 已在前面步骤保存为 ui_dump.xml

# 日志文件
# 已保存为 logcat_output.txt

# 视频录制（可选）
adb shell screenrecord /sdcard/test.mp4
# ... 执行操作 ...
# Ctrl+C 停止
adb pull /sdcard/test.mp4
```

在报告中引用：
```markdown
### 证据文件
- [UI 结构分析](./ui_dump.xml)
- [日志输出](./logcat_output.txt)
- [屏幕截图](./verification_screenshot.png)
```

---

## 第八步：常见场景验证模板

详细的场景示例请参考 `examples/` 目录：

- `examples/01_add_button.md` - 新增 UI 按钮验证
- `examples/02_fix_crash.md` - 崩溃修复验证
- `examples/03_page_jump.md` - 页面跳转验证
- `examples/04_data_display.md` - 数据展示验证
- `examples/05_permission.md` - 权限功能验证

---

## 工具脚本说明

### tools/ui_analyzer.py
解析 UI Dump XML，查找和验证 UI 元素。

**主要功能：**
- 查找指定文字/ID 的控件
- 提取控件属性（位置、可见性、可点击性）
- 计算点击坐标
- 列出所有可交互元素

### tools/log_analyzer.py
分析 logcat 日志，检测崩溃和关键事件。

**主要功能：**
- 崩溃检测（FATAL EXCEPTION）
- 关键字搜索
- 按级别过滤（ERROR、WARN、INFO）
- 按 tag 过滤
- 提取异常堆栈

### tools/verify_workflow.py
整合验证流程的自动化脚本。

**使用方法：**
```bash
python tools/verify_workflow.py \
    --apk app-debug.apk \
    --package com.app \
    --activity MainActivity \
    --check-ui "退出" \
    --check-log "LoginSuccess"
```

---

## 最佳实践

### 1. 验证前必做清单
- ✅ 确认设备连接正常
- ✅ 清空日志缓冲
- ✅ 强制停止旧版本 App
- ✅ 确认验证点清晰明确

### 2. 验证中注意事项
- ⏱️ 操作后等待充分时间（网络请求、动画）
- 📸 关键步骤截图留证
- 📝 日志实时监控，不要错过关键信息
- 🔄 如果结果不确定，重复验证 2-3 次

### 3. 报告撰写原则
- 🎯 结论明确：用户一眼看懂是否改对
- 📋 证据充分：日志、截图、UI 树
- 🔍 问题具体：不说"按钮有问题"，要说"按钮位置偏上 50dp"
- 💡 建议可行：给出下一步行动方向

### 4. 处理不确定情况
如果某些验证点难以自动判断（如"按钮颜色是否好看"），应该：
1. 截图提供作为证据
2. 说明"已实现但需人工确认视觉效果"
3. 不要猜测或主观判断

---

## 限制与注意事项

### 无法验证的场景
- ❌ 复杂的视觉效果（需人工判断美观度）
- ❌ 需要真实网络环境的功能（可以检查日志）
- ❌ 需要第三方服务的功能（如支付、地图）
- ❌ 涉及隐私的操作（如相机、相册）

遇到这些场景时，说明"需要人工确认"。

### 设备限制
- 不同 Android 版本 UI 树结构可能不同
- 不同分辨率坐标需要调整
- 部分系统控件可能无法获取（如系统对话框）

---

## 总结

验证闭环的核心：

```
需求 → 验证点 → 自动化验证 → 明确结论 → 证据支撑
```

使用本 skill 的目标是：
1. 理解需求并提取可验证的检查点
2. 使用 adb + Python 工具自动化验证
3. 基于客观数据（UI 树、日志）给出明确判断
4. 提供充分证据支撑结论

**核心原则：不要猜测，基于数据说话。**
