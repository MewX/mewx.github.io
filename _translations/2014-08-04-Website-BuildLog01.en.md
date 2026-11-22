---
ref: 2014-08-04-Website-BuildLog01
lang: en
translation_type: ai
translation_model: "Gemini"
translation_date: 2026-11-22
title: "Website Build Report"
subtitle: "The inaugural build report for this personal homepage! Including my \"history\" of making webpages~"
---

This is the very first build report for this blog, and also a little recap of my journey in web design.

Before this, I considered using Google App Engine and other similar free cloud computing platforms to host the site, but GAE was the only free one I found. I wasn't familiar with Python to begin with, and micolog (a popular Python-based blog template online) wasn't easy to customize either. In the end, I chose GitHub Pages as my host (GitCafé is similar).

Building a site on GitHub is done with Jekyll (a static site generator written in Ruby). The top starter templates are Octopress and JekyllBootstrap—their official sites offer plenty of themes, and since it's written in Ruby, cross-platform compatibility is great!

After running Octopress locally, I found that `_config.yml` was packed with configuration options, making deep customization not all that easy. JekyllBootstrap looks pretty good and is worth recommending. Still, I ended up going the DIY route, mostly because I had plenty of free time back then.

----

**Here's a quick rundown of my history with web design:**

I first started making webpages 5 years ago, right when the CSS+DIV layout approach was taking off. I was just a middle schooler back then and didn't know much—I only knew how to edit HTML visually in FrontPage 2003 (and later SharePoint Designer 2007). Since neither required touching code, they felt super convenient at the time; looking back now, they were totally lame because their code editors were underpowered and their CSS3 and HTML5 support was terrible—I'd recommend switching to Dreamweaver CS6 instead. Page layouts back then were also built with tables, and with tables, the moment you resized the browser window, the whole table would warp, throwing off all the text and image placement along with it. That's when I discovered the editor's frame-drawing feature—namely, the `<div>` tag.

Back then, I also used to grab JavaScript effects from JS snippet sites and paste them into my HTML, but IE would block them every single time and force you to allow them manually, which was a huge pain. Nowadays IE has loosened up on certain JS execution so you don't have to mess with website security certificates anymore, making things much easier.

In those days, dynamic effects were pretty much done with either JS or Flash, and often both together. Images and graphics were handled straight in Fireworks; later I realized Fireworks' slice tool could export full webpages using a CSS+DIV layout, so I thought I definitely had to put that feature to good use. As a result, the webpages I made for competitions back then were basically cobbled together out of image slices.

Another funny thing from back then: if you looked at the code for round buttons on webpages, they were actually sliced as rectangles, because polygonal slices took up a ton of code. Today, CSS3 can create round buttons directly—even just seeing how the mouse cursor responds feels so satisfying.

----

**How this site was built:**

By chance, I noticed the `.org` domain for my handle MewX hadn't been registered yet, so I snapped it up right away.

After registering it, I didn't bother renting a server. I had rented shared hosting the year before, and the performance wasn't great—after sitting idle for a while, visits would error out and it needed warm-up time before loading properly. Besides, I couldn't even fill up the 300MB of storage I rented.

Most mainstream blog and forum templates are written in ASP or PHP, dynamic and backed by databases. Yet after a year of using one, I realized my database utilization was pitifully low—paying for a full server would be a total waste.

Then I happened to hear from Phonzia that they'd set up a site hosted on GitHub Pages, so I decided to make full use of this platform and build a site of my own~~

(You can search online for how to set up a GitHub Pages Repository.)

(You can search online for Jekyll Hello World examples.)

As mentioned earlier, I didn't use a ready-made template, so I fell back on my old skills to build the site from scratch. After all, I'd always made static sites anyway, and since this host restricts me to static pages, I could focus purely on writing static pages.

Having not written webpages for several years, I'd noticed from browsing the web recently just how rich webpage animations had become—an animation can even smoothly reverse back along its path if interrupted mid-way! Pulling that off used to take tons of lines of JS. Now I learned it's all done with CSS3, executed entirely by the browser—not only powerful, but super convenient. So I searched on Google and found a site called W3Schools (http://w3schools.com) to learn from. It's a super thorough site where each topic only takes a few pages to get through, making it effortless to get started. (Later I noticed tons of domestic copycat sites like W3School and W3CSchool—all straight-up copied from this site.)

Having heard so much about CSS+DIV architecture, I figured it was time to put it into practice properly, so I built this entire website from start to finish with `<div>` tags.

I went all-in chasing slick page animations (something I never really got to enjoy before), and soon hit a bottleneck: CSS3 doesn't support global animations, meaning an animation can only apply to the element itself and can't touch another element's cheese.. While studying the source code of other people's sites, I discovered the jQuery library, picked up the basics on W3Schools as well, and used it to build the animated language-switcher button in the top-right corner. jQuery fills in CSS3's gaps nicely, and its animation effects are top-notch compared to the old ways.

*P.S. The actual language switching will be implemented in a future update. It shouldn't be too hard now that I've mostly mastered Liquid—filtering by filename or `post.title` in Liquid will do the trick.*

----

The centerpiece of this build is the set of buttons on the right side. They use the latest W3C CSS3 tricks—turning `::before` and `::after` pseudo-elements into animated elements and adding `:hover` effects to both. You can check the comments in this site's `framwork.css` stylesheet for the details; you'll learn a lot from it. Of course, a big part of what I did here was also learned from other websites.

*When it comes to web development, you really have to inspect the source code of other great sites to pick up techniques you never knew existed \_(:з」∠)\_.*

*Finally, visitors are always welcome to leave comments, offer suggestions, or push to [this site's source code](https://github.com/MewX/mewx.github.io). (LICENSE: GPLv2)*
