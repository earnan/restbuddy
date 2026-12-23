# RestBuddy - 多端休息提醒应用

> 状态：现行 ｜ 权威：否 ｜ 更新：2026-05-19

## Context

用户需要一个跨平台应用（**Windows、Mac、Android、iOS**），定时提醒休息，支持自定义上班时间、云端同步、完整统计和可配置提醒方式。

**已确认决策：**
- 框架：Flutter
- 云端同步：坚果云 WebDAV
- 密钥管理：`.env` 文件 + `flutter_dotenv`，`.env` 加入 `.gitignore`
- 应用名称：RestBuddy
- 平台：Windows / macOS / Android / iOS 四端

---

## 技术选型

| 维度 | 选型 | 理由 |
|------|------|------|
| 框架 | Flutter 3.x | 一套代码四端运行 |
| 状态管理 | Riverpod 2.x | 类型安全、可测试、支持异步 |
| 本地数据库 | Isar 3.x | 高性能、原生支持、无需SQL |
| 云端同步 | 坚果云 WebDAV | 国内稳定、免费额度够用、无需开发者账号 |
| 定时器 | workmanager + cron | 各平台后台任务支持 |
| 通知 | flutter_local_notifications | 全平台通知统一API |
| 图表 | fl_chart | 纯Dart实现、无原生依赖 |
| 系统托盘 | tray_manager | Windows/Mac托盘支持 |

---

## 项目结构

```
RestBuddy/
├── lib/
│   ├── main.dart
│   ├── app.dart
│   ├── core/                    # 核心基础设施
│   │   ├── constants/           # 应用常量、API常量
│   │   ├── theme/               # 主题、颜色方案
│   │   └── utils/               # 日期、通知、平台判断工具
│   ├── data/                    # 数据层
│   │   ├── models/              # Isar数据模型
│   │   ├── repositories/        # 仓库实现
│   │   └── sources/             # 本地/远程数据源
│   ├── domain/                  # 领域层
│   │   ├── entities/            # 实体
│   │   ├── usecases/            # 用例
│   │   └── enums/               # 枚举定义
│   ├── presentation/            # 表现层
│   │   ├── screens/             # 主页、设置、统计、休息弹窗
│   │   ├── providers/           # Riverpod Providers
│   │   └── widgets/             # 公共组件
│   ├── services/                # 服务层
│   │   ├── timer_service.dart   # 定时器核心
│   │   ├── notification_service.dart
│   │   ├── audio_service.dart
│   │   ├── tray_service.dart
│   │   ├── sync_service.dart    # 坚果云同步
│   │   └── export_service.dart
│   └── config/                  # 路由、依赖注入
├── assets/
│   ├── sounds/                  # 提醒音效
│   └── images/                  # 图标资源
├── test/
├── pubspec.yaml
└── CLAUDE.md
```

---

## 核心功能设计

### 1. 定时提醒机制
- 支持自定义间隔（15/30/45/60分钟等）
- 多种休息类型：微休息(30s)、短休息(5min)、长休息(15min)
- 仅在设定的上班时间段内触发

### 2. 上班时间配置
- 支持多时间段（如上午9-12点，下午1-6点）
- 按星期几启用/禁用（工作日/周末独立配置）
- 节假日特殊处理（可选）

### 3. 提醒方式（可配置）
- 系统通知（各平台原生通知）
- 自定义声音（多款提醒音可选）
- 弹窗提醒（普通/强制模式）
- 强制模式：全屏弹窗，始终显示"紧急跳过"按钮，但记录为force_skipped状态

### 4. 完整统计
- 每日/周/月统计面板
- 图表展示（柱状图、折线图、饼图）
- 休息完成率、跳过率、中断率
- 按小时分布热力图
- 历史记录列表
- 数据导出（CSV/JSON）

### 5. 云端同步（坚果云 WebDAV）
- 使用坚果云账号 + 应用密码认证
- 数据序列化为 JSON 文件，上传到 `/RestBuddy/` 目录
- 启动时自动下载云端最新数据
- 修改后自动上传更新
- 冲突解决：基于文件修改时间，本地优先

### 6. 平台特定功能
- **Windows/Mac**: 系统托盘、最小化到托盘、开机自启
- **Android**: 前台服务保活、电池优化白名单引导
- **iOS**: BGTaskScheduler后台任务、通知权限引导、Live Activity（可选）

---

## 数据模型

### UserSettings (Isar Collection)
```
- reminderIntervalMinutes: int
- restTypes: List<RestTypeConfig>  (名称/时长/是否启用)
- enableNotification/sound/popup/forceMode: bool
- soundName: String
- schedules: List<WorkSchedule>  (标签/开始时间/结束时间/活跃日)
- lastSyncAt: DateTime  (最后同步时间)
```

### RestRecord (Isar Collection)
```
- restType, durationSeconds, actualDurationSeconds
- startTime, endTime
- status: completed/skipped/force_skipped/interrupted
- createdAt: DateTime
```
注：`force_skipped` 表示强制模式下用户紧急跳过，统计中标红显示

### DailyStatistics (Isar Collection)
```
- date, totalRestCount, completedCount, skippedCount
- totalRestSeconds, workSeconds, completionRate
- hourlyRestCounts: List<int>[24]
```

### 坚果云 WebDAV 文件结构
```
/RestBuddy/
├── settings.json          # 用户设置
├── records/
│   ├── 2026-05.json      # 按月存储的休息记录
│   └── 2026-06.json
└── statistics/
    ├── 2026-05.json      # 按月存储的统计数据
    └── 2026-06.json
```

---

## 关键实现要点

