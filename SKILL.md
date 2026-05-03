---
name: everything
description: "EverythingCSharp — 基于 NTFS USN Journal 的超高速文件搜索引擎 (C# .NET 4.0)。使用当用户提到: Everything搜索、NTFS文件索引、USN Journal、快速文件搜索、DeviceIoControl FSCTL、MFT枚举、文件秒搜、类Everything工具。覆盖: NTFS USN Journal 原理、C# P/Invoke DeviceIoControl、文件索引引擎使用、增量文件变更监控、WinForms搜索UI。"
version: 1.0
agent_created: true
---

# EverythingCSharp — NTFS USN Journal 文件搜索引擎

基于 Everything (voidtools) 原理的 C# 实现。通过直接读取 NTFS USN Journal (Update Sequence Number)，在毫秒级别枚举整个磁盘的所有文件，无需传统文件系统遍历。

## 架构总览 (4层分层架构)

```
┌──────────────────────────────────────┐
│  WinFormUI  (WinForms 图形搜索界面)   │  ← 用户交互层
│  USNJournalConsole (控制台演示)       │  ← 演示层
├──────────────────────────────────────┤
│  QueryEngine  (文件索引引擎)          │  ← 业务逻辑层
├──────────────────────────────────────┤
│  UsnOperation (USN Journal 操作)     │  ← 抽象层
├──────────────────────────────────────┤
│  PInvoke   (Win32 P/Invoke 声明)     │  ← 底层 API 层
└──────────────────────────────────────┘
```

## 核心概念：什么是 USN Journal？

USN Journal 是 NTFS 文件系统的一个特性，记录了对卷上所有文件的**每次更改**（创建、删除、修改、重命名等）。每个卷有独立的 USN Journal。

**关键优势**：读取 USN Journal 比 `Directory.GetFiles()` 递归遍历快几个数量级——因为它直接从 MFT (Master File Table) 读取，无需文件系统路径解析。

### 关键数据结构

| 结构 | 用途 |
|------|------|
| `USN_JOURNAL_DATA` | 查询 Journal 元数据（Journal ID、USN 范围） |
| `MFT_ENUM_DATA` | 枚举 MFT 条目的起止 USN 范围 |
| `USN_RECORD_V2` | 单个文件/目录的 USN 记录（文件名、父目录引用号、属性等） |
| `CREATE_USN_JOURNAL_DATA` | 创建 Journal 时的参数 |

### 关键 FSCTL 控制码

| FSCTL | 代码 | 用途 |
|-------|------|------|
| `FSCTL_QUERY_USN_JOURNAL` | 61 | 查询当前 USN Journal 状态 |
| `FSCTL_ENUM_USN_DATA` | 44 | 枚举指定 USN 范围内的所有记录 |
| `FSCTL_CREATE_USN_JOURNAL` | 57 | 在卷上创建 USN Journal |
| `FSCTL_READ_USN_JOURNAL` | 46 | 读取 USN Journal 中的变更记录 |
| `FSCTL_DELETE_USN_JOURNAL` | 62 | 删除 USN Journal |

---

## 快速使用：一行代码枚举全盘文件

```csharp
using QueryEngine;

// 获取所有固定 NTFS 磁盘上的所有文件和目录
List<FileAndDirectoryEntry> allFiles = Engine.GetAllFilesAndDirectories();
```

### FileAndDirectoryEntry 模型

```csharp
public class FileAndDirectoryEntry
{
    public ulong FileReferenceNumber { get; }      // 文件在 MFT 中的唯一引用号
    public ulong ParentFileReferenceNumber { get; } // 父目录的引用号
    public string FileName { get; }                 // 文件名（不含路径）
    public string Path { get; }                     // 父目录路径
    public string FullFileName { get; }             // 完整路径 = Path + "\\" + FileName
    public bool IsFolder { get; }                   // 是否为目录
}
```

### 搜索文件示例

