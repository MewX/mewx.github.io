---
ref: 2018-01-16-anti-crawler-ideas
lang: zh
translation_type: ai
translation_model: "Gemini"
translation_date: 2026-11-22
title: "关于反爬虫框架的一些想法"
subtitle: "正在做一个网站，想把里面的数据保护好。"
---

下面这些想法基本源于我自己的经验。我也参考了一些现有的中文技术文章，毕竟国内的商业 Web 安全对抗非常普遍，水准也很高。
不过不好意思，因为过了一段时间了，当初参考的原文链接我都找不全了。

## 加密 ID

容易实现。

通常 URL 的格式长这样：

```text
https://xxxx/id=123
```

要是让我来爬这种网站，我一般直接写个 `for` 循环把整个 ID 范围遍历一遍就行了。
这样连列表页都不用爬，因为 ID 本身就有规律可循。

要对 ID 进行加密其实很容易，只要在服务端查询时解密一下就行。
加解密算法有很多种，基本上任何安全的对称或非对称加密算法都可以。
这样一来，URL 就会变成：

```text
https://xxxx/id=3d030632fb3c9653
```


这么做的好处在于不会拖慢数据库查询，因为最终执行 SQL 查询时，ID 已经从 `3d030632fb3c9653` 还原成 `123` 了。

它也很安全，因为服务端使用的密钥可以设得很长，不容易被猜到。
另外，千万别在网页上暴露任何与数据库相关的信息，这也能在一定程度上保护你的算法。


顺便一提，我还见过一个很有意思的例子：

```text
http://xxx/pm/ZGphbmdvIOWPjeeIrOiZqw==.html
```

这个 URL 用 Base64 也太明显了，随手就能解开，非常不推荐直接拿来加密 ID。
不过用它来编码加密后的密文倒是没问题，比如 `3d030632fb3c9653` 编完之后变成 `PQMGMvs8llM=`，还更短了：

```text
https://xxxx/id=PQMGMvs8llM=
```


## 动态密钥请求链

较难实现。

先定义一套页面跳转规则，每次跳转都需要带上服务端下发的密钥。
例如：

```text
https://xxxx/id=3d030632fb3c9653&key=a817f6s9
```

这个 key 可以采用链式加密，能够还原出 `Http Header: Referrer` 中的来源页面 URL 或某个标识符。
服务端会校验这个 key 并尝试还原出跳转前的 URL。
如果来源 URL 符合我们预先定义的`规则`，就放行请求；否则返回 HTTP 400 或者假数据之类的。

这种方案还有个额外好处：URL 复制出去后依然有效，因为从本质上讲这个请求还是静态的。


## 假数据

很难实现。

在前面`动态密钥请求链`一节提到的非法请求场景下，返回一些以假乱真的数据。
这类页面可以由程序自动生成，比如用机器学习模型，甚至简单的规则算法来拼出看起来有模有样、还挺有趣的页面。
这招能把写爬虫的人气到吐血，啊哈哈哈哈哈哈。

另外，同一个非法请求每次应该返回固定的一份假数据。不然爬虫只要多请求两次，一眼就能看出这是动态生成的假数据。


## 页面加载后再渲染

容易实现。

