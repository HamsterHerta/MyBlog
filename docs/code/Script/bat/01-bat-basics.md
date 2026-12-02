---
title: Windows BAT 批处理基础教程
createTime: 2026/12/02 11:30:00
permalink: /code/bat-basics/
---

## 先搞清楚它是什么

`.bat`（或 `.cmd`）是 Windows 命令提示符 `cmd.exe` 的脚本文件：一个纯文本文件，里面一行写一条命令，双击或调用时由 cmd 从上到下依次解释执行。它没有编译器，没有类型系统，甚至没有像样的函数——本质就是「把你在黑窗口里敲的命令，攒成一个文件」。

**适合做**：文件批量改名/移动/删除、一键启动开发环境、老机器和老项目上的自动化、给不装 Python 的同事发个小工具。

**不适合做**：复杂数据结构、字符串处理、跨平台、需要可靠错误处理的场景。这些请用 PowerShell 或 Python。批处理的语法是 1980 年代 DOS 的遗产，很多「怪癖」不是 bug，而是设计如此。

::: tip
本文所有示例都可以直接存成 `.bat` 双击运行。建议先建一个空目录，边看边试。
:::

## 第一个脚本

新建 `hello.bat`，内容：

```bat
@echo off
echo Hello, World
pause
```

双击运行，会看到一个窗口闪出 `Hello, World` 并停住，按任意键关闭。

- `@echo off`：关闭命令回显。`@` 表示「这一行本身也不要回显」。没有它，你会看到每条命令和它的输出一起打印出来。
- `echo`：输出一行文本。
- `pause`：暂停并等待按键。**双击运行的 bat 如果最后没有 `pause`，窗口会一闪而过**，这是新手最常见的困惑。

在命令行里运行则是：

```bat
hello.bat
cmd /c hello.bat
```

## 一个像样的骨架

实际写脚本时，建议固定从这套模板开始：

```bat
@echo off
setlocal enabledelayedexpansion

cd /d "%~dp0"

rem ==== 主体逻辑 ====

echo 开始执行

endlocal
exit /b 0
```

逐行解释：

| 语句 | 作用 |
| --- | --- |
| `@echo off` | 关闭回显，让输出干净 |
| `setlocal enabledelayedexpansion` | 开启局部变量作用域 + 延迟展开（见「变量」一节，几乎是必需品） |
| `cd /d "%~dp0"` | 切到脚本所在目录，避免「双击能跑、从别处调用就报错」 |
| `exit /b 0` | 以退出码 0 结束脚本 |

## 变量

### 定义与读取

```bat
set name=Alice
set "path2=C:\Program Files\My App"

echo %name%
echo %path2%
```

两个必须记住的规则：

1. **等号两边不能有空格**。`set name = Alice` 会创建一个名字叫 `name `（带空格）的变量，值是 ` Alice`。
2. **推荐用 `set "var=value"` 的写法**，引号包住整个赋值，能避免行尾空格被吞进值里，也能容忍值里有特殊字符。

变量用完可以删除：

```bat
set name=
```

### 数值运算

`set /a` 只支持整数（32 位），不支持小数：

```bat
set /a a=1+2
set /a b=a*10
set /a b+=1
echo %a% %b%
```

`/a` 模式下可以直接写变量名，不用 `%`。

### 让用户输入

```bat
set /p username=请输入用户名：
echo 你好，%username%
```

用户直接回车时变量不会被赋值，可以用默认值兜底：

```bat
set "username="
set /p username=请输入用户名：
if not defined username set "username=guest"
```

### 延迟展开：批处理最大的坑

批处理的变量在**解析阶段**就替换掉了，而不是执行时。这导致 `for` 和 `if` 的括号块里读不到刚刚修改的值：

```bat
@echo off
set n=0
for %%f in (*.txt) do (
    set /a n+=1
    rem 下面这行永远输出 0，因为 %n% 在解析阶段就被替换了
    echo 第 %n% 个文件
)
```

原因是整个 `( ... )` 块在执行前就被一次性解析，`%n%` 早已被替换成初始值 `0`。

