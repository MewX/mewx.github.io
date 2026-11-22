---
ref: 2014-11-02-swf-crack-and-extract-actionscript-3
lang: en
translation_type: ai
translation_model: "Gemini"
translation_date: 2026-11-22
title: "Cracking and Modifying ActionScript 3.0 SWF Files"
subtitle: "Chinese Localization & Reverse-Engineering Study of \"輪舞曲Duo -夜明けのフォルテシモ- ぷにゅぷりFF\""
---

Recently, someone asked me to look into localizing a game into Chinese. It turned out the entire game is written in Flash—the main executable is an `.exe` exported from Adobe Flash, and all the other assets live inside `.swf` files.

Since this is my first time tackling this kind of reverse-engineering, I'd like to share the workflow with everyone, along with a quick rundown of how usable the available tools are.

## 1. Usability of Tools Floating Around Online

### 1. SWF Decompiler

There are actually two programs that go by this name, with icons shown below:

<center><img src="{{ site.baseurl }}/imgs/201411/01-two-swf-decompilers.png" /></center>

The one on the right is the widely known "Sothink SWF Decompiler" you'll see everywhere on Baidu—which also means a cracked version is much easier to find :P

After installing it, the installer asks whether you want to install other companion tools, including "Sothink SWF Editor," a tool capable of inspecting the hex dump structure of SWF files. Too bad I couldn't find a cracked version of that one \_(:з」∠)\_

**Correction: The full name of the one on the left is "Flash Decompiler Trillix." It's super powerful, you can find a cracked version for it too, and I highly recommend it—it comes with a built-in Dump structure viewer that makes analyzing SWF file internals a breeze! The cracked version works flawlessly!**

<center><a href="{{ site.baseurl }}/imgs/201411/12-dump-view.png" target="_blank"><img src="{{ site.baseurl }}/imgs/201411/12-dump-view.png" style="max-width:100%;"/></a></center>

Without a full/cracked version, you won't be able to export files to `.fla`, which means you can't proceed with the remaining steps.

### 2. ActionScript Viewer (ASV)

Rumor had it that this software lets you edit ActionScript directly, so I immediately went hunting for a "trial" (read: cracked) version!

After searching for a long time, I found that the cracked versions circulating in China are mostly the 2011 release or older. The newest working version I managed to try was ASV 2011, which reportedly only supports up to AS2—so no luck with this AS3-based game :(

Sure, ASV 2012 and ASV 2013 exist now, but they cost $999 and aren't even sold in China—I couldn't even find a demo version. What a tragedy.

### 3.

Please check out the follow-up post—link at the bottom of the page.

## 2. The Cracking Workflow

### 1. Export the SWF to an FLA File with SWF Decompiler

Time to whip out our trusty weapon: Sothink 7 cracked edition (no cracks will be posted here =。=). Its splash logo looks like this:

<center><img src="{{ site.baseurl }}/imgs/201411/02-swf-decompiler-logo.png" style="max-width:100%;"/></center>

Drag the SWF you want to dissect into the window, click "Export FLA" at the top (as shown below), pick a save path, and click "OK".

<center><img src="{{ site.baseurl }}/imgs/201411/03-swf-to-fla.png" style="max-width:100%;"/></center>

The exported directory will contain one `.fla` file along with a bunch of `.as` scripts. Next comes the Lego-assembly phase.

### 2. Reassemble the Project in Adobe Flash

After the previous step, all the `.as` files are stored in plain text—including the game's scenario scripts, as shown below:

<center><a href="{{ site.baseurl }}/imgs/201411/04-sc-example.png" target="_blank"><img src="{{ site.baseurl }}/imgs/201411/04-sc-example.png" style="max-width:100%;"/></a></center>

The goal of localization is to extract the script, pack the translated text back in, and keep the program running smoothly—so next we need to put these files back together.

First, open the exported `.fla` file in Adobe Flash, go to **[File] -> [ActionScript Settings]**, and add the entire exported folder to the "Source path". *(I moved the folder here, so the path doesn't match the earlier screenshot—either way, just point it to the folder exported in step 1.)* Make sure to move the added folder to the top of the list, otherwise some files might not get imported. Like this:

<center><img src="{{ site.baseurl }}/imgs/201411/05-as-setting.png" style="max-width:100%;"/></center>

Next, go to **[View] -> [Library]** and bind the proper classes to the symbols that need them. For example, this sound asset has a corresponding class:

<center><a href="{{ site.baseurl }}/imgs/201411/06-sound-class.png" target="_blank"><img src="{{ site.baseurl }}/imgs/201411/06-sound-class.png" style="max-width:100%;"/></a></center>

The screenshot above shows the dialog after right-clicking "001f" -> **[Properties]**. In that same right-click menu you'll also see "Edit Class," which lets you open and edit the corresponding code directly.

**However**, watch out for one catch: in the `.fla` exported by SWF Decompiler, the classes linked to library symbols might not actually match up correctly—you'll need to fix the class names in the dialog above.

**Of course**, you might run into another snag: all the `.as` class files in the directory are already bound to other symbols, so Adobe Flash won't let you assign them, just like in the screenshot below:

<center><a href="{{ site.baseurl }}/imgs/201411/07-fail-to-change-class.png" target="_blank"><img src="{{ site.baseurl }}/imgs/201411/07-fail-to-change-class.png" style="max-width:100%;"/></a></center>

That gets pretty tedious: you have to manually uncheck "Export for ActionScript" on every single symbol first, and then go back and set each one properly one by one.

For this game, all the audio clips inside the SWF are character voice lines, and their classes are just simple subclasses—all the audio classes are identical, so leaving them untouched still plays audio fine. However, reading the AS source revealed that the game calls `getDefinitionByName( )` to build its voice lookup table, meaning the mapping between class names and audio clips is crucial. In other words, you have to manually fix the class name for every single voice clip \_(:з」∠)\_

### 3. Export the SWF and Pull the Ol' Switcheroo

Go to **[File] -> [Export] -> [Export Movie]** to export the SWF, then replace the game's original SWF with it. Look! It runs!

<center><img src="{{ site.baseurl }}/imgs/201411/08-game-screen-fail-GBK.png" style="max-width:100%;"/></center>

I actually changed the line to `"<这句话是测试的中文翻译。>"` ("This sentence is a test Chinese translation."), yet the game only rendered the characters that exist in the Japanese charset, so I'll need to deal with encoding/character-set handling next. Since I already saved the `.as` file in UTF-8 and decompiling it back recovers the exact original text, the game is clearly ignoring GBK-only Chinese characters—I'll write about that problem later.

**Keeping it running... AND IT FROZE!!!** A voice line was supposed to play right there, but the game froze up and no audio came out. **So here comes the million-dollar question: why?!** (Don't hit me, I'm genuinely asking for help!)

----

2014.11.05 — I did some further research into the unresolved issues from this post:

**[Cracking and Modifying SWF Files (Continued)]({{ site.baseurl }}/blog/201411/swf-crack-and-extract-actionscript-3-then)**