使用 AJAX 或者干脆用 JS 代码把数据写入网页。
这就跟以前防垃圾邮件的[`邮箱编码器`](http://hivelogic.com/enkoder/index.php)很像。

网页里会包含类似下面这样的代码：

```javascript
<script type="text/javascript">
//<![CDATA[
<!--
var x="function f(x){var i,o=\"\",ol=x.length,l=ol;while(x.charCodeAt(l/13)!" +
"=49){try{x+=x;l+=l;}catch(e){}}for(i=l-1;i>=0;i--){o+=x.charAt(i);}return o" +
".substr(0,ol);}f(\")621,\\\"v|pckv&iy<;:771\\\\bcFED130\\\\f400\\\\][B\\\\\\"+
"\\@320\\\\020\\\\mHWV020\\\\XHOCJRU230\\\\\\\\\\\\[Z330\\\\Okrt}v8E%qsg|3s-" +
"2'`ai771\\\\c{771\\\\)rkanwbo230\\\\\\\"(f};o nruter};))++y(^)i(tAedoCrahc." +
"x(edoCrahCmorf.gnirtS=+o;721=%y;2=*y))y+621(>i(fi{)++i;l<i;0=i(rof;htgnel.x" +
"=l,\\\"\\\"=o,i rav{)y,x(f noitcnuf\")"                                      ;
while(x=eval(x));
//-->
//]]>
</script>

```

执行完这段脚本后，它就会变成真正的 HTML 代码。

这招能挡住简单的 `HTTP Request` 爬虫，因为必须执行脚本后才能看到真实数据。
不过，如果写爬虫的人用的是 `NodeJS`，破解起来就不算太难了。
这种情况下，你可能需要在下发网页之前先对 JS 代码做混淆处理。


## Cookie 过期策略

容易实现。

很简单，如果一个 Cookie 超过一小时没有被请求使用，就让它过期。
这能给写爬虫的人多加一道坎，逼着他们不得不去分析你的 Cookie 过期机制。


## 人工智能 reCAPTCHA 验证码

容易实现。

然而，上面所有手段都防不住 `selenium` 这种无头浏览器驱动引擎。
传统的图形验证码如今已经不够结实了，爬虫用机器学习就能比较轻松地破解。
**上个月**我试过用 `selenium` 去破 Google 的 `reCaptcha` 和阿里的`滑动验证`，结果都失败了。
我还没试过的最后一招是用`鼠标轨迹模拟器`，把我的真实鼠标移动轨迹录下来再在网页上回放。

总体来说，这类验证码极难攻破。虽然会稍微降低一点用户体验的流畅度，但它能非常可靠地保护网站免受爬虫侵扰。

因此，对于预计用户会停留较长时间的页面，推荐使用这种方案。

**对于中国大陆用户来说，Google 的服务是不可用的。所以当服务端检测到国内 IP 时，建议改用替代方案——极验（[`GeeTest`](http://www.geetest.com/apply.html)）。**


## 屏蔽 User-Agent（U/A）

容易实现。

对于一些已知的爬虫 User-Agent，显然应该直接拦截或者返回假数据。
下面这些 User-Agent 应该加入黑名单：

```text
FeedDemon
Indy Library
Alexa Toolbar
AskTbFXTV
AhrefsBot
CrawlDaddy
CoolpadWebkit
Java
Feedly
UniversalFeedParser
ApacheBench
Microsoft URL Control
Swiftbot
ZmEu
oBot
jaunty
Python-urllib
lightDeckReports Bot
YYSpider
DigExt
HttpClient
MJ12bot
heritrix
EasouSpider
Ezooms
```


## 用 robot.txt 阻止搜索引擎抓取

不太容易实现。

搜索引擎有时候也会带来麻烦。如果你有需要保护的数据，可以在 `robot.txt` 里写明规则，告诉搜索引擎不要抓取你的某些页面。


## 拆分部署代码

很难实现。

你可以写个工具，把准备返回的 HTML 文件随机拆成好几小块，再用 AJAX 加载拼接。
搭配 `iframe` 也是个好主意，可以大幅增加使用 `selenium` 抓取的难度。

这个思路就是通过提高网页复杂度来拉长对方的分析时间，但同时也会增加我们自己的开发成本。


## 封禁 IP 池

最好别用。

公开的代理 IP 倒是可以封（当然这就需要我们自己去爬免费代理 IP 网站了哈哈），但尽量不要一刀切地封禁普通 IP，因为 4G 移动网络的 IP 是动态分配的，很难判断这个用户到底是不是宽带固定 IP。

千万别轻易封 IP。


----

上了 reCAPTCHA 之后，其实就没必要再折腾更多反爬手段了，因为继续投入的成本太高。
看看这个项目最后会做成什么样吧~ 说不定这个点子哪天就演变成一个后端框架了呢 :P 谁知道呢