解决办法是 `setlocal enabledelayedexpansion` 配合感叹号：

```bat
@echo off
setlocal enabledelayedexpansion
set n=0
for %%f in (*.txt) do (
    set /a n+=1
    echo 第 !n! 个文件：%%f
)
```

**规则**：块内读取刚被修改的变量用 `!var!`，块外或启动时确定的值用 `%var%`。开了延迟展开后，值里出现 `!` 会出问题，需要时用 `^` 转义。

## 参数

调用 `script.bat a b c` 时：

| 写法 | 含义 |
| --- | --- |
| `%0` | 脚本自身的路径（按调用时输入的样子） |
| `%1` ~ `%9` | 第 1~9 个参数 |
| `%*` | 全部参数（原样，含引号） |
| `shift` | 参数整体左移一位，用于处理不定长参数 |

`%1` 是带引号的原始形式，`%~1` 会去掉外层引号。常用修饰符：

| 修饰符 | 含义 |
| --- | --- |
| `%~1` | 去掉引号 |
| `%~f1` | 绝对路径 |
| `%~dp1` | 所在盘符 + 路径 |
| `%~nx1` | 文件名 + 扩展名 |

最常用的是 `%~dp0`：脚本自己所在的目录（**末尾带反斜杠**）。

```bat
@echo off
cd /d "%~dp0"
echo 脚本目录是：%~dp0
echo 第 1 个参数：%~1
```

注意 `cd` 只切目录不切盘符，跨盘必须用 `cd /d`。

## 流程控制

### if

```bat
if exist "C:\Windows" echo 目录存在
if not exist "a.txt" echo 文件不存在

if "%name%"=="Alice" (
    echo 是她
) else (
    echo 不是她
)

if defined name echo name 有值
```

字符串比较**一定要加引号**，否则变量为空时 `if ==Alice` 会直接语法报错。

数值比较用 `equ neq lss leq gtr geq`：

```bat
if %n% geq 10 echo 大于等于 10
```

`else` 必须和前面的 `)` 写在同一行：`) else (`。换行会报错，这是批处理的硬性语法。

### goto 与标签

```bat
@echo off
:start
echo 循环中
goto start
```

`:label` 定义标签，`goto label` 跳转。标签名以冒号开头，跳转时不写冒号：`goto start`。

`goto :eof` 是内置的特殊标签，表示「跳到文件末尾」，常用来提前退出或从子程序返回。

### for

`for` 是批处理里唯一像样的循环，有几种形态：

**遍历文件（通配符）**

```bat
for %%f in (*.log) do echo 找到 %%f
```

命令行里直接运行时写单个 `%`（`%f`），写进 `.bat` 文件必须写 `%%`。这是新手最容易踩的坑之一。

**遍历目录**

```bat
for /d %%d in (*) do echo 子目录：%%d
for /r %%f in (*.txt) do echo 递归找到：%%f
```

**数字序列**

```bat
for /l %%i in (1,1,5) do echo %%i
```

语法是 `(起始, 步长, 结束)`，闭区间。

**解析命令输出或文件内容（最常用）**

```bat
for /f "delims=" %%l in ('dir /b') do echo 行：%%l
```

`/f` 会按行读取，`'...'` 里是命令，文件用 `(...)` 或 `"文件路径"`。常用选项：

| 选项 | 作用 |
| --- | --- |
| `delims=` | 不按空格切分，保留整行（最常用） |
| `tokens=1,2` | 只取第 1、2 列 |
| `skip=1` | 跳过前 1 行（常用于跳表头） |
| `eol=#` | 指定注释符 |

处理 CSV 时：

```bat
for /f "skip=1 tokens=1,2 delims=," %%a in (data.csv) do (
    echo 姓名=%%a 年龄=%%b
)
```

多个 token 按字母顺序对应 `%%a`、`%%b`、`%%c`……

## 子程序（批处理的「函数」）

```bat
@echo off
call :greet Alice
call :greet Bob
exit /b 0

:greet
setlocal
echo 你好，%~1
endlocal
exit /b 0
```

要点：