### 密钥管理 (.env)
```
# .env (加入.gitignore)
JIANGUOYUN_USERNAME=your_email@example.com
JIANGUOYUN_PASSWORD=your_app_password
```
注：坚果云应用密码在"账户设置 → 安全选项 → 第三方应用管理"中生成

### 定时器服务
- **Android**: WorkManager + 前台服务保活
- **iOS**: BGTaskScheduler + 后台App刷新权限引导
- **Windows/Mac**: 常驻后台 + 系统托盘

### 通知服务
- **Android**: `fullScreenIntent` 用于强制模式弹窗
- **iOS**: 前台通知 + `UNUserNotificationCenter` 权限引导
- **桌面端**: 系统原生通知（Windows Toast / macOS Notification Center）

### 同步策略（坚果云 WebDAV）
- **离线优先**：所有操作先写本地Isar
- **启动同步**：应用启动时检查云端，下载最新数据
- **修改同步**：设置或记录变更后，延迟2秒上传（避免频繁写入）
- **冲突解决**：基于文件修改时间，本地优先（简单可靠）
- **增量同步**：记录按月分文件，只同步有变更的月份

### WebDAV 同步流程
```
1. 应用启动
   ↓
2. 检查网络连接
   ↓
3. 读取云端 settings.json 的 lastModified
   ↓
4. 比较本地 lastSyncAt
   ↓
5. 如果云端更新 → 下载并合并到本地
   ↓
6. 如果本地更新 → 上传到云端
   ↓
7. 完成同步，更新 lastSyncAt
```

### 平台后台任务可靠性对比
| 平台 | 可靠性 | 保活策略 |
|------|--------|----------|
| Windows | 高 | 常驻进程，无系统限制 |
| macOS | 中高 | 常驻进程 + App Nap豁免 |
| Android | 中 | 前台服务 + 电池优化白名单 |
| iOS | 低-中 | BGTaskScheduler + 推送通知兜底 |

---

## 依赖清单

```yaml
dependencies:
  flutter_riverpod: ^2.4.0
  go_router: ^12.0.0
  isar: ^3.1.0 + isar_flutter_libs
  webdav_client: ^2.0.0        # 坚果云 WebDAV 同步
  flutter_local_notifications: ^16.0.0
  audioplayers: ^5.0.0
  workmanager: ^0.5.0
  tray_manager: ^0.2.0
  window_manager: ^0.3.0
  launch_at_startup: ^0.2.0
  fl_chart: ^0.65.0
  csv: ^5.1.0
  share_plus: ^7.2.0
  permission_handler: ^11.0.0
  flutter_dotenv: ^5.1.0       # .env密钥管理
  app_badge: ^1.1.0            # iOS角标
  connectivity_plus: ^5.0.0   # 网络状态检测
```

---

## 开发阶段

| 阶段 | 内容 | 预估工时 |
|------|------|----------|
| 1. 基础框架 | Flutter项目初始化、目录结构、Isar配置、Riverpod、路由、主题、.env配置 | 1周 |
| 2. 核心功能 | 主界面、定时器服务、通知服务、休息弹窗、设置界面、工作时间配置 | 2周 |
| 3. 统计功能 | 统计计算、图表（周/月/年）、历史记录、数据导出CSV/JSON | 1周 |
| 4. 平台适配 | Windows/Mac系统托盘、Android前台服务、iOS BGTask、开机自启 | 1.5周 |
| 5. 云端同步 | 坚果云配置、WebDAV同步、冲突解决、离线支持 | 1周 |
| 6. 测试优化 | 单元/集成测试、四端真机测试、性能优化、打包发布 | 1周 |

---

## 待办事项（开发前准备）

1. **提醒音效**：准备3-5款免费商用提醒音（柔和铃声、自然音、钢琴音等）
2. **坚果云账号**：注册坚果云账号，开启WebDAV功能，生成应用密码
3. **iOS开发者账号**：开发调试不需要，发布时再申请（$99/年）
4. **强制模式**：始终显示"紧急跳过"按钮，记录为force_skipped状态，统计中标红显示

---

## 验证方式

1. `flutter run -d windows` / `flutter run -d macos` / `flutter run -d android` / `flutter run -d ios` 分别测试四端
2. 设置不同提醒间隔（15min/30min/60min），验证通知是否按时弹出
3. 配置多个工作时间段（如9-12点、14-18点），验证非工作时间不触发提醒
4. 测试强制模式弹窗的倒计时和跳过逻辑
5. 验证统计图表数据与实际休息记录一致
6. 测试坚果云同步：一端修改设置，另一端启动后自动同步
7. Android: 锁屏/后台状态下通知是否正常
8. iOS: 后台App刷新关闭时的降级处理、通知权限拒绝后的提示
9. 桌面端: 关闭窗口后托盘是否正常、开机自启是否生效

---

## 坚果云配置步骤

### 1. 注册坚果云账号
- 访问 https://www.jianguoyun.com
- 注册个人账号（免费版足够）

### 2. 开启 WebDAV
- 登录后进入"账户设置"
- 选择"安全选项"
- 找到"第三方应用管理"
- 点击"添加应用密码"
- 输入应用名称（如"RestBuddy"）
- 生成的应用密码保存到 `.env` 文件

### 3. WebDAV 连接信息
```
服务器: https://dav.jianguoyun.com/dav/
端口: 443 (HTTPS)
用户名: 你的坚果云邮箱
密码: 生成的应用密码（不是登录密码）
```

### 4. 测试连接
使用 curl 测试 WebDAV 连接：
```bash
curl -u "email:app_password" https://dav.jianguoyun.com/dav/ -X PROPFIND
```
