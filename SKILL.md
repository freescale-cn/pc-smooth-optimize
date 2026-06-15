---
name: pc-smooth-optimize
description: |
  Windows 电脑卡顿系统性排查和性能优化。当用户表达任何"想让我电脑更丝滑/更流畅"、"电脑卡"、"桌面不流畅"、"开机慢"、"操作响应慢"、"动一下半天没反应"、"任务管理器看不出哪里卡"、"想优化电脑"、"电脑变慢了"等任何与系统卡顿、响应迟缓、性能下降相关的话题时，**必须主动**使用本 skill。

  适用场景：
  - 任务管理器显示 CPU/内存/磁盘占用率不高但电脑卡顿
  - 开机很慢、桌面操作卡、点图标半天没反应
  - 新装系统/新装机后想系统性调优
  - 装了开发工具（VSCode、IDE、Docker 等）后变卡
  - 用户说"我想让电脑操作更丝滑一些"或类似表达

  不适用：
  - 游戏卡顿/帧率低（属于显卡驱动/游戏优化问题）
  - 网络卡顿/网页加载慢（属于网络问题）
  - 特定软件崩溃（属于软件本身问题）
---

# 电脑卡顿系统性排查与性能优化

## 核心原则

**"占用率不高但卡" 不是错觉**——任务管理器显示的是百分比（容量/带宽），但卡顿的本质是"延迟"和"IO 抖动"。本 skill 解决的是**用户感知到的卡**，不是任务管理器数字的卡。

## 工作模式：混合自动

- **能自动跑**：直接在 bash 中调 PowerShell 执行（杀普通后台进程、电源计划、跑诊断）
- **需管理员权限**：生成 PowerShell 命令块，让用户用"管理员: Windows PowerShell"粘贴执行
- **不替用户重启**：告诉用户重启时机和原因

## 必备脚本清单（已存在于用户机器）

| 脚本 | 位置 | 用途 |
|------|------|------|
| 一键系统诊断 | `C:\Users\Administrator\Desktop\一键系统诊断.ps1` | 全面检测 |
| 一键系统诊断 BAT | `C:\Users\Administrator\Desktop\一键系统诊断.bat` | 自动提权启动诊断 |
| 杀豆包 | `C:\tmp\kill-bg2.ps1` | 普通权限，批量杀高 IO 进程 |
| 杀QQ | `C:\tmp\kill-qq-admin.ps1` | 管理员权限，杀受保护进程 |
| Defender排除 | `C:\tmp\defender-excl.ps1` | 管理员权限，加工程目录排除 |
| 页面文件 | `C:\tmp\admin-tasks.ps1` | 管理员权限，移页面文件 |
| 电源计划 | `C:\tmp\power-plan2.ps1` | 切到卓越性能 |

如果脚本不存在，**先按"创建诊断脚本"流程生成**（参考下方附录 A）。

---

## 执行流程（6 阶段）

### 阶段 1：跑诊断

```bash
# 直接调 PowerShell 跑诊断（非管理员也能跑大部分项）
powershell -NoProfile -ExecutionPolicy Bypass -File "C:/Users/Administrator/Desktop/一键系统诊断.ps1"
```

后台运行（耗时 3-5 分钟），同时开始阶段 2 的预分析。

### 阶段 2：分析报告（关键 4 点）

读取生成的 `系统诊断报告_*.txt`，重点提取：

| 检查点 | 关键信息 | 影响判断 |
|--------|---------|---------|
| 内存条数 | 单/双通道、容量、频率 | **单通道 + 核显 = 桌面卡死的最大原因** |
| 电源计划 | 当前激活的计划 | 平衡/节能会限制 CPU 响应 |
| Defender 实时保护 | 启用/禁用 | 启用 = 每个文件操作都扫描 |
| 进程 IO TOP 10 | 累计 IO 字节 | 找高 IO 嫌疑进程（豆包、QQ管家等）|

### 阶段 3：应用零风险优化（4 项）

按 ROI 顺序：

#### 3.1 杀高 IO 后台进程（普通权限）

```bash
powershell -NoProfile -ExecutionPolicy Bypass -File "C:/tmp/kill-bg2.ps1"
```

期望：杀掉豆包/QQPCRTP/QQPCTray 等，释放 1-2GB 内存。

#### 3.2 切电源计划到卓越性能（普通权限）

```bash
powershell -NoProfile -ExecutionPolicy Bypass -File "C:/tmp/power-plan2.ps1"
```

注意：脚本会先 `duplicatescheme` 启用隐藏的"卓越性能"方案，再 `setactive` 切换。

#### 3.3 管理员任务（需用户手动）

**告诉用户**：

