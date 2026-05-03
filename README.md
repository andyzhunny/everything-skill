# EverythingCSharp — NTFS USN Journal 超高速文件搜索引擎

> 基于 voidtools [Everything](https://www.voidtools.com/) 原理的 C# 实现。
> 通过直接读取 NTFS USN Journal，毫秒级枚举整个磁盘文件，比 `Directory.GetFiles()` 快 **100x+**。

[![.NET Framework](https://img.shields.io/badge/.NET-4.0-blue)](https://dotnet.microsoft.com/)
[![Platform](https://img.shields.io/badge/platform-Windows%20x86-lightgrey)](https://github.com/andyzhunny/everything-skill)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

---

## 📋 目录

- [快速开始](#-快速开始)
- [技术原理](#-技术原理)
- [API 使用指南](#-api-使用指南)
- [高级用法](#-高级用法)
- [构建指南](#-构建指南)
- [项目架构](#-项目架构)
- [常见问题](#-常见问题)
- [许可证](#-许可证)

---

## 🚀 快速开始

### 一行代码枚举全盘文件

```csharp
using QueryEngine;

// 获取所有 NTFS 固定磁盘上的所有文件
List<FileAndDirectoryEntry> allFiles = Engine.GetAllFilesAndDirectories();
```

### 带关键词搜索

```csharp
string keyword = "report";
var results = allFiles
    .Where(f => f.FileName.Contains(keyword, StringComparison.OrdinalIgnoreCase))
    .OrderBy(f => f.FileName)
    .ToList();
```

### 按类型过滤

```csharp
var pdfFiles = allFiles
    .Where(f => f.FileName.EndsWith(".pdf", StringComparison.OrdinalIgnoreCase))
    .ToList();
```

就是这么简单。**首次扫描耗时约 2-10 秒（取决于磁盘大小），之后所有搜索都是毫秒级内存操作。**

---

## 🔬 技术原理

### 传统文件搜索 vs EverythingCSharp

| 方法 | 速度 | 原理 |
|------|------|------|
| `Directory.GetFiles()` 递归 | **慢**（数分钟） | 逐层访问目录结构，每次 IO 调用都要等待磁盘响应 |
| **EverythingCSharp** | **极快**（数秒） | 直接从 NTFS MFT 读取，**零文件系统调用** |

### 核心概念：NTFS USN Journal

USN Journal（更新序列号日志）是 NTFS 文件系统的底层特性，它会**记录卷上所有文件的每次变更**——创建、删除、修改、重命名等。每个 NTFS 卷都维护一个独立的 USN Journal。

```
┌──────────────────────────────────────────┐
│          NTFS Volume (C:)                │
│                                          │
│  ┌────────────────────────────────────┐  │
│  │      USN Journal (日志)            │  │
│  │  ┌──────┬──────┬──────┬────────┐  │  │
│  │  │创建   │修改   │删除   │重命名  │  │  │
│  │  │fileA  │fileB  │fileC  │fileD   │  │  │
│  │  └──────┴──────┴──────┴────────┘  │  │
│  └────────────────────────────────────┘  │
│                                          │
│  ┌────────────────────────────────────┐  │
│  │  MFT (Master File Table)          │  │
│  │  每个文件/目录 → 唯一 FRN         │  │
│  └────────────────────────────────────┘  │
└──────────────────────────────────────────┘
```

**关键优势**：USN Journal 可以直接通过 `DeviceIoControl` 访问，不需要经过文件系统路径解析——这意味着**不需要遍历目录树，直接从底层数据库读取所有文件记录**。

### 路径解析技巧：文件引用号反向查找

传统遍历需要递归访问每个子目录，EverythingCSharp 使用更聪明的方式：

1. 从 USN Journal 获取所有目录条目（含 FileReferenceNumber 和 ParentFileReferenceNumber）
2. 构建字典：`FRN → {ParentFRN, FileName}`
3. 对每个条目，沿 ParentFRN 向上追溯到根目录
4. 根目录的 FRN 是固定值 `0x5000000000005`

```
示例流程：C:\Users\Alice\Documents\report.docx
  ↓
获取 report.docx 的 ParentFRN → 查表得 Documents
获取 Documents 的 ParentFRN → 查表得 Alice
获取 Alice 的 ParentFRN → 查表得 Users
获取 Users 的 ParentFRN → 查表得 C:\ (0x5000000000005)
```

**纯内存计算，O(n) 时间复杂度，不需要任何文件系统 IO 调用。**

### Win32 API 调用栈

```
你的代码
    ↓
Engine.GetAllFilesAndDirectories()     ← QueryEngine 层
    ↓
UsnOperator.GetEntries()                ← UsnOperation 层
    ↓
CreateFile(\\.\C:)                      ← 打开卷句柄
DeviceIoControl(FSCTL_QUERY_USN_JOURNAL) ← 查询 Journal 状态
DeviceIoControl(FSCTL_ENUM_USN_DATA)     ← 枚举所有 USN 记录
    ↓
kernel32.dll                            ← Windows API
```

---

## 📖 API 使用指南

### FileAndDirectoryEntry 模型

```csharp
public class FileAndDirectoryEntry
{
    public ulong FileReferenceNumber { get; }       // 文件在 MFT 中的唯一 ID
    public ulong ParentFileReferenceNumber { get; } // 父目录的 MFT 引用号
    public string FileName { get; }                 // 文件名（不含路径）
    public string Path { get; }                     // 父目录路径
    public string FullFileName { get; }             // 完整路径（Path + \ + FileName）
    public bool IsFolder { get; }                   // 是否为目录
}
```

### 全部 API 一览

| API | 所属类 | 描述 |
|-----|--------|------|
| `Engine.GetAllFilesAndDirectories()` | `QueryEngine.Engine` | 枚举所有 NTFS 固定磁盘上的所有文件 |
| `Engine.GetAllFixedNtfsDrives()` | `QueryEngine.Engine` | 获取所有 NTFS 固定磁盘列表 |
| `UsnOperator(DriveInfo)` | `UsnOperation.UsnOperator` | 构造 USN 操作器（指定磁盘） |
| `operator.GetEntries()` | `UsnOperation.UsnOperator` | 获取磁盘上的所有 USN 条目 |
| `operator.GetUsnJournal()` | `UsnOperation.UsnOperator` | 查询 USN Journal 元数据 |
| `operator.CreateUsnJournal()` | `UsnOperation.UsnOperator` | 创建 USN Journal（如不存在） |

---

## 🔧 高级用法

### 直接操作 USN Journal（增量监控）

如果需要**增量监控文件变更**（而不是每次全量枚举）：

```csharp
using System.IO;
using UsnOperation;

DriveInfo drive = new DriveInfo("C");
using (var usnOp = new UsnOperator(drive))
{
    // 查询 Journal 状态
    UsnJournalData journalData = usnOp.GetUsnJournal();
    Console.WriteLine($"Journal ID: {journalData.UsnJournalID}");
    Console.WriteLine($"Next USN: {journalData.NextUsn}");

    // 枚举所有 USN 条目
    List<UsnEntry> entries = usnOp.GetEntries();
}
```

**增量监控思路**：保存 `NextUsn` 值，下次读取时从该位置开始，只获取新增的变更记录。

### 解析变更原因

```csharp
UsnReasonCode reason = (UsnReasonCode)usnEntry.Reason;

if (reason.HasFlag(UsnReasonCode.USN_REASON_FILE_CREATE))
    Console.WriteLine("文件被创建");
if (reason.HasFlag(UsnReasonCode.USN_REASON_FILE_DELETE))
    Console.WriteLine("文件被删除");
if (reason.HasFlag(UsnReasonCode.USN_REASON_CLOSE))
    Console.WriteLine("文件被关闭（内容已写入）");
```

### WinForms 搜索界面

项目自带一个完整的 WinForms 搜索界面：

```csharp
// 启动时一次性加载
this.entries = Engine.GetAllFilesAndDirectories();

// 500ms 防抖 + 实时过滤
string filter = txtFilter.Text.Trim().ToUpper();
var filtered = this.entries
    .Where(f => f.FileName.ToUpper().Contains(filter))
    .OrderBy(f => f.FileName)
    .ToList();

// 绑定到 DataGridView
dgvResult.DataSource = filtered;
```

---

## 🛠 构建指南

### 环境要求

- **操作系统**：Windows（需 NTFS 文件系统）
- **.NET 版本**：.NET Framework 4.0 或更高
- **权限**：需以**管理员身份**运行（用于访问卷的原始句柄）
- **平台**：x86（32位）

### 构建命令

```bash
# 使用 Visual Studio 2010+ 打开解决方案
# 或命令行：
msbuild EverythingCSharp.sln /p:Configuration=Release /p:Platform=x86

# 运行 WinForms 图形界面
WinFormUI\bin\Release\WinFormUI.exe

# 运行控制台版本（仅枚举并计数）
USNJournalConsole\bin\Release\USNJournalConsole.exe
```

### 项目依赖

```
WinFormUI (WinForms 搜索界面)
    └── QueryEngine (文件索引引擎)
         └── UsnOperation (USN Journal 操作抽象)
              └── PInvoke (Win32 P/Invoke 声明)
```

---

## 🏗 项目架构

```
EverythingCSharp/
├── PInvoke/               # 最底层 — Win32 API P/Invoke 声明
│   └── Win32/
│       ├── Win32Api.cs    # CreateFile, DeviceIoControl, ReadFile 等
│       ├── Constants/     # Win32 常量
│       └── Structures/    # USN_JOURNAL_DATA, MFT_ENUM_DATA, USN_RECORD_V2 等
├── UsnOperation/          # 第二层 — USN Journal 操作抽象
│   ├── UsnOperator.cs     # 核心操作类（查询/枚举/创建 Journal）
│   ├── UsnEntry.cs        # USN 条目数据模型
│   └── UsnControlCode.cs  # FSCTL 控制码定义
├── QueryEngine/           # 第三层 — 文件索引引擎
│   ├── Engine.cs          # 公开 API（全盘枚举 + 路径解析）
│   └── FileAndDirectoryEntry.cs  # 搜索结果模型
├── WinFormUI/             # 第四层 — WinForms 图形搜索界面
│   └── MainForm.cs        # 搜索 UI（防抖过滤 + 结果展示）
└── USNJournalConsole/     # 控制台演示程序
    └── Program.cs         # 简单枚举计时器
```

---

## ❓ 常见问题

### Q: 为什么需要管理员权限？
因为要调用 `CreateFile(\\.\C:)` 直接打开卷的原始句柄，这需要管理员权限。

### Q: 为什么只支持 Windows？
NTFS USN Journal 是 Windows NTFS 文件系统的专有特性，Linux/macOS 不支持。

### Q: 首次扫描很慢？
首次全量扫描大约 2-10 秒（取决于磁盘大小和文件数量），之后所有搜索都是纯内存操作，毫秒级响应。

### Q: 能监控文件实时变更吗？
当前实现是全量枚举模式。如需实时增量监控，请使用 `FSCTL_READ_USN_JOURNAL` 替代 `FSCTL_ENUM_USN_DATA`，代码中有完整模式可参考。

### Q: 支持 .NET Core/.NET 5+ 吗？
目前基于 .NET Framework 4.0。如需移植到 .NET Core/5+，主要需要调整 P/Invoke 声明和项目文件。

---

## 📄 许可证

本项目基于 MIT 许可证开源。源码最初托管于 CodePlex（2013 年），现归档于此供学习和参考。

---

> **参考链接**
> - [voidtools Everything](https://www.voidtools.com/) — 原版 Everything 搜索引擎
> - [NTFS USN Journal (Microsoft Docs)](https://docs.microsoft.com/en-us/windows/win32/fileio/change-journals)
> - [FSCTL_ENUM_USN_DATA](https://docs.microsoft.com/en-us/windows/win32/api/winioctl/ni-winioctl-fsctl_enum_usn_data)
