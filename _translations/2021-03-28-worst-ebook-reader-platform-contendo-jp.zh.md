---
ref: 2021-03-28-worst-ebook-reader-platform-contendo-jp
lang: zh
translation_type: ai
translation_model: "Gemini"
translation_date: 2026-11-22
title: "破解最烂的电子书平台 —— ConTenDo.jp"
subtitle: "买了书却不让用别的软件看！于是我干脆把它的阅读器 ConTenDo Viewer 给破解了。"
---

## TL;DR

- **Do not buy any books from [ConTenDo.jp](https://contendo.jp/); otherwise check this article on how to remove the encryptions.**
- **千万不要在 ConTenDo.jp 上买书，但是买了的话看本教程可以破解书籍加密！**
- **ConTenDo.jp から本を購入しないでください。 それ以外の場合は、暗号化を削除する方法についてこの記事を確認してください。**

如果你也遇到了同样让人抓狂的情况，想把已经买好的书无加密地下载下来？
欢迎在评论区留言，我觉得我应该能帮到你。

我可能会考虑专门为这个平台做一个解密工具，
不过很遗憾，这完全取决于我有没有业余时间。
这是我用来解密已购电子书的 [**概念验证（PoC）代码**](https://github.com/MewX/contendo-viewer-decryptor)。**（使用前请先理解代码逻辑。）**

它的客户端技术栈如下：
- 桌面端（Windows/Linux/MacOS v1.6.3）：Java 12 + JavaFX。
- 移动端（Android/iOS v1.2.2）：Cordova + JNI。

该平台（客户端）使用的加密方式：
- `<user_dir>/<user_name>/.ConTenDoViewer/` 目录下的大部分文件：未加密。
- `<user_dir>/<user_name>/.ConTenDoViewer/info`：一个序列化后的 Java 12 对象，
  里面包含每本书各自不同的解密密钥（经 AES 加密）、
  一个随机的 int64 数字（它的 MD5 校验和就是你的 AES 私钥），
  以及更多账户信息（如登录状态、过期时间等）。
- 电子书文件（`*.pdf` 和 `*.epub`）：
  - EPUB：本质是 zip 压缩包，加密作用于其中的每一个单独文件
  - PDF：对整个文件加密
  - 单文件加密规则：
    - 小于 1024 字节：不加密
    - 否则：可能被加密，采用自定义的异或（XOR）和位移（Bitwise-shift）算法
      （加密文件的大端序魔数为：`0x43444546` 或 `0x49474546`）
- 其他电子书格式：不支持

我用到的工具：
- WSL 2 上的 VSCode，用于搜索代码。
- [JD-GUI](http://java-decompiler.github.io/) v1.6.6，用于反编译 JAR 包。
- [CFR](https://github.com/leibnitz27/cfr) v0.151，用于以另一种方式反编译 JAR 包。
- 010 Editor：十六进制编辑器。
- Fiddler：抓包及代理工具。

代码经过了混淆，直接复制粘贴复用起来很麻烦
（比如 Java 的包名和类名重名冲突）。:-(

## 事情是怎么开始的？

最近我在学日语，想找一本理想的入门教材。
因为我的母语是中文，所以更倾向于中文教材。

### 寻找教材

市面上有不少专门针对 JLPT（日本语能力测试）的热门教材。
不过我学日语不是为了考级，只是想点亮一项新技能而已。
常见教材有（供参考）：
- 「みんなの日本語」（即《大家的日语》）
- 《新版 标准日本语》

一番搜寻之后，我发现了另一套看起来更适合我的书：
- 「ニュー・システムによる日本語」和「ニュー・システムによる日本語　続編」
- 英文版：_New System Japanese (English Edition)_ 和 _New System Japanese Sequel (English Edition)_
- 繁体中文版：《ニュー・システムによる日本語（中国語・英語版）》
- 简体中文版：《海老原日本語》（已绝版）

顾名思义，这套书采用了“新体系（_new system_）”来教日语，
重点在于更实用地讲解日语学习中公认最难的动词部分。
作者是海老原峰子（Minoko Ebihara），一位在新加坡任教的日语教育家。

### 找样章与购买

有了目标之后，我想先找些样章看看，
确认一下这是不是我想要的那本书。
可惜这套书远没有前面那两本那么热门。

去[亚马逊日本](https://www.amazon.co.jp/gp/product/4877986367/)查了一下价格，
售价 3080 日元，而且不支持国际直邮。
看来这次日亚是指望不上了。

<center><img src="{{ site.baseurl }}/imgs/202103/amazon-co-jp.png" style="max-width:100%;"/></center>

听一位 [YouTuber](https://www.youtube.com/watch?v=UYOnEsBg2hQ) 说
他们也卖电子版。
于是我顺利找到了他们的[官方电子书店](https://newsystemjapanese.wixsite.com/patented/textbooks)，
开在一个叫 _the base_ 的平台上，类似 eBay。

1870 日元的价格试错成本不高，所以我试着买了一本。
然而官网居然拒了我的旅行货币卡（Travel Money Card）……
我也给银行打了电话，等了整整 40 分钟，连个人工客服都没接通。

于是我只好另找其他渠道，结果就碰上了 ConTenDo……

### ConTenDo 电子书平台

ConTenDo.jp（電子書籍サイト \[コンテン堂\]）是一个提供电子书购买、租借和阅读的平台。

我发现这本书在 ConTenDo 上也有售，而且价格一样，
于是新注册了个账号把书买了下来。
好消息是他们接受了我的 Visa 卡。

噩梦就是从这里开始的。他们的网页上明明标注了电子书的文件大小，
所以我以为至少能把书下载下来。

<center><img src="{{ site.baseurl }}/imgs/202103/contendo-shop.png" style="max-width:100%;"/></center>

结果他们根本不让我下载电子书，
而是强制我用他们自家的 App 阅读。
其实如果 App 做得够好用的话，倒也无所谓；
但问题是我平时习惯把教材打印出来做笔记。

对我来说，这个 App 简直一无是处：
- 我买的这本书通篇都是图片，根本没法选中或复制文字。
- App 不支持打印和复制功能。
- App 卡顿得要命，而且一堆 Bug。
- 它的 Android 客户端甚至没在澳大利亚区 Play Store 上架！

看看这界面：

<center><img src="{{ site.baseurl }}/imgs/202103/contendo-viewer.png" style="max-width:100%;"/></center>

种种槽点让我非常不爽，于是我申请了退款。
不出所料，对方回复称完全不可能退款。

这下我可彻底不爽了，我一定要把属于我的电子书完完整整地“拿”回来。

## 怎么把自己的书弄出来？

截屏！！！

没错，这招确实管用。
我花了 10 分钟，用 [Snipaste](https://www.snipaste.com/) 一页一页截了下来。
我设置了快捷键：

1. F1 - 开始截屏
2. Enter - 全屏截图
3. 右方向键 - 下一页

<center><img src="{{ site.baseurl }}/imgs/202103/screenshot-approach.png" style="max-width:100%;"/></center>

接着用 ImageMagick 批量裁剪截图：

```shell
$ convert Snipaste/Snipaste_2021-03-27_22-15-37.png -crop 985x1394+787+3 "New System English (English + Chinese)/Snipaste_2021-03-27_22-15-37.png"
$ convert Snipaste/Snipaste_2021-03-27_22-19-17.png -crop 985x1394+787+3 "New System English (English + Chinese)/Snipaste_2021-03-27_22-19-17.png"
$ convert Snipaste/Snipaste_2021-03-27_22-21-08_0.png -crop 985x1394+787+3 "New System English (English + Chinese)/Snipaste_2021-03-27_22-21-08_0.png"
$ convert Snipaste/Snipaste_2021-03-27_22-15-42.png -crop 985x1394+787+3 "New System English (English + Chinese)/Snipaste_2021-03-27_22-15-42.png"
$ convert Snipaste/Snipaste_2021-03-27_22-19-18.png -crop 985x1394+787+3 "New System English (English + Chinese)/Snipaste_2021-03-27_22-19-18.png"
...
```

最后，用任意 PDF 生成工具（比如 ImageMagick、Adobe Acrobat 等）合并即可。

## 逆向分析

### 初步排查

最开始的想法是先找到客户端下载到本地的文件。

因为我用的是 Windows 10，所以我依次排查了几个常见路径：
- `<user_dir>\AppData\Local`：大多数软件通常用来存放数据的位置。
- `<app_install_dir>`：一般不会放这里，因为写入需要管理员权限。
- `<user_dir>\.config\`：较新的类 \*nix 系统常用路径。
- `<user_dir>\<hidden_dir>`：老派类 \*nix 系统常用路径。

最后定位到的目录是 `<user_dir>/.ConTenDoViewer/`，文件结构如下：

```text
.ConTenDoViewer/
├── books
│   ├── user
│   │   ├── J<numbers>.S.epub
│   │   └── ... more books
│   └── web
│       └── user_mailprovider.com
│           ├── J<numbers>
│           │   └── thumb_small
│           ├── ... more books
│           │   └── thumb_small
│           ├── items
│           └── sort
├── config
├── fonts
│   └── ... more fonts
├── info
└── pid
```

由此可知，被加密的文件就是：
- ./info
- ./books/../\*.epub

一开始我并没意识到 epub 文件是加密的，因为用 unzip 竟然能直接解压读取。
但当我试了好几款不同的 epub 阅读器（Adobe Digital Editions 和静读天下专业版 / Moon+ Reader Pro）时，统统打不开。

于是我把 EPUB 解压出来，挨个查看里面的文件，
这才发现里面的单个文件都被加密了。
而且每个文件的头部看起来都有一些关键字段：

<center><img src="{{ site.baseurl }}/imgs/202103/encrypted-header.png" style="max-width:100%;"/></center>

### 网络抓包

看到加密，我第一反应肯定是和某种密钥交换算法有关。

于是我在 Windows 上配置了 Fiddler 准备抓取密钥文本，
然而根本抓不到预期的网络包。

没办法，我只好深入翻了一下软件的安装目录。
好家伙，里面居然自带了一个 JDK 目录！

我又用 7-zip 看了一下它的可执行文件到底是什么来头，
结果发现本质上就是个 JAR 包。
这下事情就好办多了，因为我完全可以直接用 `java -jar <proxy> *.jar` 来指定代理。

可尴尬的是，我的 Windows 上没装 JDK，
JDK 都装在 WSL 2 里。;-(

我还试着用 RDP 连上 WSL 2 想直接在里面跑起来，
结果我装的 JDK 11 不包含 JavaFX，根本无法直接运行。

考虑到在 Windows 宿主机和 WSL 2 之间折腾代理配置也挺麻烦的，
我便放弃了这条路。

### Java 反编译

既然是个 JAR 包，用 [JD-GUI](http://java-decompiler.github.io/) 反编译就是最直接的想法。
看到[代码](https://github.com/MewX/contendo-viewer-v1.6.3)经过了混淆，反而让我有点小兴奋。

_我喜欢挑战！_

想直接找到程序入口并不容易。
好在 JavaFX 和 Android 一样，在配置代码混淆时必须把类似 Activity 的类排除在外。

因此，在 `package net.zamasoft.reader.shelf` 包下有好几个 Controller 类，
它们就相当于 Android 里的 Activity。
另外，如果你熟悉 JavaFX，应该知道它还有名为 `*.fxml` 的布局文件。
我没把它们上传，不过你可以直接解压 [JAR 文件](https://github.com/MewX/contendo-viewer-v1.6.3/releases/tag/v1.6.3) 自己看。

由于 JD-GUI 查交叉引用实在太难用了，
我花了相当长的时间才理清楚到底发生了什么。
基本上全靠在脑子里“人肉调试”函数调用栈，笑死（LMAO）。
当时看起来就像这样：

<center><img src="{{ site.baseurl }}/imgs/202103/jd-gui-debugging.png" style="max-width:100%;"/></center>

有一点要特别提一下：JD-GUI 有时候会反编译出错。
所以我又找了另一个叫 [CFR](https://github.com/leibnitz27/cfr) 的工具作为交叉对照参考。
用 VSCode 看 CFR 反编译出来的代码大概是这个样子：

<center><img src="{{ site.baseurl }}/imgs/202103/vs-code-while-debugging.png" style="max-width:100%;"/></center>

### 移动端调试

你也知道，看这些混淆代码实在太折磨人了，
所以我顺手也看了一眼 Android 客户端，想看看会不会好搞一点。

我用 dex2jar 和 jd-gui 反编译了一下，结果发现 Android 端对我来说反而更复杂——
它用了我并不熟悉的 Cordova 框架。

不仅如此，它还用了一堆 JNI 动态库，这让我更难把逻辑移植到我的[概念验证（PoC）代码](https://github.com/MewX/contendo-viewer-decryptor)里。

所以我最终还是放弃了移动端这条路线。

有意思的是，Play Store 上的用户评价和我想的一模一样：

<center><img src="{{ site.baseurl }}/imgs/202103/play-store-reviews.png" style="max-width:80%;"/></center>

### 加密原理详解

正如前面提到的，本地保存的文件有两部分是加密的。

PoC（概念验证）代码和解密工具可以在这里找到：
[https://github.com/MewX/contendo-viewer-decryptor](https://github.com/MewX/contendo-viewer-decryptor)。

#### info 文件

`info` 文件存储了用户的登录信息以及每本书的解密密钥，
本质上就是一个 _密钥库（keystore）_。

每本书都有各自独立的解密密钥。
每当 ConTenDo Viewer 遇到加密文件时，就会去查这个密钥库。

密钥库的结构是一个 HashMap：

```java
// The map can look like this:
// {
//   "3c9b6643958814859e22aef293d807ec": {..., encryption_key = "..."},
//   "c566fb3127e5b49b299e388924db71e6": {..., encryption_key = "..."},
// }
HashMap<String, String> bookIdToDecryptionKeyMap;
```

书籍 ID 位于文件偏移 0x1C 到 0x3B（包含两端）：
```text
# Example 1 ID: 3c9b6643958814859e22aef293d807ec
0000h: 43 44 45 46 01 00 00 00 00 00 00 00 63 36 38 30  CDEF........c680 
0010h: 66 66 35 64 63 36 38 30 66 66 35 64 33 63 39 62  ff5dc680ff5d3c9b 
0020h: 36 36 34 33 39 35 38 38 31 34 38 35 39 65 32 32  6643958814859e22 
0030h: 61 65 66 32 39 33 64 38 30 37 65 63 01 03 04 01  aef293d807ec.... 

# Example 2 ID: c566fb3127e5b49b299e388924db71e6
0000h: 49 47 45 46 02 00 00 00 00 00 00 00 ED 03 00 00  IGEF........í... 
0010h: 80 00 00 00 00 01 00 00 00 00 00 00 63 35 36 36  €...........c566 
0020h: 66 62 33 31 32 37 65 35 62 34 39 62 32 39 39 65  fb3127e5b49b299e 
0030h: 33 38 38 39 32 34 64 62 37 31 65 36 00 00 00 00  388924db71e6.... 
```

在 `info` 文件的开头还有一个随机的 `Long` 数值，
那就是用来解码密钥库的 AES 加密密钥源。

详细代码可以在[这里](https://github.com/MewX/contendo-viewer-decryptor/blob/b6af72d2a139770ec929725fc29d3f7251039894/Main.java#L52-L61)看到：

```java
// Note, the key changes everytime because it's random.
// It's at the beginning of info file.
byte[] builtSecretKey = buildSecretKey(6874628185188049249L);
MessageDigest messageDigest = MessageDigest.getInstance("MD5");
SecretKeySpec secretKeySpec = new SecretKeySpec(messageDigest.digest(builtSecretKey), "AES");
Cipher cipher = Cipher.getInstance("AES");
cipher.init(2, secretKeySpec);
ObjectInputStream objectInputStream = new ObjectInputStream(new CipherInputStream(fileInputStream, cipher));

long secretKey = objectInputStream.readLong();
HashMap<String, com.b.a.b.a> n = (HashMap<String, com.b.a.b.a>) objectInputStream.readObject();
// Note: com.b.a.b.a.a.f() is the decryption key.
```

#### 电子书文件

既然拿到了书籍的解密密钥，我们就可以着手解密电子书文件了。

ConTenDo Viewer 只支持 EPUB 和 PDF 两种格式。代码会先检查文件大小：
- 如果文件小于 1024 字节，则未加密。
- 如果文件头部没有对应的魔数（magic number），则未加密。

大端序魔数如下：
- `0x43444546`（文本形式为 CDEF），或
- `0x49474546`（文本形式为 IGEF）。

加密算法在每个加密文件的前 1024 字节中存放了一张码表。
同一本 EPUB 里的每个加密文件，从 `0x3C` 到 `0x400`（不含）这一段字节始终是相同的。
结合解密密钥，我们就能将文件还原出来。

具体实现代码在[这里](https://github.com/MewX/contendo-viewer-decryptor/blob/b6af72d2a139770ec929725fc29d3f7251039894/com/b/a/a/a/c/a.java#L63-L77)。
使用方式如下：

```java
// https://github.com/MewX/contendo-viewer-decryptor/blob/b6af72d2a139770ec929725fc29d3f7251039894/Decrypt.java#L57-L68
net.zamasoft.reader.book.a.b randomAccessFile = new net.zamasoft.reader.book.a.b(file);
ArrayList<Byte> bytes = new ArrayList<>();
while (!randomAccessFile.isEOF()) {
    byte b = (byte) randomAccessFile.read();
    bytes.add(b);
}
assert randomAccessFile.length() == bytes.size();
byte[] bs = new byte[bytes.size()];
for (int ii = 0; ii < bs.length; ii++) {
    bs[ii] = bytes.get(ii);
}
return bs;
```

### 验证结果

既然已经写好了用于解密加密文件的[工具](https://github.com/MewX/contendo-viewer-decryptor)，
那就来验证一下到底行不行。

我拿自己买的那本书试了一下。解密前：

<center><img src="{{ site.baseurl }}/imgs/202103/new-system-book-encrypted.png" style="max-width:80%;"/></center>

解密后：

<center><img src="{{ site.baseurl }}/imgs/202103/new-system-book-decrypted.png" style="max-width:100%;"/></center>

注意：文本采用的是 UTF-8 编码，所以如果看到乱码先别慌。

<center><img src="{{ site.baseurl }}/imgs/202103/charset-settings.png" style="max-width:100%;"/></center>

再放另一个测试样本（使用了不同的解密密钥）：

```shell
$ java Decrypt /mnt/r/comic.S /mnt/r/asdf2
```

<center><img src="{{ site.baseurl }}/imgs/202103/another-decryption.png" style="max-width:100%;"/></center>

## 一点心得

如果这篇文章帮到了你，或者你需要我义务帮忙解密你的电子书，
欢迎在下方留言。

至于我自己，以后买书之前一定会先确认清楚平台到底好不好用，再决定要不要掏钱。
