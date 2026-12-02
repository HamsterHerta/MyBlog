---
title: Bash 脚本基础教程
createTime: 2026/12/02 11:40:00
permalink: /code/bash-basics/
---

## 它是什么

Bash（Bourne Again SHell）是 Linux 和 macOS 上的默认命令行解释器之一，也是这些系统上写自动化脚本的通用语言。`.sh` 文件就是一个纯文本文件，第一行指定用哪个解释器，剩下的每一行都是一条命令。

和上一节的 BAT 相比，Bash 的能力强得多：有数组、有真正的字符串操作、有函数作用域、有管道文化，而且写出来的脚本在 Linux 服务器、macOS、WSL、Docker 容器里都能跑。代价是它的引号规则和词法分析比 BAT 更「反直觉」——**大多数 Bash 事故都源于少写了一个引号**。

::: tip
本文假设你用 Linux、macOS 或 WSL。Windows 原生 cmd 无法执行 `.sh`，需要 Git Bash 或 WSL。
:::

## 第一个脚本

新建 `hello.sh`：

```bash
#!/usr/bin/env bash
echo "Hello, World"
```

赋予执行权限并运行：

```bash
chmod +x hello.sh
./hello.sh
```

第一行的 `#!` 叫 shebang，告诉系统用哪个解释器执行这个文件。`#!/usr/bin/env bash` 比 `#!/bin/bash` 更可移植——前者会在 `PATH` 里找 bash，后者写死了路径（macOS 的 `/bin/bash` 永远是 3.2 版本，而你可能装了 5.x）。

三种执行方式的区别很重要：

| 方式 | 行为 |
| --- | --- |
| `./hello.sh` | 开一个子 shell 执行，需要执行权限，shebang 生效 |
| `bash hello.sh` | 显式指定解释器，**忽略 shebang**，不需要执行权限 |
| `source hello.sh` 或 `. hello.sh` | 在**当前 shell** 里执行，变量和 `cd` 会影响你的终端 |

最后一种常用于加载配置文件（如 `. ~/.bashrc`），调试脚本时也很有用。

## 变量

### 定义与引用

```bash
name="Alice"
age=30
echo "$name 今年 $age 岁"
```

**等号两边绝对不能有空格**。`name = "Alice"` 会被解释成「执行一个叫 name 的命令」，报错 `name: command not found`。这和 BAT 的坑正好相反，那边是「不能有空格但不会报错」，这边是「不能有空格否则直接挂」。

引用变量时用 `$name`，当变量名后面紧跟其他字符时必须加花括号：

```bash
echo "${name}s"     # 正确：Alices
echo "$names"        # 错误：会去找一个叫 names 的变量
```

### 三种引号

这是 Bash 最核心的知识点，务必记牢：

| 写法 | 变量展开 | 分词/通配 | 说明 |
| --- | --- | --- | --- |
| `"$var"` | 是 | 否 | **默认就应该用它** |
| `'$var'` | 否 | 否 | 完全字面量 |
| `$var` | 是 | 是 | 会按空格拆分、会展开 `*` |
| `\$var` | 否 | 否 | 反斜杠转义单个字符 |

看个例子就明白了：

```bash
f="my file.txt"

ls $f          # 变成 ls my file.txt，找两个文件
ls "$f"        # 变成一个参数，正确
echo '$f'      # 输出 $f
echo "$f"      # 输出 my file.txt
```

**规则：变量引用几乎总要加双引号。** 唯一的例外是 `[[ ]]` 内部和 `case` 的模式里——那里不会分词。

### 默认值与必填校验

参数展开的几种常用形态：

```bash
echo "${name:-guest}"     # 未定义或为空时用 guest（不改变原变量）
echo "${name:=guest}"     # 未定义或为空时赋值并返回
echo "${name:?必须提供用户名}"  # 未定义就报错退出，错误信息里带这句话
```

脚本开头校验参数，一行就够了：

```bash
src="${1:?用法: $0 <源目录>}"
```

### 环境变量与作用域

```bash
export PATH="$HOME/bin:$PATH"   # 导出给子进程
readonly VERSION="1.0"          # 只读，赋值会报错
unset name                      # 删除
```

函数里用 `local` 声明局部变量，否则默认全是全局的：

```bash
greet() {
    local msg="你好"
    echo "$msg, $1"
}
```

### 数组

```bash
arr=("a" "b c" "d")
echo "${arr[0]}"        # a
echo "${#arr[@]}"       # 3（元素个数）
echo "${arr[@]}"        # 全部元素
for x in "${arr[@]}"; do echo "$x"; done
```

注意 `${arr[@]}` 必须加引号，否则含空格的元素会被拆开。

关联数组（字典）需要 Bash 4+：

```bash
declare -A map
map[key]="value"
echo "${map[key]}"
```

