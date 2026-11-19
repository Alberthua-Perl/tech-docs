# <img src="images/rocky-linux-wordmark.svg" style="width:18%"> Rocky Linux 9.8 安装部署交付

## 文档说明

本文档用于说明 Rocky9.8 系统的主要安装步骤，可用于各类平台或应用的部署。安装系统所用的 ISO 镜像下载、引导盘烧录以及安装启动步骤在文档中不再赘述。

## 文档目录

- [ Rocky Linux 9.8 安装部署交付](#-rocky-linux-98-安装部署交付)
  - [文档说明](#文档说明)
  - [文档目录](#文档目录)
  - [1. 系统磁盘分区：LVM 逻辑卷模式](#1-系统磁盘分区lvm-逻辑卷模式)
  - [2. 选择系统支持的语言：简体中文 + English (United States)](#2-选择系统支持的语言简体中文--english-united-states)
  - [3. 选择安装的软件包](#3-选择安装的软件包)
  - [4. 设置时间与时区](#4-设置时间与时区)
  - [5. 设置主机名](#5-设置主机名)
  - [6. 设置 root 与普通用户](#6-设置-root-与普通用户)
  - [7. 启动安装过程](#7-启动安装过程)
  - [8. 安装后重启系统](#8-安装后重启系统)
  - [9. 安装后初始化设置](#9-安装后初始化设置)

## 1. 系统磁盘分区：LVM 逻辑卷模式

此处使用 **LVM 模式** 进行系统磁盘分区目的在于后期能有效地扩展系统中指定的文件系统，比如，/、/var、/home 等目录挂载的文件系统。

![rocky-install-1](images/rocky-install-1.JPG)

![rocky-install-2](images/rocky-install-2.JPG)

无论是物理机裸金属安装，还是虚拟化引导安装，均可选择使用 **BIOS** 或 **UEFI** 引导方式。以下为 UEFI 引导方式，必须先选择 **/boot/efi** 作为挂载点，进入分区容量大小的指定。

![rocky-install-3](images/rocky-install-3.JPG)

![rocky-install-4](images/rocky-install-4.JPG)

创建完 /boot/efi 挂载的分区后，再创建 /boot 目录挂载的分区。

![rocky-install-5](images/rocky-install-5.JPG)

![rocky-install-6](images/rocky-install-6.JPG)

创建根目录挂载的分区。

![rocky-install-7](images/rocky-install-7.JPG)

此步操作中请注意，需要设置创建 **自定义卷组 rootvg**，然后在此卷组中创建各个逻辑卷，可参考以下步骤执行。

![rocky-install-8](images/rocky-install-8.JPG)

![rocky-install-9](images/rocky-install-9.JPG)

![rocky-install-10](images/rocky-install-10.JPG)

创建 /var 目录挂载分区。

![rocky-install-11](images/rocky-install-11.JPG)

![rocky-install-12](images/rocky-install-12.JPG)

创建 /home 目录挂载的分区。

![rocky-install-13](images/rocky-install-13.JPG)

![rocky-install-15](images/rocky-install-15.JPG)

创建 SWAP 分区。

![rocky-install-16](images/rocky-install-16.JPG)

![rocky-install-17](images/rocky-install-17.JPG)

创建分区后进行格式化为文件系统。

![rocky-install-18](images/rocky-install-18.JPG)

## 2. 选择系统支持的语言：简体中文 + English (United States)

![rocky-install-19](images/rocky-install-19.JPG)

![rocky-install-20](images/rocky-install-20.JPG)

## 3. 选择安装的软件包

![rocky-install-21](images/rocky-install-21.JPG)

![rocky-install-22](images/rocky-install-22.JPG)

![rocky-install-23](images/rocky-install-23.JPG)

## 4. 设置时间与时区

![rocky-install-24](images/rocky-install-24.JPG)

![rocky-install-25](images/rocky-install-25.JPG)

## 5. 设置主机名

![rocky-install-26](images/rocky-install-26.JPG)

此处可不配置网络，等到安装完成进入系统后再自行配置实际网络。

![rocky-install-27](images/rocky-install-27.JPG)

## 6. 设置 root 与普通用户

![rocky-install-28](images/rocky-install-28.JPG)

![rocky-install-29](images/rocky-install-29.JPG)

![rocky-install-30](images/rocky-install-30.JPG)

## 7. 启动安装过程

![rocky-install-31](images/rocky-install-31.JPG)

![rocky-install-32](images/rocky-install-32.JPG)

![rocky-install-33](images/rocky-install-33.JPG)

## 8. 安装后重启系统

![rocky-install-34](images/rocky-install-34.JPG)

## 9. 安装后初始化设置

首次登录系统设置需进入控制台（Console）以 root 用户或具有管理员权限的用户登录，执行以下命令进行设置：

> 注意：以下设置可作为参考步骤，实际命令参数根据具体环境进行调整。系统主机名与 IPv4 或 IPv6 地址请自行配置。

1️⃣ 关闭 Firewalld 防火墙并设置开机禁止自启用：

```bash
# systemctl stop firewalld.service
# systemctl disable firewalld.service
```

2️⃣ 永久关闭 SELinux：

```bash
# sed -ie 's/SELINUX=enforcing/SELINUX=disabled/' /etc/selinux/config
# grubby --update-kernel ALL --args selinux=0
```

3️⃣ 配置上游 NTP 时间同步服务器：可设置实际上游的 NTP 服务器地址

```bash
# vim /etc/chrony.conf
...
server  ntp1.aliyun.com  iburst
...
# systemctl enable --now chronyd.service
# systemctl restart chronyd.service
# chronyc sources -v

  .-- Source mode  '^' = server, '=' = peer, '#' = local clock.
 / .- Source state '*' = current best, '+' = combined, '-' = not combined,
| /             'x' = may be in error, '~' = too variable, '?' = unusable.
||                                                 .- xxxx [ yyyy ] +/- zzzz
||      Reachability register (octal) -.           |  xxxx = adjusted offset,
||      Log2(Polling interval) --.      |          |  yyyy = measured offset,
||                                \     |          |  zzzz = estimated error.
||                                 |    |           \
MS Name/IP address         Stratum Poll Reach LastRx Last sample
===============================================================================
^* 47.96.149.233                 2   6     7     1  +1669us[-1825ms] +/-   19ms
#查看同步的 NTP 时间同步服务器状态

# hwclock -w
#将系统时间写入主板硬件时间
```
