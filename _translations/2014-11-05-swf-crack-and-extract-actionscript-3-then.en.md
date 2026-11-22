---
ref: 2014-11-05-swf-crack-and-extract-actionscript-3-then
lang: en
translation_type: ai
translation_model: "Gemini"
translation_date: 2026-11-22
title: "Cracking and Modifying SWF Files (Continued)"
subtitle: "Chinese Localization & Reverse-Engineering Study of \"輪舞曲Duo -夜明けのフォルテシモ- ぷにゅぷりFF\" (Continued)"
---

This post follows up on the unfinished research from the previous entry, solving both the missing Chinese characters issue and the problem of edited scripts failing to pack back in.

Previous post: **[Cracking and Modifying ActionScript 3.0 SWF Files]({{ site.baseurl }}/blog/201411/swf-crack-and-extract-actionscript-3)**

## 1. So Here's the Question?

Last time, I exported an `.fla` file using Sothink SWF Decompiler, edited it in Adobe Flash CS6, and exported it back to `.swf`—only to find the game freezing whenever it tried to play audio. There were two main reasons for this:

**1. Wrong class assignments:** Looking at the order of extracted assets, the classes should have been mapped in reverse order, whereas I mapped them in forward order.

**2. Extraction tool limitations:** Those extractors were designed solely to rip resources out—they were never built with re-packaging those resources back into a working SWF in mind.

So it's no surprise that repacking them broke things.

## 2. An Insanely Powerful Tool

After endless Googling and trying all sorts of search terms, I discovered a completely free program built from the ground up specifically for modifying SWF files!

Its name is — "[JPEXS Free Flash Decompiler](http://www.free-decompiler.com/flash/)"!

Its core is written in Java, so it's cross-platform! **Open-source! Open API!**

Here's what the UI looks like:

<center><a href="{{ site.baseurl }}/imgs/201411/09-jpexs-free-flash-decompiler.png" target="_blank"><img src="{{ site.baseurl }}/imgs/201411/09-jpexs-free-flash-decompiler.png" style="max-width:100%;"/></a></center>

The reason such a powerhouse stays buried is probably commercial software marketing—none of the paid commercial tools I tried earlier came anywhere close to what this **free software** can do. (Cue another rant about *The Cathedral and the Bazaar*...)

Here's a rundown of its **killer features**:

1. Direct editing of ActionScript, supporting both safe P-code (bytecode) editing and experimental direct ActionScript editing. That means you can safely edit P-code with solid reliability, or—if you're feeling lazy—try editing the ActionScript right inside the SWF.
2. Flawless `.fla` export. It exports `.fla` files too, and way better than the other tools. I exported the game's first scenario script with it, swapped in the translated text, and it ran right away with zero of the errors I hit in the previous two tools. This software is so good I genuinely want to donate to the devs \_(:з」∠)\_
3. Direct font expansion (adding glyphs to embedded fonts).

## 3. Let's Extract Those Scripts!

### 1. Decompressing the SWF Files

Seeing 68 scenario `.swf` files sitting in the game directory, I naturally wanted to write a tool to extract the text. However, all of them start with a `"CWS"` header, meaning they're compressed—so I had to decompress them first before pulling out the plaintext.