- `call :label 参数` 调用，`exit /b` 返回（不是 `exit`，`exit` 会直接关掉整个脚本）。
- 子程序里用 `%~1` 取参数。
- 子程序里加 `setlocal`，避免变量泄漏到外层。
- 返回值只能用 `exit /b 数字` 设置退出码，调用方用 `%errorlevel%` 读取；字符串「返回值」只能靠全局变量传递。

## 常用命令速查

| 命令 | 作用 | 示例 |
| --- | --- | --- |
| `dir` | 列目录 | `dir /b /a` |
| `cd /d` | 切换目录（含盘符） | `cd /d "D:\work"` |
| `md` / `mkdir` | 建目录 | `md backup` |
| `rd` / `rmdir` | 删目录 | `rd /s /q old` |
| `copy` | 复制文件 | `copy a.txt b.txt` |
| `xcopy` / `robocopy` | 复制目录树 | `robocopy src dst /E` |
| `move` | 移动 / 改名 | `move a.txt b.txt` |
| `ren` | 重命名 | `ren *.txt *.bak` |
| `del` | 删文件 | `del /q *.tmp` |
| `type` | 打印文件内容 | `type log.txt` |
| `findstr` | 文本搜索 | `findstr /i "error" log.txt` |
| `where` | 查命令位置 | `where python` |
| `tasklist` / `taskkill` | 查 / 杀进程 | `taskkill /f /im notepad.exe` |
| `start` | 启动程序 | `start "" notepad.exe` |
| `timeout` | 延时 | `timeout /t 3 /nobreak` |
| `cls` | 清屏 | `cls` |
| `setx` | 写持久环境变量 | `setx PATH "%PATH%;C:\bin"` |

`start` 有个著名陷阱：第一个被引号包住的参数会被当成**窗口标题**。所以打开一个路径时必须先给个空标题：`start "" "C:\Program Files"`。

## 重定向与管道

| 写法 | 作用 |
| --- | --- |
| `> file` | 覆盖写入文件 |
| `>> file` | 追加写入 |
| `< file` | 从文件读输入 |
| `2> file` | 只重定向错误输出 |
| `> file 2>&1` | 标准输出和错误都写入（`2>&1` 必须放在后面） |
| `\| more` | 管道给下一个命令 |
| `>nul 2>&1` | 丢弃所有输出（做静默执行用） |

例子：

```bat
ipconfig > ip.txt 2>&1
dir | findstr ".log"
some.exe >nul 2>&1
```

## 错误处理

每条外部命令结束后，`%errorlevel%` 保存它的退出码：`0` 通常表示成功，非 0 表示失败。

```bat
git pull
if errorlevel 1 (
    echo git pull 失败
    exit /b 1
)
```

注意 `if errorlevel 1` 的含义是「**大于等于** 1」，不是「等于 1」。要判断精确值用 `if %errorlevel% equ 1`。

但 `%errorlevel%` 在括号块里同样是解析期展开，块内连续判断要用 `!errorlevel!`，或者干脆用 `if errorlevel N` 这种写法（它在执行时才取值）。

也可以用运算符串联：

```bat
git pull && echo 成功 || echo 失败
```

`&&` 前一条成功才执行后一条，`||` 失败才执行。

## 实战：三个能直接用的脚本

### 1. 批量重命名

```bat
@echo off
setlocal enabledelayedexpansion

cd /d "%~dp0"
set "prefix=photo_"
set /a n=0

for %%f in (*.jpg) do (
    set /a n+=1
    ren "%%f" "!prefix!!n!%%~xf"
)

echo 完成，共处理 !n! 个文件
pause
```

`%%~xf` 取原扩展名，`!n!` 是延迟展开的计数器。

### 2. 带时间戳的目录备份

```bat
@echo off
setlocal

cd /d "%~dp0"

for /f %%i in ('powershell -NoProfile -Command "Get-Date -Format yyyyMMdd_HHmmss"') do set "stamp=%%i"

set "src=%~dp0src"
set "dst=%~dp0backup\%stamp%"

if not exist "%src%" (
    echo 源目录不存在：%src%
    exit /b 1
)

robocopy "%src%" "%dst%" /E /R:1 /W:1 >nul
if errorlevel 8 (
    echo 备份失败，robocopy 返回 %errorlevel%
    exit /b 1
)

echo 备份完成：%dst%
```

