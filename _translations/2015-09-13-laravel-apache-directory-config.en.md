---
ref: 2015-09-13-laravel-apache-directory-config
lang: en
translation_type: ai
translation_model: "Gemini"
translation_date: 2026-11-22
title: "Configuring Laravel's Site Path in Apache"
subtitle: "Debunking all those misleading config myths online!"
---

This month Alibaba Cloud launched its [`Cloud Wings Program`](http://www.aliyun.com/act/aliyun/campus.html), letting students buy a low-spec Alibaba ECS virtual machine on the cheap (10 CNY/month). This is probably one of the biggest student discounts offered by a domestic tech company so far =。=

Too bad I'm already starting my senior year of college! Still, I happened to have ideas for launching a few websites, so I grabbed this `ECS`. I can't help grumbling that domestic providers just aren't as generous as overseas ones—not only are there no free tiers, they're also super stingy about who qualifies for the discount. Your student info has to be registered in the national higher-education student registry (meaning vocational college students don't qualify); on top of that, they strictly cap the discount duration so renewals must fall before graduation—all I can say is, man, I wish I'd met you sooner! And the hardware specs are completely locked down: even if I want to bump them up slightly, nope, straight back to full price...

Anyway, enough rambling. Today I skipped going to the library to study for grad school entrance exams and instead set up the `Laravel` framework -。- the most badass `PHP framework` on earth!

Right off the bat, I got stuck installing Composer. There's no offline installer, only an online one. On my local Windows machine I use the UPUPW all-in-one stack, and its bundled PHP was broken—missing components (no OpenSSL). I installed the Windows OpenSSL CLI tool, which did absolutely nothing. PHP itself still needed OpenSSL built in.

With no other choice, I downloaded the latest PHP 5.6.13 x64 from the official site and overwrote the old one. Nice, it worked! Composer installed cleanly, and I followed the setup steps:

    composer config -g repositories.packagist composer http://packagist.phpcomposer.com
    composer create-project laravel/laravel mewxlaravel 5.0.22

After setting up the project and creating a new virtual host in UPUPW as usual, I hit a dilemma:

- Point the site directory to `/mewxlaravel`
- Point the site directory to `/mewxlaravel/public`

Laravel's web root is the `public` folder, yet if you point everything to `public`, Laravel still needs to load files from parent directories, which fails with permission errors. Pointing it to the Laravel root directory solves the permission issue since you can access `<domain>/public/index.php`—but my OCD just couldn't stand that!

I checked Apache's config file `/Apache2/conf/httpd-vhosts.conf`, and it looked like this, with all three paths pointing to the Laravel root directory:

    <VirtualHost *:80>
        DocumentRoot "D:/upupw/vhosts/learnlaravel"
    	ServerName 127.0.0.2:80
        ServerAlias laravel.5
        ServerAdmin webmaster@127.0.0.2
    	DirectoryIndex index.html index.htm index.php default.php app.php u.php server.php
    	ErrorLog logs/127.0.0.2-error.log
        CustomLog logs/127.0.0.2-access_%Y%m%d.log comonvhost
    	php_admin_value open_basedir "D:\upupw\vhosts\learnlaravel;D:\upupw\memcached\;D:\upupw\phpmyadmin\;D:\upupw\temp\;C:\WINDOWS\Temp\"
    <Directory "D:/upupw/vhosts/learnlaravel">
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
    <LocationMatch "/(inc)/(.*)$">
        AllowOverride none
        Require all denied
    </LocationMatch>
    <LocationMatch "/(attachment|attachments|uploadfiles|avatar)/(.*).(php|php5|phps|asp|asp.net|jsp)$">
        AllowOverride none
        Require all denied
    </LocationMatch>
    </VirtualHost>

After digging through a bunch of docs, I finally realized you only need to change the `DocumentRoot` path to `public`. The other two paths are permission-related and should stay pointing at the Laravel root directory. After editing, it looks like this (only one path changed):

    <VirtualHost *:80>
        DocumentRoot "D:/upupw/vhosts/learnlaravel/public"
    	ServerName 127.0.0.2:80
        ServerAlias laravel.5
        ServerAdmin webmaster@127.0.0.2
    	DirectoryIndex index.html index.htm index.php default.php app.php u.php server.php
    	ErrorLog logs/127.0.0.2-error.log
        CustomLog logs/127.0.0.2-access_%Y%m%d.log comonvhost
    	php_admin_value open_basedir "D:\upupw\vhosts\learnlaravel;D:\upupw\memcached\;D:\upupw\phpmyadmin\;D:\upupw\temp\;C:\WINDOWS\Temp\"
    <Directory "D:/upupw/vhosts/learnlaravel">
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
    <LocationMatch "/(inc)/(.*)$">
        AllowOverride none
        Require all denied
    </LocationMatch>
    <LocationMatch "/(attachment|attachments|uploadfiles|avatar)/(.*).(php|php5|phps|asp|asp.net|jsp)$">
        AllowOverride none
        Require all denied
    </LocationMatch>
    </VirtualHost>

Now you can **flex like a pro** to your heart's content! Because the [tutorial](https://github.com/johnlui/Learn-Laravel-5/) is for version 4.0.x, `<domain>/home` works too! (P.S. If URL rewriting is misconfigured, Auth routes will need to be accessed via `<domain>/index.php/home`.)
