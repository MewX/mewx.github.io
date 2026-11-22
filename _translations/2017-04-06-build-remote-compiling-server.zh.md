---
ref: 2017-04-06-build-remote-compiling-server
lang: zh
translation_type: ai
translation_model: "Gemini"
translation_date: 2026-11-22
title: "搭建远程编译服务器"
subtitle: "不想装 2GB 的 LaTeX 编译器，于是用 shell、ssh 和 scp 搭了个远程编译服务器"
---

我有个 LaTeX 作业要写，但实在不想在自己笔记本上装 `tex live`，因为它包含成千上万个小文件——不装它说不定还能稍微保护一下我的硬盘。于是我得另寻他法来编译 LaTeX 文件。

一开始，我选了 `Overleaf`——一个在线 LaTeX 工具平台。在学校用的时候体验还不错，但一回到家，由于网速太慢，它经常拿旧版本把我的新内容给覆盖掉。也就是说，它在弱网环境下很不稳定。

于是，我开始琢磨直接利用学校的共享服务器，去年那上面就已经装好 `tex live` 了。

## 免密登录

每次用 `ssh` 或 `scp` 都要输密码，这样就没法实现一键操作了。所以第一步就是去掉密码验证，做法就跟配置 `git push key` 一样。

    cd ~/.ssh
    cat id_rsa.pub

*注意：如果你没有这个文件或目录，请参考这篇[文章](https://git-scm.com/book/en/v2/Git-on-the-Server-Generating-Your-SSH-Public-Key)。*

执行完就能看到公钥了。然后把它复制/追加到学校共享服务器的 `~/.ssh/authorized_keys` 文件里。**（注意：公钥内容只有一行）**

现在，我再访问那台服务器就不用每次都输密码啦。

## 自动化流程

接下来就是让整个过程自动跑起来。

### 流程

大致流程如下：

    我：push 到 GitHub
    学校服务器：从 GitHub pull
    学校服务器：编译
    我：从学校服务器拉取成品

### 访问私有 Git 仓库

思路是这样的：GitHub 为每个项目提供了 Deploy Key 设置，允许用户配置只有 `pull` 权限的 SSH 密钥。学校的共享服务器毕竟不是完全可信的，我可不想把我整个账号的权限都交给它。

### 在本地电脑上远程执行脚本

我想直接把命令传给 `ssh` 执行。查了一下找到[这个方法](http://stackoverflow.com/a/2732991/4206925)：

    ssh user@remote 'bash -s' < local_script.sh

用这条命令，我就能直接把本地脚本里的命令放到远程服务器上跑。

## 脚本内容

下面是具体的文件内容。

### remote_old.sh

    cd ~/Codes/ec-groupwork/reports/report1
    git pull
    pdflatex main.tex

### pull_old.sh

    ssh user@remote 'sh -s' < remote_old.sh
    scp user@remote:~/Codes/ec-groupwork/reports/report1/main.pdf main.pdf

----

新版脚本直接跳过了 GitHub 服务器。

### remote.sh

    cd ~/Codes/ec-groupwork/reports/report1
    pdflatex main.tex

### pull.sh

    scp main.tex user@remote:~/Codes/ec-groupwork/reports/report1/
    ssh user@remote 'sh -s' < remote.sh
    scp user@remote:~/Codes/ec-groupwork/reports/report1/main.pdf main.pdf

**注意：我没用 bash，因为学校服务器跑的是 CShell。**

至此，我只要运行 `./pull.sh` 就能轻松完成编译并把 `.pdf` 文件拉回本地啦~~~ 为成功省下硬盘空间欢呼 ;) ！