While hunting for extraction tools, I came across a [handy little utility](http://hp.vector.co.jp/authors/VA020429/ffmpeg/swf_comp.html) and used it to decompress all the scripts. Their headers turned into `"FWS"` (`SWF` backwards), and now everything inside is plain text—what a sight for sore eyes! Take a look:

<center><a href="{{ site.baseurl }}/imgs/201411/10-raw-content.png" target="_blank"><img src="{{ site.baseurl }}/imgs/201411/10-raw-content.png" style="max-width:100%;"/></a></center>

### 2. Extracting the Scripts from the SWF Files

With 68 decompressed script files on my hands, there was no way I wasn't writing a little tool to extract them. After spotting the byte patterns, I whipped up a Python script to extract the file metadata:

    #-*-encoding:utf-8-*-
    import sys, os

    def get_recursive_file_list(path):
      current_files = os.listdir(path)
      all_files = []
      for file_name in current_files:
        full_file_name = os.path.join(path, file_name)

        if not os.path.isdir(full_file_name) and
          full_file_name[ len(full_file_name)-4 : len(full_file_name)] == ".swf":
          all_files.append(full_file_name)

      return all_files

    # generateList 1>l.txt
    dirc = ".\\";
    for fileName in get_recursive_file_list( dirc ):
      swf = open( fileName, 'rb' );
      s = swf.read( );
      fileSize = len( s );

      # 04 4E 65 78 74
      scriptEnd = s.rfind( "\x04\x4E\x65\x78\x74" );
      if scriptEnd == -1: print( "scriptEnd = 0" );

      secondPos = s.rfind( "\xBF\x14", 0, scriptEnd );
      if scriptEnd == -1: print( "BF14 not found" );

      # 06 73 70 6C 69 63 65
      scriptBeg = s.find( "\x06\x73\x70\x6C\x69\x63\x65", secondPos, scriptEnd );
      if scriptEnd == -1: print( "splice not found" );

      print( fileName[len(dirc):len(fileName)] + "\t" + str(fileSize) + "\t" +
        str(secondPos+2) + "\t" + str(scriptBeg+7) + "\t" + str(scriptEnd+5) );

This outputs: filename + file size + offset where the string-table size is stored + script start offset + script end offset. Redirect it to a text file with `1>fileList.txt`, and then hand it off to another C++ tool for processing. Since I have my own Unicode library in C++, I always use C++ for text-related work.

Here's a small preview of the extracted script:

    #0001: BGMstop
     Tr->: BGMstop

    #0002: BGMplay`37`1.0
     Tr->: BGMplay`37`1.0

    #0003: introBG`01
     Tr->: introBG`01

    #0004: MsgWin`show
     Tr->: MsgWin`show

    #0005: SndPlay`se_108`0.3`0`true
     Tr->: SndPlay`se_108`0.3`0`true

    #0006: null
     Tr->: null

    #0007: <明るい日差しが差し込む、いつもと変わらない教室。>
     Tr->: <明るい日差しが差し込む、いつもと変わらない教室。>

    #0008: <いつも通りの面々の、他愛も無い話が聞こえてくる>
     Tr->: <いつも通りの面々の、他愛も無い話が聞こえてくる>

    #0009: ChrPosSet`-35`-13`1.05`1.05`0`2\n
     Tr->: ChrPosSet`-35`-13`1.05`1.05`0`2\n

And just like that, script extraction is done—now we sit back and wait for the translators!

## 4. Simplified Chinese Won't Display—What Now?

At the end of the previous post, I shared a screenshot showing that any characters missing from the embedded font simply didn't render at all.

I ran a test in Adobe Flash CS6 myself and confirmed that imported fonts are indeed vector fonts, and Flash prompts you to pick character ranges when importing—after embedding a font and exporting the SWF, the file size jumps significantly.

So the next mission was tracking down the embedded font.

Since I could read the AS3 source for every file, I found the font name `"MMCedar P"` defined in `AS\StoryObj\MsgWin\MsgFormat.as`. Ultimately, I located the actual font asset inside the 4th embedded SWF of the main executable. Using the insanely powerful tool introduced above, I expanded the font into a Microsoft YaHei font covering "English + Japanese + Simplified Chinese + Traditional Chinese", and exported `r4.swf`.

Wait—what good is an exported SWF with an expanded font? You can't run it standalone! Next up: packing it back into the `.exe`.

## 5. Packing the SWF Back into the EXE

For an SWF extracted from an `.exe`, it's super easy to locate its exact position with a hex editor—and it isn't even encrypted.

Checking the executable in PEiD showed that the SWF lives straight inside the Overlay Bytes at the end of the file, so swapping out the original bytes with the modified ones should do it.

However, after replacing the bytes, the game wouldn't run and just showed a white screen. That immediately hinted the executable performs some kind of check. Searching for the original byte offset or file size paid off: the size is stored right in the last 4 bytes of the file, meaning the `.exe` reads from the end of the file at startup. Update the size in those trailing bytes and—boom!—it launches and renders Chinese!

<center><img src="{{ site.baseurl }}/imgs/201411/11-game-support-chinese.png" style="max-width:100%;"/></center>

----

Time for the final reveal—the game is:

**[141031][ティンクルベル] 輪舞曲Duo -夜明けのフォルテシモ- ぷにゅぷりFF**

Have fun playing 23333333

----

**Update (2016.04.16)**

The game got updated to version 1.6, so I had to re-expand the font in the main executable—and when I came back to read my own tutorial, I couldn't even understand it XD Quick note for future me: the last 8 bytes of the game's `.exe` are `56 34 12 FA 5F AE 90 00`, where `56 34 12 FA` is a fixed magic signature and is NOT counted in the file size. Don't forget~