## 特殊变量

| 变量 | 含义 |
| --- | --- |
| `$0` | 脚本名（含路径，按调用时写的样子） |
| `$1` ~ `$9` | 第 1~9 个参数，第 10 个起要写 `${10}` |
| `$#` | 参数个数 |
| `$@` | 所有参数 |
| `$?` | 上一条命令的退出码 |
| `$$` | 当前 shell 的 PID |
| `$!` | 最近一个后台进程的 PID |

`$@` 和 `$*` 的区别只在加引号时体现：

```bash
# "$@" 展开成独立的参数，这是正确做法
for arg in "$@"; do echo "[$arg]"; done

# "$*" 把所有参数拼成一个字符串
echo "$*"
```

**转发参数永远用 `"$@"`**，包括引号。写成 `$@` 或 `"$*"` 都会在参数含空格时出错。

## 命令替换与算术

### 命令替换

把命令的输出取出来用，用 `$( )`，不要用反引号：

```bash
today=$(date +%F)
files=$(ls *.txt | wc -l)
```

用反引号包裹命令的老写法是过时的：它无法嵌套，还容易被误认为引号。

### 算术

`$(( ))` 只支持整数：

```bash
a=$((1 + 2))
((a++))
b=$((a * 10))
echo "$a $b"
```

需要小数就用 `bc` 或 `awk`：

```bash
echo "scale=2; 10/3" | bc
awk 'BEGIN { printf "%.2f\n", 10/3 }'
```

## 条件判断

### if 的本质

`if` 判断的不是「表达式的真假」，而是**命令的退出码**：0 为真，非 0 为假。

```bash
if grep -q "error" app.log; then
    echo "日志里有错误"
fi
```

这一点让 Bash 的条件写起来非常灵活——任何命令都能直接进 `if`。

### test、[ ] 与 [[ ]]

```bash
if [ -f "config.yml" ]; then echo "文件存在"; fi
if [ "$a" = "$b" ]; then echo "相等"; fi
if [[ "$name" == A* ]]; then echo "以 A 开头"; fi
```

| 特性 | `[ ]` | `[[ ]]` |
| --- | --- | --- |
| 标准 | POSIX，哪都能用 | Bash / Zsh 专有 |
| 分词 | 会，变量必须加引号 | 不会，可以不加 |
| 通配符 | 不支持 | 支持 `== A*` |
| 正则 | 不支持 | 支持 `=~ ^A.*` |
| 逻辑运算 | 用 `-a` `-o`（不推荐） | 直接写 `&&` `\|\|` |

**`[` 是命令，不是语法糖**，所以 `[` 后面和 `]` 前面都必须有空格：`[ -f x ]` 正确，`[-f x]` 会被当成命令名 `[-f`。

常用测试：

| 测试 | 含义 |
| --- | --- |
| `-e` / `-f` / `-d` | 存在 / 是文件 / 是目录 |
| `-r` / `-w` / `-x` | 可读 / 可写 / 可执行 |
| `-s` | 存在且非空 |
| `-z` / `-n` | 字符串为空 / 非空 |
| `=` / `!=` | 字符串相等 / 不等 |
| `-eq` `-ne` `-lt` `-le` `-gt` `-ge` | 整数比较 |

数字比较必须用 `-eq` 那组，不能用 `>`——`[ 2 > 1 ]` 在 `[ ]` 里会被当成重定向，结果是把文件写坏。

### case

```bash
case "$1" in
    start|up)   echo "启动" ;;
    stop)       echo "停止" ;;
    *.log)      echo "是日志文件" ;;
    *)          echo "未知参数" ;;
esac
```

每个分支以 `;;` 结束，最后一个可以省略。

## 循环

```bash
# 遍历文件（不要用 ls 的结果做循环，直接用通配符）
for f in *.txt; do
    [ -e "$f" ] || continue
    echo "$f"
done

# C 风格
for ((i = 0; i < 5; i++)); do
    echo "$i"
done

# 按行读文件（标准写法）
while IFS= read -r line; do
    echo "行: $line"
done < input.txt

# 数字范围
for i in {1..5}; do echo "$i"; done

# 无限循环 + break
while true; do
    read -rp "输入 q 退出: " ans
    [ "$ans" = "q" ] && break
done
```

几个细节：

- `IFS= read -r` 是读文件的标准姿势：`IFS=` 保留行首尾空白，`-r` 防止反斜杠被吃掉。
- `for f in $(cat list.txt)` 是错的，会按空格拆分；要么用 `while read`，要么 `mapfile -t arr < list.txt`。
- `{1..5}` 是花括号展开，`{1..10..2}` 表示步长 2。

## 函数

```bash
# 定义
log() {
    local level="$1"
    shift
    echo "[$level] $*"
}

# 调用
log INFO "启动成功"
log ERROR "文件不存在"
```

