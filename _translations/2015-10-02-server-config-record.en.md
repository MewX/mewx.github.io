---
ref: 2015-10-02-server-config-record
lang: en
translation_type: ai
translation_model: "Gemini"
translation_date: 2026-11-22
title: "Server Setup Notes: ECS + LNMP + SSL"
subtitle: "My first encounter with SSL—and boy, did it put me through the wringer"
---

Using the same ECS I snagged through Alibaba Cloud's [`Cloud Wings Program`](http://www.aliyun.com/act/aliyun/campus.html), I finally put a few domains I had lying around to use and hooked them up with SSL certificates too. Jotting everything down here as a record~

I ran into a few snags along the way—for instance, the SSL certificate worked fine on desktop, yet Android kept flagging it as untrusted. I dug up a fix for that, as well as the issue where an LNMP vhost directory refuses to be deleted even after removing the `vhost` record.

## Installing LNMP

You can check out the [official website's tutorial](http://lnmp.org/)—it's super detailed. Here's the command list:

    Usage: lnmp {start|stop|reload|restart|kill|status}
    Usage: lnmp {nginx|mysql|mariadb|php-fpm|pureftpd} {start|stop|reload|restart|kill|status}
    Usage: lnmp vhost {add|list|del}
    Usage: lnmp database {add|list|del}
    Usage: lnmp ftp {add|list|del}


If you need Apache, you'll want [`LNMPA`](http://lnmp.org/lnmpa.html). It simply adds Apache on top, mainly so Apache and Nginx can divide the workload and play to each other's strengths—though it's heavier on RAM, with 1 GB or more recommended.

## Upgrading MySQL

What makes this LNMP stack nicer than other management panels is its fully automated upgrade capability. The installer comes with an `upgrade.sh` script. Just run:

    screen -S upgrade
    ./upgrade.sh mysql

That launches the upgrade wizard (it takes quite a while, so running it inside `screen` is strongly recommended). Likewise, every other component can be upgraded the same way. During the upgrade it pulls packages from the official mirrors, asks you for the target version number, and automatically handles downloading and compiling.

That said, because the automated script relies on available download mirrors, the absolute latest official release often fails to download—for example, today's latest version is `5.6.27`, while the newest one that actually downloaded was `5.6.21`. Still, that already meets Laravel's recommended `5.6` requirement.

Also, during the upgrade (starting from the compilation phase), it automatically shuts down all LNMP services. You can manually start them back up if needed, though it's best not to interrupt it.

## Applying for an SSL Certificate

Free certificates are typically Class 1 `SSL DV` certs—basic, sure, but way better than self-signed certs! Instant street cred!

Right now the two best free SSL certificate providers are [`StartSSL`](https://startssl.com/) and [`WoSign`](https://wosign.com/).

### StartSSL

Their verification is fairly strict—they'll actually look up your address and personal info on a map to make sure the place exists before issuing you a login certificate.

In other words, you *can* use fake info, just don't make it *too* fake! There are plenty of guides out there for this, and I just followed one of them~

### WoSign

This company is honestly hilarious! Their verification is super lax too—I anonymously applied for 3 sets of certificates... What's funny is that back in September, their free cert covered 10 domains and lasted 3 years. I just went to take a peek, and now the free cert only binds a single domain (`www` and `@` count as one), with validity slashed to 1 year! Pretty disappointing—the free tier got nerfed hard.

As a domestic certificate authority, they're actually quite generous, though not very rigorous: login doesn't enforce SSL client certs, verification isn't strict, and certs are generated completely automatically—meaning you could churn out a whole pile of spoofed certs.

## Configuring Nginx

Here's what I wanted my server configuration to do:

- Redirect all `http (80)` requests to `https (443)`
- Redirect all `www` domain requests to the bare `@` domain

Here's the config file:

    server {
        listen 80;
        server_name xxx.com www.xxx.com;
        rewrite ^/(.*) https://xxx.com/$1 redirect;
    }

    server
    {
        listen 443;
        #listen [::]:80;
        server_name xxx.com www.xxx.com;
        index index.html index.htm index.php default.html default.htm default.php;
        root  /www/xxx;

        if ($host = 'www.xxx.com') {
            rewrite ^/(.*) https://xxx.com/$1 redirect;
        }

        ssl on;
        ssl_certificate /root/documents/keys/xxx_ssl.crt;
        ssl_certificate_key /root/documents/keys/xxx_out.key;

        # ... ...
    }

One block handles `http` requests on port 80, and the other handles `https` requests on port 443. For redirects, I used a 302 temporary redirect here. That's not great for SEO, so I'm only using 302 while debugging. Earlier I used a 301 redirect, and browser caching was *so* aggressive that once cached it refused to ever refresh—301 truly became a permanent redirect =。= So I recommend sticking to 302 during debugging instead of 301. If you accidentally use 301, you'll have to clear your browser cache.

Here's the 301 version, which is better for search engine indexing:

    server {
    listen 80;
    server_name xxx.com www.xxx.com;
    rewrite ^/(.*) https://xxx.com/$1 permanent;
    }

    server
    {
        listen 443;
        #listen [::]:80;
        server_name xxx.com www.xxx.com;
        index index.html index.htm index.php default.html default.htm default.php;
        root  /www/xxx;

        if ($host = 'www.xxx.com') {
            rewrite ^/(.*) https://xxx.com/$1 permanent;
        }

        ssl on;
        ssl_certificate /root/documents/keys/xxx_ssl.crt;
        ssl_certificate_key /root/documents/keys/xxx_out.key;

        # ... ...
    }

Yep, just change `redirect` to `permanent`. All done—here's a screenshot to commemorate the occasion:

<center><img src="{{ site.baseurl }}/imgs/201510/ssl-preview.jpg" style="max-width:100%;"/></center>

## Deleting an LNMP Project

Running `lnmp vhost del` alone isn't enough, because sometimes you'll find you can't delete the vhost directory.

For example, running:

    rm -rf www
    chmod 777 www/.user.ini

both throw `Operation not permitted`. Renaming the folder works fine, yet that file refuses to be deleted. After searching around for a while, here's how to remove it:

    # lsattr .user.ini
    ----i--------e-- .user.ini

    # chattr -i .user.ini
    # lsattr .user.ini
    -------------e-- .user.ini

    # rm .user.ini

Done!

Quick tip: Whenever you find that even `root` can't modify a file, it's usually because the file was locked using `chattr`. The `chattr` command is very powerful—some of its features depend on Linux kernel support, though practically all production Linux systems nowadays run kernel 2.6 or higher. Tweaking file attributes with `chattr` can improve system security, though it isn't suitable for every directory (it cannot protect `/`, `/dev`, `/tmp`, or `/var`). `lsattr` displays the file attributes set by `chattr`.

## Fixing "Untrusted Certificate" Warnings on Android

Every single browser on Android uniformly flagged the certificate as untrusted—I tested Google Chrome, UC Browser, 360 Data-Free Browser, Firefox, and Via. Here's a screenshot from Chrome:

<center><img src="{{ site.baseurl }}/imgs/201510/cert-err.jpg" style="max-width:100%;"/></center>

Looked it up and turns out this is pretty common: StartSSL isn't included in Android's built-in root certificate store, so every browser on Android fails verification. Apparently StartCom's Class 1 cert is issued by an `intermediate CA` that Android doesn't recognize on its own. Following the fix I found online, all you need to do is bundle StartCom's CA certificate chain into your own certificate file.

Head to [http://www.startssl.com/certs/](http://www.startssl.com/certs/) and grab StartCom's certificate chain bundle, named `ca-bundle.crt`. Once downloaded, use `cat` to merge it with your own certificate:

    wget http://www.startssl.com/certs/ca-bundle.crt -O startssl-ca-bundle.crt # download
    cat xxx_ssl.crt startssl-ca-bundle.crt > xxx_ssl_new.crt # concatenate into one file
    vim pudieku_ssl_new.crt # insert a newline between the joined certificates in the middle

Then update `ssl_certificate` in your Nginx config to point to this new file~

    lnmp nginx restart

Problem solved! Screenshot time:

<center><img src="{{ site.baseurl }}/imgs/201510/cert-pass.jpg" style="max-width:100%;"/></center>
