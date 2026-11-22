---
ref: 2015-12-25-the-great-copyrighted-time
lang: en
translation_type: ai
translation_model: "Gemini"
translation_date: 2026-11-22
title: "Prelude to the Great Copyright Era"
subtitle: "Pirate anime and light novel sites are shutting down one after another, and industry leaders are vanishing into thin air."
---

It all started back on August 1, when the webmaster of `wenku8.com` informed me that their Android app was going to partner with a copyright-holding company.

At the time, I had just released `1.0` of my rebuilt [wenku8 Android app](http://wenku8.mewx.org), right around when LightNovel.cn and Wenku8 had just parted ways. The webmaster told me straight up that they had signed a partnership with some company (though looking back now, it probably wasn't quite what was described), mainly to obtain official licenses and take the light novels hosted on the site legit. Since I was just a third-party developer, I had no right to interfere with the webmaster's decision, so I could only accept it. At that moment, three thoughts crossed my mind:

- The era of copyright is coming—I need to think about what's next for piracy;
- Going forward, I shouldn't build an app tied to just one site; it needs a universal interface (which became the future [`Project PRPR`](http://prpr.mewx.org));
- I need to scrape the site's data, at least to use as offline data packs for the app;

And I ended up taking action on all three of those points~

## How to Do Online Piracy in the Future (Huge JK!)

I got a bit carried away back then, thinking there'd definitely still be a path forward for piracy since I wasn't willing to become a paying user... (Knowingly breaking the law—yeah, I get it.)

So I set my sights on `epub`. After comparing `epub`, `mobi`, and `txt`, I realized `epub` still had the best typography, and there were already plenty of pros online crafting beautifully typeset editions. I thought about launching an anonymous site dedicated to collecting and sharing meticulously proofread `epub` files, starting with `Dangdang Reading`. When `Dangdang Reading` first launched, they handed out tons of vouchers—over 100 RMB worth by my count—so I had hoarded quite a few `epub` ebooks from them. Their formatting really was great, and the internal links were super clean.

So I went ahead and registered a domain, and even set up the SSL certificate \_(:3」∠)\_ All that was left was building my own frontend and backend. Since I had to study for grad school entrance exams, I put it on hold for the time being, and used my `Alibaba Cloud ECS` to download all the epub resources from `kgbook` first—muahaha, over 2 GB in total—scraped via `PHP CLI` with the following script:

    <?php
    function getFromNetForever($url, $time = 10) {
        $html = "";
        while(1) {
            if(($html = file_get_contents($url)) !== FALSE)
                break;

            if(-- $time <= 0)
                return FALSE;
            echo "Failed in '$url', time $time, sleep 5s.\n";
            sleep(5);
        }
        return $html;
    }

    $dbBook = "book.db";
    if (!file_exists($dbBook)) {
        if (!($fp = fopen($dbBook, "w+"))) {
            exit(error_code(-1, LN));
        }
        fclose($fp);

        // create table
        $db = new PDO("sqlite:book.db");
        $db->exec("create table book(id integer, name text, author text, type text, info text, image text);"); // base64 image
        $db = null;
    }

    for($idx = 1; $idx <= 67; $idx ++) {
        // get content
        $url = 'http://www.kgbook.com/list/index' . ($idx == 1 ? '' : '_' . $idx) . '.html';
        $html = '';
        if(($html = getFromNetForever($url)) === FALSE) {
            continue;
        }

        // filter url
        $index = $end = $count = 0;
        while(1) {
            $index = strpos($html, '<h3 class="list-title">', $end ) + 23;
            $index = strpos($html, '"', $index) + 1;
            if(!$index || $index < $end) break;

            $end = strpos($html, '"', $index);
            if($end - $index < 0) break;

            $novelURL = substr($html, $index, $end - $index);
            if($novelURL[0] == '/') $novelURL = "http://kgbook.com" . $novelURL;
            echo $novelURL . "\n";
            $index = $end;

            // loop for content and download
            $novelInfo = '';
            if(($novelInfo = getFromNetForever($novelURL)) !== FALSE) {
                // get id
                $idBeg = strrpos($novelURL, '/') + 1;
                $id = substr($novelURL, $idBeg, strrpos($novelURL, '.') - $idBeg);

                // get type
                $typeBeg = strrpos(substr($novelURL, 0, $idBeg - 1), '/') + 1;
                $type = substr($novelURL, $typeBeg, $idBeg - 1 - $typeBeg);

                // get name
                $nameBeg = strpos($novelInfo, 'class="news_title"') + 19;
                $name = substr($novelInfo, $nameBeg, strpos($novelInfo, '</h1>', $nameBeg) - $nameBeg);

                // get image
                $imageBeg = strpos($novelInfo, 'src="', $nameBeg) + 5;
                $image = "http://www.kgbook.com" . substr($novelInfo, $imageBeg, strpos($novelInfo, "\"", $imageBeg) - $imageBeg);

                // get author
                $authorBeg = strpos($novelInfo, '<li>作者：') + 4 + strlen('作者：');
                $author = substr($novelInfo, $authorBeg, strpos($novelInfo, '</li>', $authorBeg) - $authorBeg);

                // get info
                $infoBeg = strpos($novelInfo, '<h3>简介：</h3><p>') + 12 + strlen('简介：');
                $info = str_replace(array("\r\n", "\r", "\n", "<br />"), "\\n", substr($novelInfo, $infoBeg, strpos($novelInfo, '</p>', $infoBeg) - $infoBeg));
                $info = str_replace("\\n\\n", "\\n", $info);
                $info = str_replace("\\n\\n", "\\n", $info);

                // get image source
                $imageSrc = getFromNetForever($image);
                $imageContent = base64_encode($imageSrc === FALSE ? "" : $imageSrc);

                 $db = new PDO("sqlite:book.db");
                 $db->exec("insert into book values (" . addslashes($id) .",'" . addslashes($type) . "','"
                         . addslashes($name) . "','" . addslashes($author) . "','" . addslashes($info) . "','$imageContent');");
                 $db = null;

                // download
                $dlBeg = $dlEnd = 0;
                while(1) {
                    // get download url
                    $dlBeg = strpos($novelInfo, 'DownSys', $dlEnd) - 20;
                    if($dlBeg < $dlEnd) break;
                    $dlEnd = strpos($novelInfo, "\"", $dlBeg);
                    if($dlBeg > $dlEnd) reak;
                    $dlLink = substr($novelInfo, $dlBeg, $dlEnd - $dlBeg);
                    $dlLink = str_replace("&amp;", "&", $dlLink);

                    // get download type
                    $dlType = substr($novelInfo, $dlEnd + 2, strpos($novelInfo, "</a>", $dlEnd) - ($dlEnd + 2));

                    echo $dlLink . "\n";
                    system("wget -N -O \"dl/" . $id . "." . $dlType . "\" \"" . $dlLink . "\"");
                }
            }
            else
                echo "error load: $novelURL\n";
        }
    }
    $db = null;
    ?>

I'm not very good with regex, so I didn't use it—please don't laugh at me, coding wizards~

Once the crawl finished, the entire site's metadata—including covers, authors, and descriptions—was stored neatly in the `book.db` SQLite database, just over 10 MB in total. Pretty solid as a baseline dataset.

Gotta say, writing scripts in PHP is super convenient: just leave it running on the server and it exits automatically when the downloads finish.

----

However, given all the copyright crackdowns happening over the past few days, I've completely dropped the idea of building a pirate ebook site...

Sure, my SSL account uses `Gmail`, my domain is registered at `Namesilo`, and my contact email is also `Gmail`, but Google's going to come back to China eventually and face censorship anyway—if they want to throw you in jail, they'll throw you in jail. I'm still young and I'm scared. Pulling the plug in time might've wasted some money, but I'll just treat it as paying for peace of mind. After all, I originally had monetization in mind for the site, using a download mechanism similar to `Pudn (程序员联合开发网)`—I won't go into the monetization details~

## What's This Universal-Interface App?

Right when I was told my app was going to be deprecated, I thought about making an app for `lightnovel.cn` via HTML parsing, since `lknovel.cn` on their side hadn't partnered with any of those so-called `"licensed companies"`, while both `linovel.com` and `wenku8.com` claimed to have "gotten licenses". So I kept messaging LEO on the forum hoping to collaborate on a new app, though I never got a reply~

Instead, I hurried up and open-sourced the entire app so it could still be of some use, and spruced up the docs a bit—because `an open-source project without documentation basically gets zero attention`.

In the docs, I wrote up a generic compatibility workaround:

    Currently wenku8 has fewer than 2,000 books, meaning its aid is 4 digits; linovel and lknovel also have 4-digit aids, and both are smaller than wenku8's. Therefore:
    For aid, we can use an offset like aid + 10000000—for example, linovel's aid gets +10,000,000 and lknovel's aid gets +20,000,000—so their entries on the local bookshelf won't collide.

Basically brute-forcing compatibility with wenku8's data format. It's a quick-and-dirty design—totally unscientific, sure, but it works in a pinch, hehe... I've been reading up on refactoring lately, and something like this definitely needs a proper refactor: scaling from one source to many means refactoring the local storage format first. Anyway, that's a tangent~

## The Crawler Squad (A Bug's Life)

Yup, in this digital age, data is priceless!

So backing up data is everyone's duty. Back in August, I thought `linovel`'s illustrations were pretty nice, so I used an automated crawler to scrape 20 GB of web pages and images from the site—and it completely killed my NTFS filesystem... 囧!

**The reason is simple: a website's router was never meant to use the filesystem as a makeshift NoSQL store—you should put that stuff in a database and avoid overloading the filesystem as much as possible.**

Back then I used the free tool `HTTrack Website Copier`, mainly to gather data and automatically generate patch packs for the app to improve the user experience.

Everything stayed completely quiet until early this month, when I wiped the entire drive to install openSUSE =。= And then everything blew up at the end of the month—totally caught me off guard.

So I went and scraped wenku8's data next. This time I went all in, running both my ECS and local machine together while continuously improving the tooling. Eventually I finished crawling everything, which felt awesome—now I can use this data to auto-generate epubs later, since my next project is a pure reader: [`Project PRPR`](http://prpr.mewx.org)!

### Grabbing the ZIP Archives

This part was simple—just write a pattern match—but for cross-platform compatibility (Win10 locally, RedHat on ECS), I literally just used Excel's fill handle to drag out a list of commands like:

    wget -N -O "dl/1.zip" "http://xxxx/d.php?t=zip&id=1"
    wget -N -O "dl/2.zip" "http://xxxx/d.php?t=zip&id=2"
    wget -N -O "dl/3.zip" "http://xxxx/d.php?t=zip&id=3"
    wget -N -O "dl/4.zip" "http://xxxx/d.php?t=zip&id=4"
    wget -N -O "dl/5.zip" "http://xxxx/d.php?t=zip&id=5"

That way it works on both Linux and Windows! And just like that, I downloaded a huge pile of zip files.

The upside of downloading zips over plain txt is that you get a table of contents and cleanly separated chapters~

### Downloading Illustrations

Since the zip archives don't include illustrations, I had to iterate through every chapter, find the image links inside, and download them.

Thanks to my earlier filesystem-crash lesson, this time I packed all the illustrations for each novel into a single archive. And what's the best language for handling zip archives? Python FTW!

#### Code Prototype

    # -*- coding:utf-8 -*-
    # Usage:
    # python dimg.py
    # python dimg.py 10.zip  # run from 10.zip
    import zipfile, os, sys, urllib.request as ur, socket

    #init
    zipFolder = 'dl'
    saveFolder = 'imgs'
    if not os.path.exists(zipFolder + os.sep + saveFolder):
        os.mkdir(zipFolder + os.sep + saveFolder)
    matcher = 'http://xxxx'
    socket.setdefaulttimeout(15)

    # get command line arg to continue from a specific file
    canBegin = True
    if len(sys.argv) == 2:
        canBegin = False  # jump to the file first

    # go through all the file in target folder
    lstFile = [f for f in os.listdir(zipFolder) if os.path.isfile(os.path.join(zipFolder, f))]
    for fileName in lstFile:
        # jump to the start file
        if not canBegin:
            if fileName != sys.argv[1]:
                print('# pass the file: ' + fileName)
                continue
            else:
                canBegin = True

        # open .zip file
        tempName = zipFolder + os.sep + fileName
        zf = zipfile.ZipFile(tempName, 'r')  # in file
        zout = zipfile.ZipFile(zipFolder + os.sep + saveFolder + os.sep + fileName.replace('.', '-img.'), 'w')
        print('# Processing file: ' + fileName + ':')

        # go through all file in
        for name in zf.namelist():
            if name.find('.htm') == -1: continue
            content = str(zf.read(name))
            print('    # Processing file: ' + name + ':')

            # find all links
            beg = 0
            lastImage = ''
            while content.find(matcher, beg) != -1:
                inBeg = content.find(matcher, beg)
                inEnd = content.find('"', inBeg)
                url = content[inBeg:inEnd]
                beg = inEnd  # for next loop
                if url == lastImage:
                    continue  # skip
                print('        Fetching ' + url + '...')

                # begin request
                while True:
                    try:
                        f = ur.urlopen(url)
                        b = f.read()
                    except Exception as e:
                        print(e)
                        print('      !!redo ->' + name)
                        continue

                    # add to zip archive
                    zout.writestr(url[url.find('pictures'):], b)
                    break

                print('        ->  Done')
                lastImage = url
            print('    Done the file: ' + name)

        zout.close()
        zf.close();
        print('- Done the file: ' + zipFolder + os.sep + saveFolder + os.sep + fileName.replace('\.', '-img.'))

This script is single-threaded with automatic retry on network exceptions, downloading files sequentially. Because it runs in the console, you can stop it manually and see which file didn't finish, so I added a resume option: pass `x.zip` as the second command-line argument to continue downloading from that file onward.

#### Improvement: Fill in Whatever's Missing

This update mainly adds a check for whether the output file already exists, along with a few minor tweaks.

    if os.path.exists(tempImageName):
        print('# Passed ' + tempImageName)
        continue

You do have to manually clean up any half-finished file yourself, but it automatically fills in any missing archives, making things much more hands-off. Plus, since directory listing order can be somewhat arbitrary, this approach is way more convenient.

#### Improvement: Multithreading

Downloading was painfully slow—I couldn't stand it anymore. I thought the server response would be decent, but since the host is across the ocean, I decided to go multithreaded.

So the question was: how do you do multithreading? I looked up Python 3's multithreading usage—it's a bit convoluted since different versions vary quite a bit—and brought in `Queue`, a thread-safe data structure, to help coordinate everything:

    # init
    zipFolder = 'dl'
    saveFolder = 'imgs'
    maxThread = 4
    if not os.path.exists(zipFolder + os.sep + saveFolder):
        os.mkdir(zipFolder + os.sep + saveFolder)
    matcher = 'http://xxxx'
    socket.setdefaulttimeout(15)

    def worker():
        while True:
            fileName = q.get()

            # do fetching data, open .zip file
            tempName = zipFolder + os.sep + fileName
            tempImageName = zipFolder + os.sep + saveFolder + os.sep + fileName.replace('.', '-img.')
            if os.path.exists(tempImageName):
                print('# Passed ' + tempImageName)
                continue
            zf = zipfile.ZipFile(tempName, 'r')  # in file
            zout = zipfile.ZipFile(tempImageName, 'w')
            print('# Processing ' + fileName + ' (' + threading.current_thread().name + ')')

            # go through all file in
            for name in zf.namelist():
                if name.find('.htm') == -1:
                    continue  # skip non-htm file, like: *.css
                content = str(zf.read(name))

                # find all links
                beg = 0
                lastImage = ''
                while content.find(matcher, beg) != -1:
                    inBeg = content.find(matcher, beg)
                    inEnd = content.find('"', inBeg)
                    url = content[inBeg:inEnd]
                    beg = inEnd  # for next loop
                    if url == lastImage:
                        continue  # skip downloaded file like this: <a><img/></a>

                    # begin request
                    while True:
                        try:
                            f = ur.urlopen(url)
                            b = f.read()
                        except Exception as e:
                            print(e)
                            #print('      !!Redo')
                            continue

                        # add to zip archive
                        zout.writestr(url[url.find('pictures'):], b)
                        break

                    lastImage = url

            zout.close()
            zf.close()
            print('- Done the file: ' + tempImageName + ' (' + threading.current_thread().name + ')')
            q.task_done()

    # create threads
    q = Queue()
    for i in range(maxThread):
        print('creating: ' + str(i))
        t = threading.Thread(target=worker)
        t.daemon = True  # thread dies when main thread (only non-daemon thread) exits.
        t.start()

    # fill queue
    lstFile = [f for f in os.listdir(zipFolder) if os.path.isfile(os.path.join(zipFolder, f))]
    for item in lstFile:
        q.put(item)

    q.join()  # wait for ending

Multithreading is SO much faster! Out of caution, though, I masked out the actual URLs~

Here's the program output, complete with built-in skip/pass support:

    # Passed dl\imgs\979-img.zip
    # Passed dl\imgs\98-img.zip
    # Processing 980.zip (Thread-1)
    <urlopen error timed out>
    - Done the file: dl\imgs\980-img.zip (Thread-1)
    # Processing 981.zip (Thread-1)
    - Done the file: dl\imgs\981-img.zip (Thread-1)
    # Processing 982.zip (Thread-1)
    - Done the file: dl\imgs\982-img.zip (Thread-1)
    # Passed dl\imgs\983-img.zip
    # Processing 984.zip (Thread-1)
    - Done the file: dl\imgs\96-img.zip (Thread-2)
    # Processing 992.zip (Thread-2)
    - Done the file: dl\imgs\992-img.zip (Thread-2)
    # Processing 993.zip (Thread-2)
    - Done the file: dl\imgs\984-img.zip (Thread-1)
    # Processing 994.zip (Thread-1)
    - Done the file: dl\imgs\994-img.zip (Thread-1)
    # Passed dl\imgs\995-img.zip
    # Processing 996.zip (Thread-1)
    - Done the file: dl\imgs\993-img.zip (Thread-2)
    # Passed dl\imgs\997-img.zip
    # Processing 998.zip (Thread-2)
    - Done the file: dl\imgs\978-img.zip (Thread-3)
    # Processing 999.zip (Thread-3)
    - Done the file: dl\imgs\97-img.zip (Thread-4)
    timed out
    - Done the file: dl\imgs\998-img.zip (Thread-2)
    - Done the file: dl\imgs\999-img.zip (Thread-3)
    - Done the file: dl\imgs\996-img.zip (Thread-1)

After everything finished downloading, there were 2,011 image zip archives in total. I ran WinRAR's integrity test to check for corruption (if any archive had aborted midway, it wouldn't pass):

<center><img src="{{ site.baseurl }}/imgs/201512/dltest.png" style="max-width:100%;"/></center>

Huge sigh of relief once all 2,000+ archives passed—10 GB in total.

<center><img src="{{ site.baseurl }}/imgs/201512/dlfinish.png" style="max-width:100%;"/></center>

Plus the archives my server helped download, copied over directly via SCP (the SCP bundled with Git kept crashing on startup here, so I had to find another way):

<center><a href="{{ site.baseurl }}/imgs/201512/scp.png" target="_blank"><img src="{{ site.baseurl }}/imgs/201512/scp.png" style="max-width:100%;"/></a></center>

Welp, I guess this post just kind of fizzled out without a proper ending lmao
