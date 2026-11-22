---
ref: 2015-03-07-python-check-webpage-update
lang: en
translation_type: ai
translation_model: "Gemini"
translation_date: 2026-11-22
title: "A Python Script to Monitor a Website for New Posts"
subtitle: "Detect when a new post appears on a page and sound a buzzer alert"
---

I just noticed that NetEase posts *Heroes of the Storm* beta keys at the bottom of their news page every day. I've been really wanting to try out the game, so I wondered if I could put my PC's spare cycles to use while it's on by running a background tool that constantly checks for new posts.

So I decided to write a general-purpose tool in Python to detect whenever a website publishes a new post.

This script is purely for fun—you can literally just buy a key on Taobao for 20 cents (0.2 RMB).

----

**Python Script**

    # -*- coding:utf-8 -*-
    import os, urllib2, urllib, sys, base64, time

    LAST_TITLE = "《风暴英雄》加兹鲁维攻略：地精科技震撼"
    BaseURL = "http://a.163.com/"
    MusicPath = "E:\\MewX_Projects\\MewXChinesizingTools\\CROSS+CHANNEL\\PatchChs\\PatchChs";

    def tryPost( ):
        req = urllib2.Request(BaseURL);
        urllib2.urlopen(req);
        fd = urllib2.urlopen(req);
        ret = "";
        while True:
            data = fd.read(1024)
            if not len(data):
                break
            ret += data;
        return ret;

    def soundStart():
        if sys.platform[:5] == 'linux':
            import os
            os.popen2('aplay -q' + MusicPath)
        else:
            import winsound
            winsound.Beep(5000, 200)

    while True:
        page = tryPost();
        if page.find(LAST_TITLE)!=-1:
            #print "yes";
            pass
        else:
            print "no";
            soundStart();
        time.sleep(1);

----

**How It Works**

- First, define the title of the last post at the bottom of the page; once a new post is published, this title will automatically get pushed onto the next page.
- Fetch the webpage via GET every 1 second, using `time.sleep(int sec)`.
- Detection checks whether the page still contains the `LAST_TITLE` string (pattern matching).
- If `LAST_TITLE` is no longer detected, play an alert sound. On Windows I'm using the system buzzer—awesome!
