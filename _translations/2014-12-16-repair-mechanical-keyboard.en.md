---
ref: 2014-12-16-repair-mechanical-keyboard
lang: en
translation_type: ai
translation_model: "Gemini"
translation_date: 2026-11-22
title: "DIY Mechanical Keyboard Repair"
subtitle: "Fixing desoldered switches caused by a warped PCB"
---

A few months ago, I spotted a secondhand mechanical keyboard PCB + switches combo on Taobao—a Cherry G80-3850 (no idea what that model's about = =、)—going for 110 RMB. That was dirt cheap, so I went for it. Before buying, the seller warned they couldn't guarantee it would work, but judging from the PCB photos and buyer reviews, I was pretty confident the PCB itself was fine. So I took a gamble and picked up my very first mechanical keyboard as an entry-level project.

Once the board and switches arrived, I plugged it into my PC and tested it with "Keyboard Test Utility." Only 5 keys were dead, and all of them were on the numpad, so no big deal—felt like I scored a total bargain 0.0 (Right?)

Today I borrowed a soldering iron kit from my teacher and decided to fix it myself. After a bit of testing, I figured the issue was at the solder joints between the switches and the PCB—just desolder the bad joints with a solder sucker and re-solder them. That part wasn't hard at all, and I got 3 out of the 5 dead keys working again that way.

The remaining two were trickier. For some reason, re-soldering them didn't help at all. So I pulled the switch off and realized the pin was way too short—it simply couldn't reach to form a proper solder joint and stayed disconnected. I thought about bridging it with a long bead of solder, but I definitely don't have the skill for that, so I had to resort to grafting an extension onto it.

I grabbed a strand of copper wire from a twisted-pair cable, looped it like a lasso around the pin, and secured it with solder:

<center><img src="{{ site.baseurl }}/imgs/201412/06-mechanical-keyboard-shaft.png" style="max-width:100%;"/></center>

Then I soldered it onto the circuit board (see how chewed up it looks XD total butterfingers):

<center><img src="{{ site.baseurl }}/imgs/201412/07-mechanical-keyboard-shaft-on-PCB.png" style="max-width:100%;"/></center>

<center><img src="{{ site.baseurl }}/imgs/201412/08-mechanical-keyboard-shaft-on-PCB-ok.png" style="max-width:100%;"/></center>

Finally, tested it again with "Keyboard Test Utility"—passed with flying colors:

<center><a href="{{ site.baseurl }}/imgs/201412/09-mechanical-keyboard-test.jpg" target="_blank"><img src="{{ site.baseurl }}/imgs/201412/09-mechanical-keyboard-test.cache.png" style="max-width:100%;"/></a></center>

That's all.
