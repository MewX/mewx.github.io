---
ref: 2015-08-07-history-is-always-similar
lang: en
translation_type: ai
translation_model: "Gemini"
translation_date: 2026-11-22
title: "History Always Repeats Itself"
subtitle: "App user growth curves in analytics always look uncannily similar"
---

Back to talking about my app again. "Light Novel Library" (`轻小说文库`) is the new Material Design app—because the official website has a massive user base, the app can attract tons of users even without being listed on major app stores. Last year, when I didn't have a clear design direction yet, I built a fairly bare-bones app compatible with Android 2.3. Later, once I had a proper design plan, I rebuilt it from scratch, keeping about 35% of the old code. The new version has over 20k lines of code (including layouts) and remains compatible with old save data.

Earlier, when the official site migrated its domain and servers, every version of the app needed its hardcoded domain updated. I hadn't maintained the old version in ages (back then it was built with Eclipse + ADT, and my new dev environment didn't even have Eclipse installed), but considering Android 2.3 compatibility and users on low-end devices, I decided to give it a maintenance update anyway, renaming it from Christmas Edition to Collector's Edition. I used Eclipse Mars + ADT 23 to export it to Gradle and continued development in Android Studio 1.3—compiling on the new Eclipse was full of headaches, with dex constantly failing to find required classes even though I hadn't enabled obfuscation =。= So I just `git reset --hard` and started fresh.

Alright, on to the main point: Umeng's analytics are genuinely fascinating, giving you both charts and raw numbers side by side. Today marks 8 days since launch, and we've hit 9,000 users (up from 2,000 closed-beta users).

<center><img src="{{ site.baseurl }}/imgs/201508/statistics-new1.jpg" style="max-width:100%;"/></center>

<center><img src="{{ site.baseurl }}/imgs/201508/statistics-new2.jpg" style="max-width:100%;"/></center>

<center><img src="{{ site.baseurl }}/imgs/201508/statistics-new3.jpg" style="max-width:100%;"/></center>

<center><img src="{{ site.baseurl }}/imgs/201508/statistics-new4.jpg" style="max-width:100%;"/></center>

Above are the stats for the new version—"history really does repeat itself"! And below are the user stats for the legacy Collector's Edition (I added Umeng analytics during that revival update):

<center><img src="{{ site.baseurl }}/imgs/201508/statistics-old1.jpg" style="max-width:100%;"/></center>

<center><img src="{{ site.baseurl }}/imgs/201508/statistics-old2.jpg" style="max-width:100%;"/></center>

I often think probability is truly magical—you can't see individual events coming, yet you can predict how likely outcomes are to happen. Mathematical expectation really shines when the sample size gets large, like seeing which hours of the day have the most downloads. Why do total strangers who've never met share the exact same habits and behave in such uncanny sync? \_(:3」∠)\_ I'll have to ponder this properly when I review probability and mathematical statistics~