```csharp
// 枚举所有文件
var allFiles = Engine.GetAllFilesAndDirectories();

// 按文件名搜索（区分大小写、子串匹配）
string keyword = "report";
var results = allFiles
    .Where(f => f.FileName.ToUpper().Contains(keyword.ToUpper()))
    .OrderBy(f => f.FileName)
    .ToList();

// 按类型过滤
var pdfFiles = allFiles
    .Where(f => f.FileName.EndsWith(".pdf", StringComparison.OrdinalIgnoreCase))
    .ToList();

// 按目录过滤
var desktopFiles = allFiles
    .Where(f => f.Path.StartsWith(@"C:\Users\", StringComparison.OrdinalIgnoreCase))
    .ToList();
```

---

## 高级用法：直接操作 USN Journal

如果你需要增量监控文件变更（而不是全量枚举），可以直接使用 `UsnOperator`：

```csharp
using System.IO;
using UsnOperation;

// 打开一个 NTFS 卷
DriveInfo drive = new DriveInfo("C");
using (var usnOp = new UsnOperator(drive))
{
    // 查询 Journal 状态
    UsnJournalData journalData = usnOp.GetUsnJournal();
    Console.WriteLine($"Journal ID: {journalData.UsnJournalID}");
    Console.WriteLine($"Next USN: {journalData.NextUsn}");

    // 枚举所有 USN 条目
    List<UsnEntry> entries = usnOp.GetEntries();

    // 增量读取后续变更（保存 NextUsn，下次从该位置开始）
    // 下次调用时设置 mftEnumData.LowUsn = 上次记录的 NextUsn
}
```

### UsnEntry 字段

```csharp
public class UsnEntry
{
    public uint RecordLength { get; }
    public ulong FileReferenceNumber { get; }
    public ulong ParentFileReferenceNumber { get; }  // 0x5000000000005 = 根目录
    public long Usn { get; }
    public uint Reason { get; }                        // 用 UsnReasonCode 解释
    public uint FileAttributes { get; }
    public int FileNameLength { get; }
    public int FileNameOffset { get; }
    public string FileName { get; }
    public bool IsFolder { get; }                      // FileAttributes & FILE_ATTRIBUTE_DIRECTORY
}
```

### 用 UsnReasonCode 解释变更原因

```csharp
UsnReasonCode reason = (UsnReasonCode)usnEntry.Reason;

if (reason.HasFlag(UsnReasonCode.USN_REASON_FILE_CREATE))
    Console.WriteLine("文件被创建");
if (reason.HasFlag(UsnReasonCode.USN_REASON_FILE_DELETE))
    Console.WriteLine("文件被删除");
if (reason.HasFlag(UsnReasonCode.USN_REASON_RENAME_OLD_NAME))
    Console.WriteLine("文件被重命名（旧名）");
```

---

## USN 路径解析原理（核心技巧）

`Engine.GetFolderPath()` 不使用递归文件系统遍历，而使用**文件引用号反向查找**：

1. 从所有 USN 条目中分离出目录条目
2. 构建字典：`FileReferenceNumber → FrnFilePath(FRN, ParentFRN, FileName)`
3. 对每个条目，沿 `ParentFileReferenceNumber` 向上追溯到根目录
4. 根目录的 FRN 是固定值 `0x5000000000005`

```
示例路径解析流程：
C:\Users\Alice\Documents\report.docx
  ↓
Documents.FRN → Alice.FRN → Users.FRN → C: (root FRN = 0x5000000000005)
```

这种方式的优势：**不需要文件系统调用，纯内存计算，O(n) 时间复杂度**。

---

## 增量文件变更监控模式

利用 `FSCTL_READ_USN_JOURNAL`（不同于 `FSCTL_ENUM_USN_DATA`）可以只读取自上次检查以来的增量变更：

```csharp
// 伪代码思路
long lastReadUsn = savedLastUsn; // 从持久化存储读取

READ_USN_JOURNAL_DATA readData = new READ_USN_JOURNAL_DATA();
readData.StartUsn = lastReadUsn;
readData.ReasonMask = 0xFFFFFFFF;    // 监听所有变更
readData.ReturnOnlyOnClose = 1;      // 只在文件关闭时记录
readData.Timeout = 0;
readData.bytesToWaitFor = 0;
readData.UsnJournalId = journalId;

// 调用 FSCTL_READ_USN_JOURNAL 获取增量
// 处理每个 USN_RECORD_V2，判断 Reason 字段
```

