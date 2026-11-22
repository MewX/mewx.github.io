---
ref: 2014-12-11-stylish-addon-modify-baidu
lang: en
translation_type: ai
translation_model: "Gemini"
translation_date: 2026-11-22
title: "Customizing Your Search Page with the Stylish Extension"
subtitle: "How are you supposed to focus on searching with a search engine this cute?!"
---

The new Baidu homepage lets you set a custom background, so I finally decided to give it a try and slapped a K-ON! wallpaper on there. Turns out the search box and logo were blocking the cute girls' faces—seriously?! I needed a transparent search box and logo! So I opened up "Inspect Element" and added an opacity property to that section's CSS. It immediately looked way more harmonious, but tweaking it manually every time is totally inconvenient, so I got super excited about writing an extension for it O(∩_∩)O ~

After a quick search, I found an extension called Stylish available for both Firefox and Chrome that automatically overrides CSS stylesheets when a page loads. I checked the homepage's HTML and found that all I had to do was make the div with the id #head_wrapper transparent. (Code is posted at the end.)

Here's how it looks after the tweak—the first screenshot is with the mouse away, and the second is on hover:

<center><a href="{{ site.baseurl }}/imgs/201412/02-stylish-baidu-home.png" target="_blank"><img src="{{ site.baseurl }}/imgs/201412/02-stylish-baidu-home.png" style="max-width:100%;"/></a></center>

<center><a href="{{ site.baseurl }}/imgs/201412/03-stylish-baidu-home-focus.png" target="_blank"><img src="{{ site.baseurl }}/imgs/201412/03-stylish-baidu-home-focus.png" style="max-width:100%;"/></a></center>

However, the search results page jumps straight back to a plain white background, which was super annoying. So I added translucency and a background image to the results page too, as shown below (same deal: first is with the mouse away, second is hovering over the results):

<center><a href="{{ site.baseurl }}/imgs/201412/04-stylish-baidu-result.png" target="_blank"><img src="{{ site.baseurl }}/imgs/201412/04-stylish-baidu-result.png" style="max-width:100%;"/></a></center>

<center><a href="{{ site.baseurl }}/imgs/201412/05-stylish-baidu-result-focus.png" target="_blank"><img src="{{ site.baseurl }}/imgs/201412/05-stylish-baidu-result-focus.png" style="max-width:100%;"/></a></center>

The results page needed one extra step: setting the div's width to 100%, otherwise the right side doesn't have a white backdrop and looks really ugly.

----

Below is the Stylish code to make the Baidu search box transparent and add a background to the search results:

    @namespace url(http://www.w3.org/1999/xhtml);

    @-moz-document domain("baidu.com") {

        #head_wrapper {
          opacity:0.4;
          transition: all 0.2s ease-in-out;
        	-moz-transition: all 0.2s ease-in-out;
        	-o-transition: all 0.2s ease-in-out;
        	-webkit-transition: all 0.2s ease-in-out;
        }
        #head_wrapper:hover {
          opacity:0.8;
        }

        #wrapper_wrapper, #main_wrapper {
          background-color:rgb(64, 64, 64);
          background-image:url("http://g.hiphotos.baidu.com/super/crop=166,0,16\
    87,1048/sign=622892a28eb1cb132a266653e0656078/03087bf40ad162d9a4539b5112dfa\
    9ec8a13cd3a.jpg");
          height: 100%;
          width: 100%;
          z-index: -10;
          background-position: center 0px;
          background-repeat: no-repeat;
          background-attachment: fixed;
          background-size: cover;
          opacity:0.8;
        }

        #container {
          width:100%;
          background-color:#FFF;
          opacity:0.5;
          transition: all 0.2s ease-in-out;
        	-moz-transition: all 0.2s ease-in-out;
        	-o-transition: all 0.2s ease-in-out;
        	-webkit-transition: all 0.2s ease-in-out;
        }
        #container:hover {
          opacity:0.85;
        }
    }

That's all.