要点：

- `function` 关键字可省略，`名() { }` 即可。
- 参数用 `$1`、`$@`，没有签名。
- `local` 声明函数内变量，否则污染全局。
- `return` 只能返回 0~255 的整数退出码，**不能返回字符串**。要「返回」字符串，用命令替换捕获它的标准输出：

```bash
get_date() {
    date +%F
}

today=$(get_date)
```

## 输入输出

```bash
echo "普通输出"
printf '%s\n' "更可移植"

read -rp "请输入名字: " name      # -r 不转义，-p 提示
read -rsp "密码: " pass           # -s 不回显
```

`echo` 在不同平台对 `-n`、`-e` 的支持不一致，需要精确控制格式时用 `printf`。

### 重定向

| 写法 | 作用 |
| --- | --- |
| `> file` | 覆盖写入 |
| `>> file` | 追加 |
| `2> file` | 只重定向错误 |
| `&> file` | 标准输出和错误都写入（Bash 专有） |
| `> file 2>&1` | 同上，POSIX 写法，`2>&1` 必须在后 |
| `< file` | 作为标准输入 |
| `<<< "text"` | here string |
| `> /dev/null 2>&1` | 丢弃所有输出 |

Heredoc 用于写多行内容：

```bash
cat > config.ini <<'EOF'
[server]
port=8080
EOF
```

引号包住 `EOF` 表示不做变量展开；不包的话 `$var` 会被替换。

整个脚本静默输出，可以在开头：

```bash
exec > "$logfile" 2>&1
```

## 常用命令速查

| 命令 | 作用 | 示例 |
| --- | --- | --- |
| `ls` | 列目录 | `ls -lah` |
| `cd` | 切换目录 | `cd /var/log` |
| `mkdir -p` | 建目录（含父级） | `mkdir -p a/b/c` |
| `cp -a` | 复制并保留属性 | `cp -a src/. dst/` |
| `mv` | 移动 / 改名 | `mv -- a.txt b.txt` |
| `rm -rf` | 递归删除（危险） | `rm -rf build` |
| `find` | 查找文件 | `find . -name '*.log' -mtime +7` |
| `grep` | 文本搜索 | `grep -rin "error" .` |
| `sed` | 流编辑 | `sed -i 's/a/b/g' f.txt` |
| `awk` | 按列处理 | `awk '{print $2}' f.txt` |
| `sort` / `uniq` | 排序 / 去重 | `sort f \| uniq -c` |
| `wc -l` | 行数 | `wc -l < f.txt` |
| `head` / `tail -f` | 头 / 跟踪尾部 | `tail -f app.log` |
| `xargs` | 批量传参 | `find . -print0 \| xargs -0 rm` |
| `tar` | 打包 | `tar czf a.tar.gz dir/` |
| `chmod` | 权限 | `chmod +x run.sh` |
| `command -v` | 命令是否存在 | `command -v jq >/dev/null` |

管道组合往往比写循环更简洁：

```bash
# 访问量 Top 10 的 IP
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10
```

## 错误处理

默认情况下，脚本里的命令**失败也会继续往下跑**。生产脚本开头通常写：

```bash
set -euo pipefail
```

| 选项 | 作用 |
| --- | --- |
| `-e` | 任一命令失败（退出码非 0）立即退出 |
| `-u` | 使用未定义变量时报错 |
| `-o pipefail` | 管道中任一环失败，整个管道就算失败 |

`set -e` 有几个著名的盲区，它**不会**在以下情况退出：命令在 `if` / `while` 条件里、在 `&&` 或 `||` 的左侧、被 `!` 取反。

需要清理临时文件时用 `trap`：

```bash
tmp=$(mktemp -d)
trap 'rm -rf "$tmp"' EXIT

work_in "$tmp"
```

单引号很重要——它保证 `$tmp` 在退出时才求值。

手动退出用 `exit N`，`0` 表示成功：

```bash
if ! command -v jq >/dev/null 2>&1; then
    echo "缺少 jq" >&2
    exit 1
fi
```

错误信息写到标准错误（`>&2`），这样 `> out.txt` 时不会污染正常输出。

## 实战：四个能直接用的脚本

### 1. 批量重命名

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")"

for f in *.jpg; do
    [[ -e $f ]] || continue
    mv -- "$f" "photo_$f"
done
```

`cd "$(dirname "$0")"` 相当于 BAT 里的 `cd /d "%~dp0"`。`[[ -e $f ]]` 是防止目录为空时把 `*.jpg` 当成文件名。

### 2. 带时间戳的目录备份

```bash
#!/usr/bin/env bash
set -euo pipefail

src="${1:?用法: $0 <源目录>}"
[[ -d $src ]] || { echo "目录不存在: $src" >&2; exit 1; }

