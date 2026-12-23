# Claude Code 开发指南

> 状态：现行 ｜ 权威：否 ｜ 更新：2026-05-19
> 使用 Claude Code (CC) 开发桌面应用的实战经验总结

## 目录

- [项目初始化](#项目初始化)
- [开发流程](#开发流程)
- [代码修改规范](#代码修改规范)
- [Flutter 开发要点](#flutter-开发要点)
- [打包发布](#打包发布)
- [Git 与 GitHub](#git-与-github)
- [文档维护](#文档维护)
- [常用命令速查](#常用命令速查)

---

## 项目初始化

### 1. 创建 CLAUDE.md

每个项目根目录必须有 `CLAUDE.md`，这是 AI 协作的核心文件：

```markdown
# 项目名称

## 项目概述
一句话说明项目是什么

## 技术栈
- 框架: xxx
- 状态管理: xxx
- 数据库: xxx

## 目录结构
用树状图说明关键目录

## 核心功能
列出主要功能点

## 开发规范
代码风格、命名规则等

## 构建命令
常用的开发/构建命令

## 已确认决策
记录重要的技术决策
```

### 2. 目录结构约定

```
项目根目录/
├── CLAUDE.md          # AI 协作规则（必须）
├── README.md          # 项目说明（必须）
├── docs/              # 文档目录（可选）
├── .gitignore         # Git 忽略规则
├── src/ 或 lib/       # 源代码
└── ...
```

---

## 开发流程

### 标准流程

```
需求分析 → 任务拆分 → 代码实现 → 测试验证 → 打包发布
```

### 1. 需求分析

向 CC 描述需求时，尽量具体：
- ❌ "做个休息提醒软件"
- ✅ "做一个 Flutter 桌面应用，定时提醒休息，到时间显示全屏屏保，有跳过按钮，播放5秒音效"

### 2. 任务拆分

使用 `TaskCreate` 跟踪复杂任务：

```markdown
任务示例：
1. 创建全屏休息屏保页面
2. 修改 home_screen 触发屏保
3. 确保音效正确播放
```

CC 会自动管理任务状态（pending → in_progress → completed）

### 3. 代码实现

**让 CC 先理解现有代码**：
- "先看看项目结构"
- "读一下 xxx 文件"
- "搜索一下哪里用了 yyy"

**给出明确的修改指令**：
- "在 xxx 文件的 yyy 方法中添加 zzz"
- "创建新文件 xxx，实现 yyy 功能"

### 4. 测试验证

```bash
# Flutter 代码分析
flutter analyze

# 运行测试
flutter test

# 手动测试
flutter run -d windows
```

### 5. 打包发布

详见 [打包发布](#打包发布) 章节

---

## 代码修改规范

### 修改前

1. **先读取文件**：CC 必须先 Read 文件才能 Edit
2. **理解上下文**：了解文件在整个项目中的位置和作用
3. **备份重要代码**：复杂修改前可以先 commit 当前状态

### 修改中

1. **小步修改**：每次只改一个功能点
2. **保持一致**：遵循项目现有的代码风格
3. **及时保存**：修改后立即验证

### 修改后

1. **运行代码分析**：`flutter analyze` 或对应的 linter
2. **手动测试**：确保功能正常工作
3. **提交代码**：写清楚的 commit message

### Commit 规范

使用 Conventional Commits 格式：

```
feat: 新功能
fix: 修复 bug
refactor: 重构（无功能变更）
docs: 文档更新
chore: 杂务（配置、构建等）
```

**必须添加 Co-authored-by**（让 CC 成为 Contributor）：

```bash
git commit -m "$(cat <<'EOF'
feat: 新增 xxx 功能

简要说明变更内容

Co-Authored-By: Claude <noreply@anthropic.com>
EOF
)"
```

---

## Flutter 开发要点

### 状态管理（Riverpod）

```dart
// 定义 Provider
final settingsProvider = StateNotifierProvider<SettingsNotifier, AppSettings>((ref) {
  return SettingsNotifier();
});

// 在 Widget 中使用
class MyWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final settings = ref.watch(settingsProvider);
    // ...
  }
}
```

### 音频播放（audioplayers）

```dart
import 'package:audioplayers/audioplayers.dart';

class AudioService {
  static AudioPlayer? _player;

  static Future<void> playSound(String fileName) async {
    _player?.dispose();
    _player = AudioPlayer();
    await _player!.play(AssetSource('sounds/$fileName'));
  }

  static Future<void> stop() async {
    await _player?.stop();
  }
}
```

**注意事项**：
- 每次播放创建新实例，避免状态问题
- 音效文件放在 `assets/sounds/` 目录
- 在 `pubspec.yaml` 中声明 assets

### 窗口管理（window_manager）

```dart
import 'package:window_manager/window_manager.dart';

// 全屏显示
await windowManager.setFullScreen(true);
await windowManager.setAlwaysOnTop(true);
await windowManager.setSkipTaskbar(true);

// 退出全屏
await windowManager.setFullScreen(false);
await windowManager.setAlwaysOnTop(false);
await windowManager.setSkipTaskbar(false);
```

### Isar 数据库

```dart
@collection
class UserSettings {
  Id id = Isar.autoIncrement;
  late String name;
  late int value;
}

// 代码生成
// dart run build_runner build --delete-conflicting-outputs
```

### 常见问题

**问题 1：音效不播放**
- 检查音效文件是否存在
- 确认 `pubspec.yaml` 中声明了 assets
- 尝试每次播放创建新的 AudioPlayer 实例

**问题 2：窗口无法置顶**
- 确认使用了 `window_manager` 插件
- 检查是否有其他窗口抢占焦点

**问题 3：Isar 数据库错误**
- 修改 model 后必须运行 `build_runner`
- 检查 `.g.dart` 文件是否生成

---

## 打包发布

### Flutter 构建

```bash
# Windows 便携版
flutter build windows --release

# 输出位置
# build/windows/x64/runner/Release/
```

### 创建安装程序（Inno Setup）

**安装 Inno Setup**：
```bash
winget install --id JRSoftware.InnoSetup -e
```

**创建脚本 `installer.iss`**：
```ini
[Setup]
AppName=MyApp
AppVersion=1.0.0
DefaultDirName={pf}\MyApp
OutputDir=.\output
OutputBaseFilename=MyApp-Setup
Compression=lzma2
SolidCompression=yes

[Files]
Source: "build\windows\x64\runner\Release\*"; DestDir: "{app}"; Flags: ignoreversion recursesubdirs

[Icons]
Name: "{group}\MyApp"; Filename: "{app}\myapp.exe"
Name: "{autodesktop}\MyApp"; Filename: "{app}\myapp.exe"; Tasks: desktopicon

[Tasks]
Name: "desktopicon"; Description: "创建桌面快捷方式"
```

**编译安装程序**：
```bash
# 找到 ISCC.exe 路径
where ISCC

# 编译
"C:\Users\xxx\AppData\Local\Programs\Inno Setup 6\ISCC.exe" installer.iss
```

### 打包成 ZIP

```powershell
# PowerShell
Compress-Archive -Path 'Release\*' -DestinationPath 'MyApp-Portable.zip' -Force
```

---

## Git 与 GitHub

### .gitignore 规范

```gitignore
# 构建产物（不提交，上传到 Release）
*.exe
*.msi
*.dmg
build/
dist/

# IDE 配置
.idea/
.vscode/

# 环境变量（密钥）
.env
*.env

# 依赖和缓存
node_modules/
.dart_tool/
pubspec.lock
```

### 代码与产物分离

**原则**：源代码在 git 仓库，构建产物在 GitHub Release

**不要**：
- ❌ 把 .exe 文件提交到代码仓库
- ❌ 把 build/ 目录提交到代码仓库

**应该**：
- ✅ 代码仓库只包含源代码和配置
- ✅ 构建产物上传到 GitHub Release

### GitHub Release 管理

```bash
# 创建 Release 并上传资产
gh release create v1.0.0 \
  --title "Release Title" \
  --notes "Release notes" \
  path/to/Setup.exe \
  path/to/Portable.zip

# 查看 Release
gh release view v1.0.0
gh release list

# 删除 Release
gh release delete v1.0.0 --yes

# 上传资产到已有 Release
gh release upload v1.0.0 path/to/file.zip
```

### Release Notes 模板

```markdown
## 版本号 - 发布日期

### 功能特性
- 功能 1
- 功能 2

### 下载说明
- **MyApp-Setup.exe** - Windows 安装程序（推荐）
- **MyApp-Portable.zip** - Windows 便携版（解压即用）

### 系统要求
- Windows 10/11 (64位)
```

---

## 文档维护

### 使用 neat-freak 技能

定期同步文档和代码：

```
/neat
```

neat-freak 会：
1. 检查 CLAUDE.md 和代码是否一致
2. 清理过期的文档内容
3. 合并重复的信息
4. 删除废弃的记录

### CLAUDE.md 更新原则

**应该写入 CLAUDE.md 的**：
- 项目结构和目录说明
- 开发规范和约定
- 构建和部署命令
- 重要的技术决策
- 踩坑警示

**不应该写入 CLAUDE.md 的**：
- 历史变更记录（用 git log）
- 详细的实现说明（用 docs/）
- 单次 bug 修复记录

### README.md 更新原则

README.md 面向**外部用户**，包含：
- 项目简介和功能特性
- 安装和使用说明
- 截图和演示
- 贡献指南

---

## 常用命令速查

### Flutter

```bash
# 开发运行
flutter run -d windows

# 代码生成
dart run build_runner build --delete-conflicting-outputs

# 代码分析
flutter analyze

# 构建发布
flutter build windows --release
```

### Git

```bash
# 查看状态
git status

# 添加文件
git add <file>

# 提交
git commit -m "feat: xxx"

# 推送
git push origin master

# 查看日志
git log --oneline -10
```

### GitHub CLI

```bash
# 查看认证状态
gh auth status

# 创建 Release
gh release create v1.0.0 --title "xxx" --notes "yyy" file.zip

# 查看 Release
gh release view v1.0.0

# 列出 Issues
gh issue list

# 创建 Issue
gh issue create --title "xxx" --body "yyy"
```

### Inno Setup

```bash
# 编译安装程序
"C:\Users\xxx\AppData\Local\Programs\Inno Setup 6\ISCC.exe" installer.iss
```

---

## 经验教训

### 1. 音频播放

- 每次播放创建新的 AudioPlayer 实例
- 避免复杂的 ReleaseMode 状态管理
- 音效文件要放在正确的位置

### 2. 窗口管理

- 全屏覆盖需要 setFullScreen + setAlwaysOnTop
- 退出全屏时要恢复所有设置
- 注意任务栏图标的显示/隐藏

### 3. 数据库

- 修改 model 后必须运行 build_runner
- .g.dart 文件是自动生成的，不要手动修改
- 数据库迁移需要特殊处理

### 4. 打包发布

- 构建产物不要提交到代码仓库
- 使用 GitHub Release 分发安装包
- 便携版打包成 ZIP 更方便下载

### 5. 文档维护

- CLAUDE.md 是给 AI 看的规则手册
- README.md 是给用户看的说明文档
- 定期使用 neat-freak 同步文档

---

## 参考资源

- [Flutter 官方文档](https://flutter.dev/docs)
- [Riverpod 文档](https://riverpod.dev/)
- [Isar 文档](https://isar.dev/)
- [Inno Setup 文档](https://jrsoftware.org/ishelp/)
- [GitHub CLI 文档](https://cli.github.com/manual/)
- [Conventional Commits](https://www.conventionalcommits.org/)

---

*最后更新：2026-05-19*
