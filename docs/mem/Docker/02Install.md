---
title: Docker安装
createTime: 2026/03/21 13:41:24
permalink: /mem/l30s6utu/
---
## windows安装

:::steps
1. 开启虚拟化平台
2. 安装所需的后端组件
3. 安装Docker Desktop
:::

### 第一步：开启虚拟化
windows11 家庭版默认没有打开Hyper-V的选项，解决方法为在桌面新建`Hyper-V.cmd`的文件，文件内容如下：
```shell
pushd "%\~dp0"
dir /b %SystemRoot%\servicing\Packages\*Hyper-V*.mum >hyper-v.txt
for /f %%i in ('findstr /i . hyper-v.txt 2^>nul') do dism /online /norestart /add-package:"%SystemRoot%\servicing\Packages\%%i"
del hyper-v.txt
dism /online /enable-feature /featurename:Microsoft-Hyper-V-All /LimitAccess /ALL
```
然后右击该文件以管理员身份运行，等待命令执行，成功后重启电脑。  

依次点击开始—设置—应用—可选功能—更多windows功能，找到“Hyper-V”，勾选上，再找到“Virtual Machine Platform”勾选。（对应中文为“Windows虚拟机监控程序平台”和“适用于Linux的Windows子系统”）

### 第二步：安装WSL2
这里我们使用的后端组件为WSL2  

在控制台中输入命令：
```shell
wsl --install --web-download
```
等待wsl安装完成，最后会提示设置一个密码  

关闭窗口，重新打开执行`wsl --list`检测wsl 是否安装成功

### 第三步：安装Docker Desktop
前往[Docker官网](https://docs.docker.com/desktop/release-notes/)下载「Docker Desktop Installer.exe」安装程序

右键点击安装程序，选择「以管理员身份运行」。勾选`Use WSL2`选项

安装完成后，重启电脑

## 参考资料
1. [Windows 11：Docker Desktop 安装和配置指南](https://www.sysgeek.cn/install-docker-desktop-windows-11/)
2. [Windows11安装wsl 报错 已禁止 (403)](https://blog.csdn.net/qq_20124743/article/details/149139167)