stamp=$(date +%Y%m%d_%H%M%S)
mkdir -p backup
cp -a "$src"/. "backup/$stamp"/
tar czf "backup/$stamp.tar.gz" -C backup "$stamp"

echo "备份完成: backup/$stamp.tar.gz"
```

`cp -a "$src"/.` 末尾的 `/.` 表示「目录内容」，这样隐藏文件才会一起复制。`backend/$stamp.tar.gz` 用 `-C` 切换目录再打包，避免压缩包里出现绝对路径。

::: warning
`rm -rf "$dir"/` 这种写法很危险：如果 `dir` 为空，它会变成 `rm -rf /`。用 `rm -rf "${dir:?}"` 让空值直接报错。
:::

### 3. 清理过期日志

```bash
#!/usr/bin/env bash
set -euo pipefail

dir="${1:-./logs}"
days="${2:-7}"

[[ -d $dir ]] || exit 0

find "$dir" -type f -name '*.log' -mtime +"$days" -print -delete
```

`-mtime +7` 表示修改时间超过 7 天。`-print -delete` 先打印再删除，方便确认。测试时先把 `-delete` 去掉，只看会删哪些。

### 4. 交互式菜单

```bash
#!/usr/bin/env bash
set -euo pipefail

while true; do
    cat <<'EOF'
================
  1. 启动
  2. 构建
  3. 退出
================
EOF
    read -rp "请选择 [1-3]: " choice
    case $choice in
        1) echo "启动服务..." ;;
        2) echo "开始构建..." ;;
        3) exit 0 ;;
        *) echo "无效选择" ;;
    esac
done
```

## 和 BAT 对照

| 能力 | Windows BAT | Bash |
| --- | --- | --- |
| 启动 | 双击即可 | `chmod +x` 后 `./x.sh` |
| 变量 | `set "v=x"`，用到 `%v%` | `v=x`，用到 `$v` |
| 脚本目录 | `%~dp0` | `$(dirname "$0")` |
| 条件 | `if "%v%"=="x"` | `if [ "$v" = "x" ]` |
| 循环 | `for %%f in (*.txt) do` | `for f in *.txt; do` |
| 函数 | `call :func` | `func() { }` |
| 退出码 | `%errorlevel%` | `$?` |
| 返回 | `exit /b N` | `return N` / `exit N` |
| 静默 | `>nul 2>&1` | `>/dev/null 2>&1` |
| 严格模式 | 无 | `set -euo pipefail` |

## 十个必踩的坑

1. **少写引号**：`rm -rf $dir/`、`[ $x = 1 ]` 在变量为空时会变成灾难。
2. **等号两边加空格**：`a = 1` 直接报 `command not found`。
3. **`[` 内缺空格**：`[ "$a" = "$b" ]` 的每个记号之间都要空格。
4. **用 `>` 比较数字**：`[ 2 > 1 ]` 是重定向，会把文件清空。用 `-gt`。
5. **`for f in $(ls)`**：文件名带空格就废了。用 `for f in *`。
6. **`set -e` 不是万能的**：条件语句、`&&`、管道里的失败不会触发。
7. **CRLF 换行**：Windows 编辑过的脚本报 `bad interpreter: /usr/bin/env bash^M`，用 `dos2unix` 或编辑器切成 LF。
8. **`rm -rf "$var"/` 空变量**：用 `"${var:?}"` 兜底。
9. **macOS 自带 bash 是 3.2**：关联数组、`${var,,}` 都不支持，提前 `bash --version` 确认。
10. **`echo -e` 不可移植**：不同 shell 行为不同，用 `printf`。

## 怎么调试

```bash
bash -x script.sh          # 打印每条实际执行的命令
bash -n script.sh          # 只做语法检查，不执行
```

脚本内部局部开启：

```bash
set -x      # 开始追踪
...
set +x      # 停止追踪
```

最值得装的工具是 **shellcheck**，它能静态发现上面这些坑里的大部分：

```bash
shellcheck script.sh
```

也可以装进编辑器（VS Code 的 ShellCheck 扩展），写的时候就标红。

## 速记卡

```bash
#!/usr/bin/env bash
set -euo pipefail

name="value"            # 赋值，等号两侧无空格
echo "$name"            # 引用，加双引号
echo "${name:-default}" # 默认值
src="${1:?缺少参数}"     # 必填参数

if [ -f "$f" ]; then :; fi
if [[ $x == A* ]]; then :; fi

for f in *.txt; do :; done
while IFS= read -r line; do :; done < file.txt

f() { local x="$1"; echo "$x"; }

"$@"                    # 转发参数
$(cmd)                  # 命令替换
> /dev/null 2>&1        # 丢弃输出
exit 1                  # 退出码
```
