---
ref: 2026-12-07-wenku8-android-v2-dev-notes
lang: en
translation_type: ai
translation_model: "Gemini"
translation_date: 2026-12-07
title: "Fighting AI with AI - Dev Notes on Wenku8 Android App 2.0"
subtitle: "The butterfly effect sparked by a viral fork"
---

## Prologue

Suddenly I realized I have something worth writing about this app again—and it's not going to be a short one, haha.
First, a quick recap of the previous posts I've already written about this app:
- [Ranting About Domestic Android App Markets](https://www.mewx.org/blog/201507/about-app-markets/)
- [Ranting About Domestic Android App Markets (Continued)](https://www.mewx.org/blog/201508/about-app-markets-again/)
- [History Is Always Strikingly Similar](https://www.mewx.org/blog/201508/history-is-always-similar/)
- [Prelude to the Great Copyright Era](https://www.mewx.org/blog/201512/the-great-copyrighted-time/)
- There's even a "maybe in my lifetime" side project: [Project PRPR](https://prpr.mewx.org/)

It has been over 12 years since I first started building the [Wenku8 Android](https://github.com/MewX/light-novel-library_Wenku8_Android) app back in university.
Back then, I was learning Android development and decided to build a passion project for practice—you can still find plenty of my ramblings in the [README.md](https://github.com/MewX/light-novel-library_Wenku8_Android).
Over these 12 years, I've maintained the app on and off, migrating from various Chinese app stores to Google Play, constantly patching it for Play Store policy compliance, and shipping 31 releases along the way (`v1.0` through `v1.30`).
You can tell from the GitHub commit history that the earliest files in the repo are already 11 years old.

Long story short: even I never imagined this project would live to see version 2.0!

## How It All Started

This entire story revolves around the API of a website called Wenku8.com.

### Where the API Came From

The story goes back to when I was a college sophomore. In 2013, there was an IoT competition called iCAN held in Wuxi (pictured below—an old photo stored for free by Google Photos).
I happened to pick up Android development for it, because our team built a Bluetooth ECG monitoring system paired with a mobile IoT ecosystem (mostly a proof-of-concept demo).

<center><img src="{{ site.baseurl }}/imgs/202612/IMG_20130926_151401.jpg" style="max-width:50%;"/></center>

Gradually, I started feeling like the open-source Android ecosystem had huge potential, but I didn't know what project to build.
I've been an otaku since high school—into manga, anime, and light novels—and during one stretch I was especially hooked on light novels, so I was using Wenku8 all the time.

Since I also came up doing fansub/fan-translation work in high school, I'd done plenty of passion projects, free tech sharing, and unpaid coding, so working for free felt completely natural to me.
I didn't overthink it back then; I just figured I'd be thrilled if I could build a product that actually had real users.
Wenku8 happened to be one of those sites that had Windows Phone and iOS apps, yet somehow no Android app.
And of course I was strictly an Android user. I waited a long time (easily a couple of years) with no official app in sight—and thinking my coding skills were terrible back then (honestly, they really were; I'd never even built anything with a thousand users), I never considered writing one myself.

After waiting for ages, I finally worked up the nerve to ask the site's webmaster if there was an Android developer spot I could claim:

<center><img src="{{ site.baseurl }}/imgs/202612/Snipaste_2026-12-06_22-07-19.png" style="max-width:100%;"/></center>

To my surprise, I got a reply the very same day—and just like that, it began:

<center><img src="{{ site.baseurl }}/imgs/202612/Snipaste_2026-12-06_22-08-04.png" style="max-width:100%;"/></center>

At first, the project wasn't open-source, mostly because I wasn't confident in my code.
Later, due to a few copyright-related scares (see the older posts linked at the top), I urgently needed to draw a clear line between myself and the website (I was still young, after all) to prove that I wasn't hosting any copyrighted content.
So I put the entire app's source code up on GitHub.
Eleven years ago, I really didn't have much industry experience—I didn't know how to hide the API code, so I open-sourced it along with everything else, figuring Android apps aren't hard to reverse-engineer anyway, so I might as well save everyone the trouble.

### How API v1 Got Compromised

For about seven or eight years nothing went wrong, and the webmaster tacitly let it slide.
Then last year—or the year before—the webmaster reached out to tell me the old API had been completely breached and the site was getting hammered by scrapers, obviously thanks to my open-source code.
He specifically named this app to be blocked:
- [15dd/wenku8reader](https://github.com/15dd/wenku8reader)
- [15dd/hikari_novel_flutter](https://github.com/15dd/hikari_novel_flutter) (the newer Flutter rewrite of the one above)

[The author, 15dd](https://github.com/15dd), is also building out of pure passion. I actually really admire people like that—especially seeing a reflection of my younger self in him.
He even wrote in his repo that he started the project back in vocational high school (March 2023) and is now a junior college student, and from the timeline you can tell he was still coding it the old-fashioned, hand-crafted way.
It's genuinely an admirable project, and I truly respect him—he's a worthy rival, and I hope life outside the open-source community treats him even better.
I'll quote his [README.md](https://github.com/15dd/wenku8reader/blob/main/README.md) here as a sign of respect:

> [@15dd](https://github.com/15dd) **Author's Ramblings**
>
> You might not believe it, but this software was written by a vocational school student like me (I was in vocational high school when I started, and I'm in junior college now). My coding skills aren't great—you can tell from the source code.
>
> I started writing this app in March 2023, which was also my first time touching Android development, learning as I built. Every day after school I'd rush straight home to my computer to refine the code, follow tutorials, and read docs. Getting stuck on things I didn't understand was definitely a headache, but overall the process was a blast. After two months, I shipped the first official release. I never imagined I could actually build an app and implement every feature I wanted—I was thrilled. After that first release, I kept learning, improving the app, fixing bugs users ran into, and pushing updates all the way to today.
>
> The current v3 major release went through a big refactor; the code quality is noticeably better than before, though there's still room to improve.

All that said, the one unfortunate part was that he was hitting my server.
Effectively, the webmaster and I were footing the bill for his users' traffic, which honestly wasn't fair to either of us.
Especially since my own app already bypasses website visits—in an era where traffic is king, that inevitably takes a real bite out of the site's ad revenue.

So to uphold the trust between the webmaster and me, I decided to overhaul the encryption scheme and route all app traffic through my own relay server.
**The old API would eventually be shut down, and the new API would only be called from my server.**

For this encryption algorithm, I even went out of my way to introduce JNI—something I had never, ever imagined touching...
Back when I wrote that encryption scheme, AI wasn't very capable yet; it was still pretty goofy and clueless.

### How API v2 Got Compromised

I figured sticking the protocol logic inside C++ would make it bulletproof.
What I didn't anticipate was how fast AI would evolve—learning leagues faster than a not-so-dumb human like me.
Before long, my new API had been quietly cracked and open-sourced too, and not just in one repo.

For quite a while, I was still feeling pretty smug about all the little tricks I'd hidden inside the protocol, such as:
- Implementing the hash function myself in C++ instead of calling a standard crypto library.
- Slicing the middle of the hash instead of taking the head or tail.
- Packing in tons of useless codenames to obfuscate reverse-engineering.
- Tightly binding the encrypted payload to the timestamp and embedding it in the version name, with a 3-minute sliding window—meaning at any given moment, three different version names would yield valid responses.
- Oh, and one more: my request parameters started with `&`. It was originally a string-concatenation bug, which accidentally became a feature—any request not starting with `&` had a 30% chance of getting slapped with a `429` server overload error!

The most direct trigger of this whole saga was [MikuFox](https://github.com/mikufoxxx)—a third-party developer who DM'd me on Telegram asking if he could use my API in [his app](https://github.com/mikufoxxx/Wenku8_Flutter).
At first I was stunned, because I had no idea the API had already been cracked again.
This developer is also a worthy rival: not only did he preserve the GitHub fork lineage, he walked me through exactly how he bypassed the encryption—turns out he just lifted my JNI `.so` library verbatim and invoked it directly to generate signed requests.
That's when it dawned on me: hand-rolled encryption schemes dreamed up by a human brain are both exhausting and insecure.
Every time I updated the app I had to recompile the native library—all pain, no gain.
So I was blunt with him: I didn't mind an open-source project using it, as long as the protocol and encryption algorithm weren't published; if they were made public, I'd have no choice but to rotate the encryption.
To his credit, he fixed it quickly. Up to that point, it wasn't a huge deal—**just doubled my server bill (no exaggeration).**

The final two straws that broke the camel's back, however, were:

1. I saw a multi-source reader plugin straight-up reverse-engineer my C++ encryption logic and open-source it.

    <center><img src="{{ site.baseurl }}/imgs/202612/reversed-algo.png" style="max-width:50%;"/></center>

2. People in my app's user group kept asking about bugs in MikuFox's version. Thanks to his innovative 3D bookshelf mode, his fork went viral on Douyin, and people even [started selling his app on Xianyu]({{ site.baseurl }}/imgs/202612/xianyu.jpg)! Obviously, all of that traffic turned straight into my server bill.

    <center><img src="{{ site.baseurl }}/imgs/202612/IMG_20261103_180456_501.jpg" style="max-width:50%;"/></center>


## AI Copying AI — Fighting Magic with Magic

Before rebuilding this app, I had mostly been working on [Doubak.com](https://doubak.com), a Douban backup tool.
It was a full-fledged project built purely through vibe coding, and it quickly became the go-to Douban backup tool out there.

On top of that, I had already used Claude Opus / ChatGPT Astra to add a bunch of local-bookshelf features to the legacy app (shipped in [v1.30](https://github.com/MewX/light-novel-library_Wenku8_Android/releases/tag/v1.30)).
Those were features I'd been putting off for years—like this [user request from 2018](https://github.com/MewX/light-novel-library_Wenku8_Android/issues/20).

### AI Spent 12 Hours Unsupervised Rewriting v2.0

Deciding to use Gemini 4 Carbon came purely from trying out Claude Opus 5.6 and ChatGPT 6 thoroughly over the past few months—
in the end, I found Gemini 4 Carbon genuinely awesome to work with, and felt like it could pull off something big!

That's when the battle for users kicked off in my head. Let's look at the numbers first:
- [My project](https://github.com/MewX/light-novel-library_Wenku8_Android), 11 years in the making: 3.8k stars
- [15dd's project](https://github.com/15dd/wenku8reader), 3 years in the making: 1.8k stars
- [MikuFox's project](https://github.com/mikufoxxx/Wenku8_Flutter), built in **two months**: 3.1k stars

Out of all three, MikuFox's was the **only** one without old-school hand coding—100% pure vibe coding.
The verdict couldn't be clearer. If you want user stars, you gotta vibe!

Since I use AI in my day job too, plus the lessons learned from building Doubak.com, I've picked up a few principles for shipping high-quality products with AI:
- Plan first, implement second
- Maintain solid unit test coverage
- Find great examples to copy
- Think from the user's perspective

Applied to this project, the playbook looked like this:
- First, I had AI draft a feature PRD by pulling in the legacy app, user feedback, and competing apps as references.
- For the latest MD3e (Material Design 3 Expressive), I even pointed it directly at Google's own first-party apps for design inspiration.
- Next, I had it iterate on the PRD repeatedly until polished, then break everything down into a checklist.
- Finally, I let it work through the checklist item by item, ticking each one off until everything was done.

The result was a massive sudden spike in commits—and that's even after someone put my computer to sleep midway through; without that interruption, the chart would've looked even prettier.

<center><img src="{{ site.baseurl }}/imgs/202612/Snipaste_2026-12-06_23-44-57.png" style="max-width:50%;"/></center>

Once everything wrapped up, the app looked gorgeous—built entirely on official Google MD3e components, rock-solid and snappy.
Best of all, I no longer have to wrestle with ancient dependencies. Back in v1, some of my Maven dependencies literally had single-digit annual downloads—and those were all from me...

### Why Still Native Android?

I bet a lot of people are wondering: all the competing apps are built with Flutter, and that stack is clearly proven—why didn't I go cross-platform?

Honestly, the main reason is simply that I love Android, haha. I don't own any Apple devices either, so there's no way I'm supporting iOS development~

Then the follow-up question is: why not use a cross-platform framework anyway?

The answer is simple: native has irreplaceable advantages, and with AI, the cost of building native has become dirt cheap.
Cross-platform, on the other hand, runs into all sorts of weird compatibility quirks.
I once built an entire startup project in React Native, and dealing with platform-specific bugs was pure pain (though I imagine AI probably softens a lot of that pain nowadays).

Also, during this rebuild, I genuinely came to appreciate why Google Play Store exists.
Closed testing tracks, staged rollouts / forced updates, EU compliance controls, ad integration, device telemetry, and so on—
all of these tools are super useful. That's why I insist on publishing to the Play Store; it really is a great platform.

### Shameless Copying Done Right - The 3D Bookshelf

When I told folks in the user group that 2.0 was coming, they kept asking whether it would have a 3D bookshelf.
I genuinely figured that once they had a 3D bookshelf, they'd be happy and jump onto 2.0.
So what was I waiting for?!

The biggest perk of AI is turning massive engineering effort into a few lines of prompts. First, take a look at the result of my copying (I won't even bother calling it "inspiration"—let's be real, it's copying):

<center><img src="{{ site.baseurl }}/imgs/202612/side-by-side.jpg" style="max-width:50%;"/></center>

In my version, it lives inside the local bookshelf, putting books you're actively reading front and center.
It's adapted across different screen sizes, with silky-smooth transition animations and haptic feedback.

Personally, I think my implementation feels better than MikuFox's—though I haven't actually used his app, just saw some promo videos on Xiaohongshu.
His version puts the 3D bookshelf inside an infinitely scrolling list, which strikes me as an awkward UX.

Now that anyone can spin up an app or website, this is really where product sense shines in the vibe-coding era.
Especially after seeing some of the things our UX team at work has been vibe coding lately—seriously stunning stuff.
At this point, I truly think product management is a baseline skill every software engineer needs.

### Listening to Users - Built-in Network Optimization

This is another example of me flexing my product sense.
Both the legacy app and the competing apps share a major pain point: users constantly fail to load content (text and/or illustrations).
Here, "content" basically means Cloudflare servers, since both my relay server and the Wenku8 site sit behind Cloudflare.

The network environment in mainland China is bizarre—different regions, ISPs, and domains all get interfered with in different ways:
- Some randomly make requests time out; others randomly drop connections, trigger TCP resets, or force retries.
- Some are GFW-level blocks, while others are local, regional, or ISP-specific blocks.
- Latency also depends entirely on where the ISP routes you: when connecting to Cloudflare from mainland China, Taiwan is geographically close yet high-latency, whereas the US is far away yet much faster. Many users actually prefer routing through US nodes.

It's a gnarly problem, sure—but with AI on my side, I had fresh inspiration to copy from.
I remembered using a project called [Edge Tunnel](https://github.com/cmliu/edgetunnel) to bypass the firewall when visiting China.
In short, it proxies traffic through Cloudflare Workers edge nodes.
When I self-hosted it in China, I noticed it could reach my Worker job through practically any Cloudflare Workers edge IP.
Couldn't my app pull off the exact same trick?

The answer was obviously yes. I had AI study and adapt the idea, and it genuinely solved connectivity issues for tons of users.
Funny side note: when Gemini drafted the plan using human engineering estimates, it projected this feature would take about a month to build. 😛
It ended up taking less than an hour...

In the latest `v2.3.0`, I upgraded it to auto-detect issues and prompt users to optimize with one tap, pushing connection success rates even higher.

### Listening to Myself - Adding Proper Sharing

Call it an occupational hazard: having worked on sharing features for Google Photos, I'm hyper-sensitive to how sharing works in any app.
For various historical reasons, my app previously couldn't support proper sharing—or shared links couldn't deep-link straight back into the app.

This time I grabbed the [wenku8.app](https://wenku8.app) domain and simply had AI generate both the client-side and server-side code.
Sharing a book and tapping a link to jump straight into the app now works seamlessly~

### Workload Is No Longer a Bottleneck - Multi-Variant Maintenance

With AI around, the tedious, mechanical maintenance work can basically be handed off completely.
For example, in my Doubak.com project, there's a data-export feature shared across multiple subprojects (browser extension, CLI, etc.).
To guarantee consistent exports across all of them, I just had AI write conformance tests—and if GitHub Actions turns red, AI knows how to go fix it.

Same story with the 2.0 app: I deliberately split it into a Play Store edition and a standalone APK edition.
The biggest difference is that the Play Store edition relies heavily on Google Play libraries.
For instance, the Play Store build has in-app update checks that automatically pull the latest release for the user's testing track,
while the standalone APK build checks the official website for new versions and downloads/installs the APK directly.
Under old-school hand-coding habits, maintaining multiple build flavors was exhausting and required careful architectural isolation.
With AI, you barely have to sweat it.

Another example is the reader settings UI.
Right now in the app, you can tweak settings right inside the reader, and also from the dedicated settings screen.
Specifically, when adjusting page margins, the app opens a simulated reader view so you can preview your changes in real time.
That meant maintaining parallel implementations—traditionally questionable software engineering practice, yet with AI it's become effortlessly manageable.

Lastly, let's talk about API encryption. This time I leaned heavily on AI to design the new scheme.
At the end of the day, all you really need is an asymmetric cost between breaking and rotating it.
If the current API version gets cracked, I just run a single command and the algorithm automatically rotates.
I also have AI continuously scan GitHub for leaked API algorithms—like [this issue](https://github.com/jijijitian/light-novel-library_Wenku8_iOS/issues/1), for example.
AI even spotted a bunch of misconfigurations in my old JNI setup, and decompiled my older builds to trace exactly where leaks came from—
stuff I might not have caught myself even digging through IDA.
Right now my server basically supports three API versions simultaneously; multi-version maintenance like this really only works smoothly thanks to AI and unit tests.

### Some Surprises Gemini 4 Brought Me

As mentioned earlier, watching it run autonomously for 12 hours to write the entire app was a huge surprise.
It marched straight down the feature checklist one item after another without constantly interrupting for clarifications—an incredible experience.

Another thing I have to highlight is how idiomatic its Traditional Chinese localization was.
Take `缓存` ("cache") as an example: in previous versions, automated Simplified-to-Traditional conversion just spat out `緩存`, whereas this version actually used the idiomatic Taiwanese term `快取` (a phonetic rendering of `cache`).
It got to the point where when Traditional Chinese users filed bug reports, I couldn't even understand them at first—I had to Google the terms only to discover AI had localized them natively!

Just look at this excerpt from the `v2.3.0` changelog it generated (kept in Chinese so you can see the regional phrasing differences like 缓存/快取, 优化/最佳化, 加载/載入, 本地/本機):

- Simplified Chinese:

    > 网络与图片加载优化
    > - 修复「自动优化连接」部分场景下开启后不立即生效、或选路后图片仍无法刷新的问题，并缩短异常线路超时等待。
    > - 新增全局封面/插图加载受限感知：底部弹出可关闭提示，支持原地一键开启优化，成功后仅重新加载当前屏幕内失败的图片。
    > - 强化图片缓存自愈机制，避免异常网页/损坏文件污染本地缓存；离线缓存失败时新增明确提示。

- Traditional Chinese:

    > 網路與圖片載入最佳化
    > - 修復「自動最佳化連線」部分場景下開啟後未立即生效，或選路後圖片仍無法重新載入的問題，並縮短異常線路逾時等待。
    > - 新增全域封面/插圖載入受限偵測：底部彈出可關閉提示，支援原地一鍵開啟最佳化，成功後僅重新載入目前畫面中失敗的圖片。
    > - 強化圖片快取自癒機制，避免異常網頁/損毀檔案污染本機快取；離線快取失敗時新增明確提示。


Virtually every detail used authentic regional terminology—Traditional Chinese users must find it super pleasant to read.

### Treating VIP Donors Right~

Since my own workload was basically just design, I quickly added an ad-free perk for donors.
AI zipped through the implementation in no time, and I'm pretty happy with how it turned out.
I modeled the donation tiers after QQ's level icons—no idea if anyone will end up donating extra just to grind a higher badge. 😂😂😂
Either way, only give what you're comfortable with. Ad revenue is already enough to cover server costs for the near term.


## Random Thoughts & Epilogue

Right after 2.0 officially launched, a bunch of people said they missed the old version—maybe I should make a classic theme or a retro edition, haha.

<center><img src="{{ site.baseurl }}/imgs/202612/Snipaste_2026-12-07_00-55-54.png" style="max-width:50%;"/></center>

<center><img src="{{ site.baseurl }}/imgs/202612/20261207_005323-COLLAGE.jpg" style="max-width:50%;"/></center>

It really has been ages since I hand-wrote code, yet precisely because I can vibe code now, fixing issues and adding features feels as fun as grinding mobs in an MMO.
Check out my 2017 peak versus now:

- 2017

    <center><img src="{{ site.baseurl }}/imgs/202612/Snipaste_2026-12-07_01-03-25.png" style="max-width:50%;"/></center>

- 2026

    <center><img src="{{ site.baseurl }}/imgs/202612/Snipaste_2026-12-07_01-03-45.png" style="max-width:50%;"/></center>

Remember [@jijijitian](https://github.com/jijijitian/light-novel-library_Wenku8_iOS/issues/1) whom my scanner caught using our API? The follow-up was that the author actually donated three servers to me!
I was genuinely blown away—someone like that is a true legend in the open-source community~

And recently I noticed vigilante users have already started [calling out API misuse in other repos](https://github.com/mikufoxxx/Wenku8_Flutter/issues/99) on my behalf. Oh, how the tables have turned.

Wild guess: if AI keeps advancing like this, the webmaster could totally just vibe code an official app himself and keep 100% of the ad revenue, hahaha.

That's all for today.
