---
ref: 2014-12-02-Erya-Hang-post-analyze
lang: en
translation_type: ai
translation_model: "Gemini"
translation_date: 2026-11-22
title: "Packet Sniffing Analysis of an Erya General Education Question Bank"
subtitle: "Bonus: Download of 8,000 scraped questions included"
---

Because of mandatory online electives at school, I ended up using the Erya General Education (尔雅通识课) online learning platform. Since we had to submit assignments and online quizzes, I stumbled upon a site called "Erya General Education Question Bank" (尔雅通识课题库). It claimed to be open-source, which gave me a really good impression of it.

Basically, the way the question bank works is by scraping data from Erya's homework bank and aggregating it into its own database for search. I never really looked into scraping Erya directly, because I just finished those courses with an auto-AFK script (I tried an instant-complete script too, though I was worried about server-side checks), and even when CAPTCHAs were added, you could bypass them just by refreshing the page. The only thing I tried was crafting rogue requests against the homework bank—on the assignment page you could indeed request other questions, but you couldn't retrieve the answers, so I didn't dig any deeper.

Recently, the site's original URL got taken down. At first the author seemed ready to give up and announced on the site that they'd release the source code and database. Lately, though, it looks like they decided to keep it running and moved to a new domain—after all, that Alipay donation link really does rake in a ton of money. I had messed around with packet sniffing to pull questions from the site when I was bored before, which obviously broke once they switched servers. What really rubs me the wrong way now is that the author slaps a prominent GitHub link right on the homepage (with zero pushes in 10 months), poisoning the spirit of the open-source community (or maybe they were never part of it in the first place). On top of that, the upgraded site switched to HTTPS to make packet sniffing harder—totally burying their head in the sand and making it obvious they have no intention of actually open-sourcing it. So today I decided to have another go at sniffing its packets.

----

**First, take a look at the small database I scraped a long time ago:**

<center><a href="{{ site.baseurl }}/imgs/201412/01-erya-db-old.png" target="_blank"><img src="{{ site.baseurl }}/imgs/201412/01-erya-db-old.png" style="max-width:100%;"/></a></center>

I'm planning to grab a Chinese dictionary and scrape the entire database when I have some free time. No worries—I can bounce the requests across multiple cloud platforms as proxies.

Here's how to do it in Python:

Packet sniffing here is actually super simple—you just need to know how to send a POST request in Python. One thing to watch out for is adding a Referer header set to "https://www.erya.in/", since the site checks for cross-site requests.

Let's start by looking at the site's only script, main.js:

    function search() {
      $.post('/', {'keyword' : $('#keyword').val()}, function(data) {
        result = data['result']

        $('#_').html('<ul>')

        for (i = 0; i < result.length; ++i) {
          title = result[i]['title']
          type = result[i]['type']
          answer = result[i]['answer']
          ret = '<li><h5><small><strong>[' + type + ']</strong></small>&nbsp;' +
              title + '</h5></li>' + '<p class="answer">' + answer + '</p>'
          $('#_').append(ret)
        }

        if (result.length == 0)
          $('#_').append('<li><h5>æœªæ œç´¢åˆ°ç›¸å…³ç­”æ¡ˆ</h5></li>')

        $('#_').append('</ul>')

      }).fail(function() {
        $('#_').html('æŸ¥è¯¢å¤±è´¥')
      })
    }

    $("#search").click(search)
    $("#keyword").keypress(function(event) {
      if (event.keyCode == 13)
        search()
    })

    $(function() {
      $("#keyword").focus();
    });

This JS script handles the button click event: once clicked, it sends a POST request to "/" with the payload keyword=xxx. Normally you can use HTTP Analyzer to capture and inspect packets, and it can even simulate sending packets directly—super powerful!

Bonus: the POST URLs from the old version were "http://imhangerya0.duapp.com/" and "http://imhangerya1.duapp.com/".

You can tell from the first few lines of the script that the response is JSON, so we can go ahead and simulate the request in Python:

    server_url = "https://www.erya.in/";
    submit = [('keyword',keyword[0])];
    postData = urllib.urlencode(submit);
    #return postData;

    req = urllib2.Request(server_url, postData);
    req.add_header('Referer', "https://www.erya.in/");
    req.add_header('Content-Type',
        "application/x-www-form-urlencoded; charset=UTF-8");
    #req.add_header('Accept-Encoding', "gzip, deflate");
    req.add_header('Connection', "Keep-Alive");
    req.add_header('Cache-Control', "no-cache");

    ret = "";
    fd = urllib2.urlopen(req);
    while 1:
    	data = fd.read(1024)
    	if not len(data):
    		break
    	ret += data;

    j = json.loads(ret);

    reload(sys)
    sys.setdefaultencoding('utf8')
    okkkk = u'';

    for t in j[u'result']:
        okkkk += u"[ Title  ] " +t[u'title'] + u' | ' + t[u'type'] +
            u'<br/>[ Answer ] '+ t[u'answer'] + u'<br/><br/>';

    return (html_front + okkkk + html_back).encode('utf-8');

The snippet above is an excerpt from the handler function—just import the required packages and you can try running it in a Python script runner. The html_front and html_back variables above are just the surrounding HTML fragments returned by the response. (Those who know will get it right away.)

Here's what the processed output looks like:

    [ Title  ] 新约全书（New Testament）的包括：（） | 单选
    [ Answer ] 上述三项都对

    [ Title  ] protestantism是对哪个基督教分支的称呼 | 单选
    [ Answer ] 新教

That's all.

----

Didn't expect the site to actually get shut down... Oh well, no chance to scrape it anymore, so I'll just release the ~8,000 questions I scraped for everyone to study (**about 13%** of the full set)...

Unlike a certain site admin, I'm putting this out completely for free. **If you find it useful, please leave a comment**—a tiny bit of traffic is all I ask for...

Database download: <a href="{{ site.baseurl }}/downloads/erya.csv" target="_blank">erya.csv</a>

The question bank is definitely incomplete, because I never really intended to scrape the whole thing in the first place.
