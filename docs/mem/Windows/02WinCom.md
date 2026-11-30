---
title: WinCom
createTime: 2026/11/30 20:55:58
permalink: /mem/ys8aaojf/
---
Windows Terminal 本身只是“终端外壳”，具体命令取决于你里面跑的 Shell：**CMD、PowerShell 或 WSL**。下面按最常用的两类给你整理。

## 常用命
### 一、CMD 常用命令（命令提示符）

#### 文件与目录
| 命令 | 作用 | 示例 |
|---|---|---|
| `dir` | 列出目录内容 | `dir /a` 显示隐藏文件 |
| `cd` | 切换目录 | `cd C:\Users` |
| `cls` | 清屏 | `cls` |
| `mkdir` / `md` | 新建目录 | `mkdir test` |
| `rmdir` / `rd` | 删除目录 | `rmdir /s /q test` |
| `copy` | 复制文件 | `copy a.txt b.txt` |
| `move` | 移动/重命名 | `move a.txt D:\backup\` |
| `del` | 删除文件 | `del /f /q a.txt` |
| `type` | 查看文本内容 | `type log.txt` |
| `echo` | 输出文本/写文件 | `echo hello > a.txt` |
| `where` | 查找可执行文件位置 | `where python` |
| `findstr` | 文本搜索 | `netstat -ano \| findstr :8080` |
| `tree` | 树形显示目录 | `tree /f` |

#### 网络
| 命令 | 作用 |
|---|---|
| `ipconfig` | 查看 IP 配置，`ipconfig /all` 更详细 |
| `ping` | 测试连通性 |
| `tracert` | 路由跟踪 |
| `nslookup` | DNS 查询 |
| `netstat -ano` | 查看端口和进程 PID |
| `curl` | Win10/11 自带 curl，可发 HTTP 请求 |

#### 系统与进程
| 命令 | 作用 |
|---|---|
| `systeminfo` | 系统信息 |
| `whoami` | 当前用户 |
| `hostname` | 计算机名 |
| `tasklist` | 查看进程 |
| `taskkill /PID 1234 /F` | 强制结束进程 |
| `shutdown /s /t 0` | 立即关机 |
| `sfc /scannow` | 系统文件检查 |
| `chkdsk` | 磁盘检查 |
| `ver` | 查看 Windows 版本 |

---

### 二、PowerShell 常用命令

PowerShell 更现代，很多命令有 Linux 风格别名。

#### 文件和目录
| PowerShell 命令 | 常见别名 | 作用 |
|---|---|---|
| `Get-ChildItem` | `ls` / `dir` | 列目录 |
| `Set-Location` | `cd` | 切换目录 |
| `Get-Content` | `cat` / `type` | 查看文件 |
| `Copy-Item` | `cp` / `copy` | 复制 |
| `Move-Item` | `mv` / `move` | 移动/重命名 |
| `Remove-Item` | `rm` / `del` | 删除 |
| `New-Item` | `ni` | 新建文件/目录 |
| `Select-String` | 类似 `grep` | 文本搜索 |
| `Get-Command` | `gcm` | 查找命令 |
| `Get-Help` | `help` | 查看帮助 |

#### 进程、服务、网络
| 命令 | 作用 |
|---|---|
| `Get-Process` / `ps` | 查看进程 |
| `Stop-Process -Id 1234 -Force` | 结束进程 |
| `Get-Service` | 查看服务 |
| `Start-Service` / `Stop-Service` | 启停服务 |
| `Test-NetConnection 目标 -Port 443` | 测试端口连通性 |
| `Get-NetIPConfiguration` | 查看网络配置 |
| `Invoke-WebRequest` | 发 HTTP 请求；Windows PowerShell 中 `curl`/`wget` 常是它的别名 |
| `Get-ComputerInfo` | 系统信息 |
| `Get-WinEvent` | 查看事件日志 |

#### 包管理
| 命令 | 作用 |
|---|---|
| `winget search 软件名` | 搜索软件 |
| `winget install 软件名` | 安装软件 |
| `winget upgrade --all` | 升级全部 |
| `scoop` / `choco` | 第三方包管理器，需另装 |

---

### 三、WSL 相关常用命令

如果你在 Windows Terminal 里用 WSL：

| 命令 | 作用 |
|---|---|
| `wsl` | 进入默认 Linux |
| `wsl -l -v` | 查看已安装发行版和状态 |
| `wsl -d Ubuntu` | 进入指定发行版 |
| `wsl --shutdown` | 关闭所有 WSL |
| `wsl --update` | 更新 WSL |

---

### 最常用的一组，先记这些就够

```bat
cd
dir / ls
cls
type / cat
copy / cp
move / mv
del / rm
mkdir
ipconfig
ping
netstat -ano
tasklist
taskkill /PID xxx /F
where python
winget install xxx
```

小提醒：**CMD 和 PowerShell 的命令不完全通用**。在 Windows Terminal 里可以按标签页切换 CMD、PowerShell、WSL；遇到命令不识别时，先看当前标签页是哪一个。

## 命令常用参数
### 🖥️ CMD 常用参数

**`dir`——列目录**
| 参数 | 作用 | 实用场景 |
| :--- | :--- | :--- |
| `/a` | 显示所有文件，**包括隐藏文件和系统文件** | 查看被隐藏的配置文件或系统文件 |
| `/s` | **递归**列出所有子目录中的文件 | 在大型项目中按文件名全局查找 |
| `/b` | **裸格式**输出，只显示文件名和路径，没有表头、大小等摘要信息 | 将文件列表输出到文本或交给其他程序处理 |
| `/o` | 按指定顺序**排序**（如 `/on` 按名称，`/os` 按大小，`/od` 按日期） | 快速找出最近修改或最大的文件 |
| `/p` | **分页**显示，内容多时一屏一屏看 | 查看文件极多的目录 |

**`del`——删除文件**
| 参数 | 作用 | 实用场景 |
| :--- | :--- | :--- |
| `/f` | **强制**删除只读文件 | 清理顽固的只读文件 |
| `/q` | **安静模式**，删除时不弹出确认提示 | 脚本中批量删除，避免交互中断 |
| `/s` | 从当前目录**及所有子目录**中删除指定文件 | 递归清理某种类型的文件（如 `del /s *.tmp`） |
| `/a` | 按**属性**删除（如 `/a:r` 只删只读文件，`/a:h` 只删隐藏文件） | 定向清理特定属性的文件 |

**`copy`——复制文件**
| 参数 | 作用 | 实用场景 |
| :--- | :--- | :--- |
| `/y` | **覆盖时不提示**确认 | 脚本中无交互复制，或确定要覆盖时 |
| `/-y` | **覆盖时提示**确认（默认行为，可用来覆盖 `/y` 的设定） | 防止误覆盖重要文件 |
| `/v` | **验证**文件是否正确写入 | 复制重要数据后需要确认完整性时 |

**`ipconfig`——网络配置**
| 参数 | 作用 |
| :--- | :--- |
| `/all` | 显示**完整**的 TCP/IP 配置信息（MAC 地址、DHCP、DNS 等） |
| `/flushdns` | **清空 DNS 解析缓存**，解决部分网站无法访问或域名解析错误的问题 |

**`netstat`——网络连接**
| 参数组合 | 作用 |
| :--- | :--- |
| `-ano` | **最常用组合**：`-a` 显示所有连接和监听端口，`-n` 以数字形式显示地址和端口（不反查域名，更快），`-o` 显示对应的**进程 PID**。拿到 PID 后即可用 `taskkill /PID` 结束进程 |
| `-b` | 显示每个连接对应的**可执行程序名**（通常需要管理员权限） |

**`taskkill`——结束进程**
| 参数 | 作用 |
| :--- | :--- |
| `/F` | **强制**结束进程 |
| `/PID <进程ID>` | 按 **PID** 结束进程（常与 `netstat -ano` 配合） |
| `/IM <映像名称>` | 按**程序名**结束（如 `/IM chrome.exe`），支持通配符 `*` |

---

### ⚡ PowerShell 常用参数

**`Get-ChildItem`（`ls` / `dir`）——列目录**
| 参数 | 作用 | 对应 CMD 习惯 |
| :--- | :--- | :--- |
| `-Recurse` | **递归**列出子目录内容 | 类似 `dir /s` |
| `-Force` | 显示**隐藏和系统**项目 | 类似 `dir /a` |
| `-Filter` | 在**提供程序层面**过滤（效率更高），如 `-Filter "*.log"` | 比 `-Include` 更快 |
| `-Name` | 只输出**名称**，不输出模式、时间、大小等信息 | 类似 `dir /b` |
| `-File` / `-Directory` | **只列文件**或**只列目录**，不混在一起 | CMD 没有直接对应，很好用 |

**`Remove-Item`（`rm` / `del`）——删除**
| 参数 | 作用 | 注意 |
| :--- | :--- | :--- |
| `-Recurse` | **递归**删除目录及其内容 | 删除非空目录时必须加 |
| `-Force` | 强制删除**隐藏、只读**等项目 | 对应 `del /f` 的效果 |
| `-WhatIf` | **模拟运行**，只显示“将会删除什么”，不实际执行 | **极度推荐**在大规模删除前使用，防止手滑 |
| `-Confirm` | 删除前**请求确认**（`-Confirm:$false` 可关闭） | 默认某些场景会提示 |

**`Select-String`（类似 `grep`）——文本搜索**
| 参数 | 作用 |
| :--- | :--- |
| `-Pattern` | 指定**搜索模式**（默认按正则表达式处理） |
| `-SimpleMatch` | 按**纯文本**匹配，不把模式当正则表达式 |
| `-CaseSensitive` | **区分大小写** |
| `-Path` | 指定**搜索的文件路径**（支持通配符，如 `.\*.log`） |
| `-Context` | 显示匹配行**前后**的指定行数，如 `-Context 2,3`（前2行，后3行） |

**`winget`——包管理**
| 参数 | 作用 |
| :--- | :--- |
| `--id <包ID> -e` | 按**精确 ID** 安装（`-e` 表示精确匹配），避免歧义 |
| `--silent` | 静默安装，不显示安装程序界面（部分包支持） |
| `--location <路径>` | 指定**安装目录**（部分包支持） |

---

### 🐧 WSL 常用参数

| 参数 | 作用 |
| :--- | :--- |
| `-l -v` / `--list --verbose` | 列出所有已安装的发行版及其**版本和运行状态** |
| `-d <名称>` | 进入**指定发行版**（如 `wsl -d Ubuntu`） |
| `--shutdown` | **关闭所有**正在运行的 WSL 实例和虚拟机 |
| `-u <用户名>` | 以**指定用户**身份在 WSL 中执行命令 |
| `--` | 分隔符，**将后面的所有参数原样传给** WSL 内部的 Shell |

总的来说，参数是命令的“修饰符”，不必死记。真正高频的其实很集中：`dir /a` 看隐藏文件、`del /f /q` 强制删除、`ipconfig /flushdns` 刷 DNS、`netstat -ano` 找端口 PID，以及 PowerShell 里 `Remove-Item` 必配的 `-Recurse` 和 `-WhatIf`。需要某个命令的完整参数列表时，CMD 用 `命令 /?`，PowerShell 用 `Get-Help 命令 -Detailed` 就能查到。