---

## 从原始数据构建 UsnOperator

```csharp
using System.IO;
using UsnOperation;
using PInvoke.Win32;
using PInvoke.Win32.Constants;
using PInvoke.Win32.Structures;
using System.Runtime.InteropServices;

// 打开卷的原始句柄
IntPtr volumeHandle = Win32Api.CreateFile(
    @"\\.\C:",
    Win32ApiConstant.GENERIC_READ,
    Win32ApiConstant.FILE_SHARE_READ | Win32ApiConstant.FILE_SHARE_WRITE,
    IntPtr.Zero,
    Win32ApiConstant.OPEN_EXISTING,
    0,
    IntPtr.Zero);

// 查询 Journal
USN_JOURNAL_DATA journalData;
uint bytesReturned;
Win32Api.DeviceIoControl(
    volumeHandle,
    UsnControlCode.FSCTL_QUERY_USN_JOURNAL,
    IntPtr.Zero, 0,
    out journalData,
    Marshal.SizeOf<USN_JOURNAL_DATA>(),
    out bytesReturned,
    IntPtr.Zero);

Console.WriteLine($"Journal ID: {journalData.UsnJournalID}");
Console.WriteLine($"Next USN: {journalData.NextUsn}");
Console.WriteLine($"First USN: {journalData.FirstUsn}");

Win32Api.CloseHandle(volumeHandle);
```

---

## 排除的 NTFS 系统文件

引擎自动过滤以下 NTFS 元文件：

```
$Mft, $MftMirr, $LogFile, $Volume, $AttrDef, $BitMap,
$Boot, $BadClus, $Secure, $UpCase, $Extend,
$TxfLog, $Recycle.BIN, System Volume Information
```

---

## 在 WinForms 中集成搜索 UI

```csharp
// 1. 启动时加载所有文件（一次性的，较慢）
this.entries = Engine.GetAllFilesAndDirectories();
this.allFilesCount = this.entries.Count;

// 2. 用户输入时实时过滤（内存操作，极快）
string filterString = txtFilterString.Text.Trim().ToUpper();
var filtered = this.entries
    .Where(f => f.FileName.ToUpper().Contains(filterString))
    .OrderBy(f => f.FileName)
    .ToList();

// 3. 绑定到 DataGridView
dgvResult.DataSource = filtered;

// 4. 双击打开文件位置
Process.Start("explorer.exe", "/select, " + entry.FullFileName);
```

---

## 构建和运行

```bash
# 需要 .NET Framework 4.0+ (Windows Only)
# 使用 Visual Studio 2010+ 打开 EverythingCSharp.sln

# 或者用 msbuild 命令行构建
msbuild EverythingCSharp.sln /p:Configuration=Release /p:Platform=x86

# 运行 WinForms 版本
WinFormUI\bin\Release\WinFormUI.exe

# 运行控制台版本
USNJournalConsole\bin\Release\USNJournalConsole.exe
```

**注意事项**：
- 必须运行在 Windows NTFS 卷上
- 需要管理员权限（访问卷的原始句柄）
- x86 平台（PInvoke 声明为 x86）
- 运行时需要 .NET Framework 4.0 或更高版本

---

## 已知约束

1. **Windows Only** — 依赖 NTFS USN Journal，其他操作系统/文件系统不支持
2. **管理员权限** — `CreateFile(\\.\C:)` 需要管理员权限
3. **一次性全量扫描开销** — 首次枚举所有文件可能需要几秒（取决于磁盘大小），但后续搜索是纯内存操作
4. **无实时文件系统监控** — 当前实现是全量枚举，如需实时监控请使用 `FSCTL_READ_USN_JOURNAL`
5. **.NET Framework 4.0** — 如需 .NET Core/.NET 5+ 使用，需移植 P/Invoke 声明