为什么要用 PowerShell 取时间？因为 `%date%` 和 `%time%` 的格式随系统区域设置变化（`2026/12/02` 还是 `12/02/2026`），截取子串的写法换台机器就崩。

### 3. 交互式菜单

```bat
@echo off
setlocal

:menu
cls
echo ================
echo   1. 启动开发服务
echo   2. 构建
echo   3. 退出
echo ================
choice /c 123 /n /m "请选择 [1-3]: "

if errorlevel 3 exit /b 0
if errorlevel 2 goto build
if errorlevel 1 goto dev

:dev
start "dev" cmd /k "pnpm run docs:dev"
goto menu

:build
call pnpm run docs:build
pause
goto menu
```

注意判断顺序必须从大到小，因为 `if errorlevel N` 是「大于等于」。

## 十个必踩的坑

1. **编码**：cmd 按当前代码页读文件（中文系统默认 GBK/936）。存成 UTF-8 后中文会乱码。两种解法：另存为 ANSI；或首行加 `chcp 65001 >nul` 且文件存 **UTF-8 无 BOM**（BOM 会变成乱码字符）。
2. **换行符**：用 CRLF。某些编辑器存成 LF 后，`goto` 和标签可能失常。
3. **`%` 要写两遍**：文件里 `for %%i`，命令行里 `for %i`。
4. **`set` 等号两边不能有空格**，行尾空格会进值里。
5. **括号块里变量不更新**，必须 `setlocal enabledelayedexpansion` + `!var!`。
6. **`else` 必须写在同一行**：`) else (`。
7. **`exit` 会关窗口**，子程序里返回用 `exit /b`。
8. **特殊字符要转义**：`^` 转义 `& | < > ^`；输出空行用 `echo.` 或 `echo(`。
9. **路径带空格必须加引号**：`"%ProgramFiles%"`，`start` 时记得先给空标题。
10. **`cd` 不切盘符**，跨盘用 `cd /d`。

## 怎么调试

批处理没有调试器，靠打印：

```bat
@echo on
rem 想看哪段就把 echo off 临时改成 on
```

在关键位置打印中间值：

```bat
echo [DEBUG] n=%n%
for %%f in (*.log) do echo [DEBUG] file=%%f
```

查看某条命令的真实展开结果，可以在命令行用：

```bat
cmd /v:on /c "echo !PATH!"
```

排查「命令找不到」时，先 `where 命令名` 确认在 PATH 里；排查「编码乱码」时先 `chcp` 看当前代码页。

## 该不该继续用它

批处理的价值在于**零依赖**：任何 Windows 机器上双击就能跑，不需要装运行时、不需要管理员权限、不需要改执行策略（PowerShell 默认可能被策略拦住）。

但一旦出现下列信号，就该换 PowerShell：

- 需要处理 JSON、正则、日期运算、浮点数；
- 需要可靠的结构化错误处理（try/catch）；
- 脚本超过 200 行；
- 需要跨平台。

把批处理当成「胶水」——粘合几个现成的 exe 和目录操作，它很好用；让它承担业务逻辑，它一定会让你后悔。

## 速记卡

```bat
@echo off                       rem 关回显
setlocal enabledelayedexpansion rem 开延迟展开
cd /d "%~dp0"                   rem 定位到脚本目录
set "v=value"                   rem 赋值
set /a n=1+2                    rem 整数运算
set /p v=提示：                  rem 读输入
if "%v%"=="x" (...) else (...)  rem 条件
if errorlevel 1 ...             rem 退出码 >= 1
for %%f in (*.txt) do (...)     rem 遍历文件
for /f "delims=" %%l in ('cmd') do (...) rem 按行
call :func 参数                  rem 调用子程序
exit /b 0                       rem 返回/退出
>nul 2>&1                       rem 静默
```
