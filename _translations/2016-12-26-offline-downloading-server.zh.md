---
ref: 2016-12-26-offline-downloading-server
lang: zh
translation_type: ai
translation_model: "Gemini"
translation_date: 2026-11-22
title: "搭建我的离线下载服务器"
subtitle: "学校的学术 VPS 不给 root 权限，不过我有办法绕过去 :P"
---

“离线下载”在国内是个家喻户晓的词。它指的是一种让你提交下载任务后，由服务器先帮你把文件下好、再供你高速取回的服务。

不过问题在于，我实在不喜欢这类下载客户端本身。里面全是广告，我连碰都不想碰。而且有些网盘服务不允许使用第三方客户端下载，所以常规的离线下载方式根本下不了网盘里的大文件。说白了，这也是一种垄断行为。拿`百度网盘`举个例子，它的下行带宽被限速到了 256KBps。你要是想下个大文件，就只能一直开着电脑挂着官方客户端慢慢拖。挺不厚道的，但谁让人家提供免费服务呢。

今天，我就来给`百度网盘`里的文件安排上离线下载。用到的工具是 [`BaiduPCS`](https://github.com/GangZhuo/BaiduPCS) 和 `Linux screen`。

----

## 让 BaiduPCS 在无 root 权限的 Linux 系统上运行

按照 GitHub 上的文档说明，它依赖 `openSSL` 等几个软件包。但学校的学术 VPS 不允许我用系统包管理器安装软件。

一开始，我想着可以在另一台 Linux 电脑上做`静态编译`。但后来我改主意了，因为那样我就得自己折腾维护 `makefile`，可不是件轻松活。

最后，我决定想办法指定用户级的库搜索路径，查了下可以通过`设置 LD_LIBRARY_PATH 环境变量`来实现。更多细节可以参考[这里](http://www.tldp.org/HOWTO/Program-Library-HOWTO/)。

----

起初，我在自己的 Linux 上编译好项目，然后通过 SCP 把可执行文件传到了学校的学术 VPS 上。一运行，提示找不到某某版本号的动态库。于是我就用下面这条命令从现有机器上把它找出来：

    cd /
    find | grep libcrypto.so.1.0.0

拿到完整路径后，再用 SCP 传过去——如此反复，直到所有依赖问题全部解决。

我把所有运行时依赖库都放在了 `~/libs` 目录下，所以需要指定库路径并配置好环境变量。

因为这台 Linux 用的是 `CShell`，所以我需要编辑 `.cshrc` 并加上下面这一行：

    setenv LD_LIBRARY_PATH /....../libs
    source ~/.cshrc

这样程序应该就能正常运行了。就我的情况而言，我把编译机某个目录下的所有库文件都拷了过来，结果一次跑通。

## 开始离线下载

要进行离线下载，我们需要先启动一个 `screen` 会话。通常我习惯这样运行：

    screen -R baidu/xxxx xxxxx

接下来照着用户手册操作，你就知道怎么下载文件啦。

## 附：解压 ISO 文件速查

你懂的，有时候你得在没有 `su` 权限的情况下解压 ISO 文件。:P

    xorriso -osirrox on -indev image.iso -extract / extracted_iso_image