> 请用 `Win+X` 打开 `终端 (管理员)` 或 `Windows PowerShell (管理员)`（窗口标题含"管理员"3字），粘贴运行：
> ```powershell
> Set-Location C:\tmp; powershell -NoProfile -ExecutionPolicy Bypass -File "C:\tmp\kill-qq-admin.ps1"; powershell -NoProfile -ExecutionPolicy Bypass -File "C:\tmp\defender-excl.ps1"; powershell -NoProfile -ExecutionPolicy Bypass -File "C:\tmp\admin-tasks.ps1"; Read-Host "全部完成，按 Enter 关闭"
> ```

这 3 个脚本会按顺序跑：杀残留QQ → 加Defender排除 → 移页面文件到D盘8GB。

#### 3.4 提示用户重启

页面文件设置必须重启才生效。

### 阶段 4：验证

用户重启后，再跑一次诊断脚本，对比两次报告：

```bash
powershell -NoProfile -ExecutionPolicy Bypass -File "C:/Users\Administrator\Desktop\一键系统诊断.ps1"
```

对比项：
- 电源计划（应显示"卓越性能"）
- 页面文件位置（应在 D 盘 8GB）
- 内存使用情况
- 进程列表（豆包/QQ 应未运行）

### 阶段 5：最终对比报告

用表格形式给用户展示前后对比，让用户**直观感受**改动效果。

---

## 关键洞察（回答用户的"为什么"）

### 1. 为什么占用率不高但卡？

任务管理器看的指标：
- CPU% = 计算占用
- 内存% = 容量占用
- 磁盘% = **吞吐带宽占用**

但卡的本质是**等待延迟**：
- 内存带宽瓶颈（单通道只有双通道一半）
- 磁盘IOPS瓶颈（4K 随机读写）
- 进程锁竞争（一个等另一个）
- 调度延迟（CPU 在低频率上要爬升）

### 2. 为什么磁盘 100% 反而流畅？

任务管理器把顺序读写和随机读写都算成"磁盘活动"。但：
- 顺序读写（拷贝大文件）：大块传输，对系统响应无影响 → 100% 流畅
- 4K 随机读写（桌面操作）：海量小 IO，HDD 直接打爆 → 即使显示 30% 也卡死

### 3. 单通道内存 + 核显的致命组合

```
核显没有独立显存，借用系统内存
   ↓
单通道下内存带宽减半
   ↓
核显性能 = 内存带宽 × 效率
   ↓
桌面 Aero 特效、缩略图、图标缓存全部走核显
   ↓
所有"看起来不卡"的操作背后都在排队
```

---

## 注意事项

1. **不要乱建议升级硬件**：先排查软件问题，确认是硬件瓶颈（如单通道内存）后再建议升级
2. **不要替用户重启**：让用户掌控重启时机
3. **不要删/改用户文件**：诊断和优化都是只读 + 改设置
4. **不要禁用 Defender 实时保护**：只加排除项，不关闭核心保护
5. **不要操作 C 盘根目录下的 pagefile.sys 之外的系统文件**

---

## 附录 A：如何生成诊断脚本（如果不存在）

如果用户机器上没有 `一键系统诊断.ps1`，按以下步骤生成：

1. 创建脚本（带 UTF-8 BOM）：
   ```bash
   # 写到桌面
   # 包含 12 个诊断模块：OS、CPU、内存、磁盘、显卡、启动项、服务、页面文件、电源、性能采样、IO 排行、结论
   ```

2. 加 BOM 避免中文乱码：
   ```bash
   printf '\xEF\xBB\xBF' > /tmp/bom.bin
   cat /tmp/bom.bin "C:/Users/Administrator/Desktop/一键系统诊断.ps1" > /tmp/with_bom.ps1
   mv /tmp/with_bom.ps1 "C:/Users/Administrator/Desktop/一键系统诊断.ps1"
   ```

3. 关键 cmdlet 兼容性：
   - `Win32_PowerPlan` 在 Win11 已弃用 → 用 `powercfg /getactivescheme`
   - `Get-StorageReliabilityCounter` 需要管理员
   - `Get-MpPreference` 需要管理员
   - 用 `if/else` 代替三元 `?:`（PS 5.1 不支持）
   - 用 `@(Get-Process).Count` 强制数组（PS 5.1 特性）

---

## 附录 B：常见问题快速参考

| 用户问题 | 答案要点 |
|---------|---------|
| 加内存有用吗 | 看当前是单/双通道，单通道加同型号变双通道是 ROI 最高 |
| 升级 SSD 有效吗 | 现在已经是 SSD，所以 IO 不是主要问题 |
| 关闭 Defender 安全吗 | 不建议关，但可以加工程目录排除 |
| SysMain 该开还是关 | SSD 上必关，机械硬盘上开 |
| 电源计划哪个好 | 卓越性能 > 高性能 > 平衡 > 节能 |
| 页面文件多大合适 | 物理内存 1/3 到 1/2 即可，24G 内存配 8GB 页面文件足够 |
