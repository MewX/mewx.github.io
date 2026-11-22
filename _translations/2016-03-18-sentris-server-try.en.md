---
ref: 2016-03-18-sentris-server-try
lang: en
translation_type: ai
translation_model: "Gemini"
translation_date: 2026-11-22
title: "Configuring a Pocket-Sized Sentris VPS (75 RMB / ~$11 for 3 Years)"
subtitle: "Bare-bones specs, unbeatable price: 1GB disk, 1 vCPU, 128MB RAM, and 250GB/month bandwidth!"
---

A couple of days ago, [Wushao](http://weibo.com/ranxiangzi) from our group chat recommended an absurdly cheap VPS provider. Because the specs are tiny, the price is ridiculously low. I clicked through to take a look: [http://www.sentris.net/billing/aff.php?aff=245&pid=794](http://www.sentris.net/billing/aff.php?aff=245&pid=794). Sure enough, the specs were shockingly bare-bones—but word was that running Shadowsocks only takes around 30MB of RAM, so I couldn't resist.

## Recommended Specs

2GB disk; 1 vCPU; 128MB RAM; 250GB/month bandwidth.

*I didn't think it through when I ordered mine, and 1GB of disk space is genuinely too tight. Quoting [an answer I wrote on Zhihu](https://www.zhihu.com/question/19757001/answer/91325669):*

    Currently running: Shadowsocks (without supervisor) and Nginx + PHP. RAM usage is 35MB, with 280MB of disk space left.
    After installing mariadb-server, 100MB of disk remains—enough to run some lightweight PHP apps without trouble.
    Also installed Python 2.7 (which comes with a built-in simple HTTP server); checked Python 3.5 and it would take another 35MB of disk space.

    So as it stands, RAM isn't the bottleneck—disk space is!

## Setup Guide

The default OS image is CentOS x86, which is way too bloated. I switched to `ubuntu-15.10-x86_64-minimal.tar.gz`, which has several advantages so far:

- Ships with Python 2.7+ (CentOS only came with 2.6.6)
- No `supervisor` preinstalled—that thing eats up quite a bit of system resources
- A friendlier package manager (`apt`) that clearly shows download size and installed disk footprint

### Shadowsocks

If you're from China, you already know the drill—this is always the very first thing to install on a personal overseas VPS, lol.

    apt-get install python-pip
    pip install shadowsocks
    vim /etc/shadowsocks.json

Edit the configuration file as follows:

    {
        "server":"0.0.0.0",
        "server_port":8484,
        "local_port":1080,
        "password":"********",
        "timeout":600,
        "method":"rc4-md5",
        "fast_open": false
    }

Then start and stop the daemon with:

    ssserver -c /etc/shadowsocks.json -d start
    ssserver -c /etc/shadowsocks.json -d stop

*P.S. Plain `rc4` isn't secure, though `rc4-md5` is still safe enough!*

### Nginx + PHP

    apt-get install nginx
    apt-get install php5
    apt-get install php5-fpm

Next, just configure Nginx:

*P.S. If you'd like to set up SSL, check out my earlier post: [Server Setup Notes: ECS + LNMP + SSL]({{ site.baseurl }}/blog/201510/server-config-record/). By the way, there's also [Let's Encrypt](https://letsencrypt.org) now, which lets you issue free, publicly trusted certificates yourself.*

    user www-data;
    worker_processes auto;
    pid /run/nginx.pid;

    events {
            worker_connections 768;
            # multi_accept on;
    }

    http {
        ##
        # Basic Settings
        ##
        sendfile on;
        tcp_nopush on;
        tcp_nodelay on;
        keepalive_timeout 65;
        types_hash_max_size 2048;
        # server_tokens off;
        # server_names_hash_bucket_size 64;
        # server_name_in_redirect off;

        include /etc/nginx/mime.types;
        default_type application/octet-stream;
        index   index.html index.htm index.php default.html default.htm default.php;

        server { # php/fastcgi
          listen 80;
          server_name test.mewx.org;
          root /var/www/test;
          index   index.html index.htm index.php default.html default.htm default.php;

          location ~ \.php$ {
            include fastcgi.conf;
            fastcgi_index index.php;
            fastcgi_pass unix:/var/run/php5-fpm.sock; #127.0.0.1:9000;
          }
        }

        ##
        # SSL Settings
        ##
        ssl_protocols TLSv1 TLSv1.1 TLSv1.2; # Dropping SSLv3, ref: POODLE
        ssl_prefer_server_ciphers on;

        ##
        # Logging Settings
        ##
        access_log /var/log/nginx/access.log;
        error_log /var/log/nginx/error.log;

        ##
        # Gzip Settings
        ##
        gzip on;
        gzip_disable "msie6";

        # gzip_vary on;
        # gzip_proxied any;
        # gzip_comp_level 6;
        # gzip_buffers 16 8k;
        # gzip_http_version 1.1;
        # gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

        ##
        # Virtual Host Configs
        ##
        include /etc/nginx/conf.d/*.conf;
        include /etc/nginx/sites-enabled/*;
    }

    #mail {
    #       # See sample authentication script at:
    #       # http://wiki.nginx.org/ImapAuthenticateWithApachePhpScript
    #
    #       # auth_http localhost/auth.php;
    #       # pop3_capabilities "TOP" "USER";
    #       # imap_capabilities "IMAP4rev1" "UIDPLUS";
    #
    #       server {
    #               listen     localhost:110;
    #               protocol   pop3;
    #               proxy      on;
    #       }
    #
    #       server {
    #               listen     localhost:143;
    #               protocol   imap;
    #               proxy      on;
    #       }
    #}

### Trimming Down the System

#### Removing Unused Locale Files

While inspecting disk usage, I noticed a couple of unexpectedly huge directories:

- `/usr/lib`
- `/usr/share`

Both contained folders taking up around 100MB each. The biggest culprit was `/usr/lib/locale/locale-archive`, which after some digging turned out to be system locale data.

Following [this guide](http://unix.stackexchange.com/questions/90006/how-do-i-reduce-the-size-of-locale-archive), I shrank that file from 200MB down to 16MB—massive savings!

#### Removing Unnecessary Services

After installing PHP, I noticed an extra `apache2` service had snuck in. After checking with `which` and `whereis`, I decided to ditch it—after all, I'm already running Nginx.

    apt-get remove apache2

Even after uninstalling, though, the service script was still lingering in `/etc/init.d`, so I went hunting for a cleaner fix.

In the end, [this Ask Ubuntu answer](http://askubuntu.com/a/387793) did the trick:

    Follow these steps to remove the apache2 service using Terminal:
    sudo service apache2 stop
    sudo apt-get purge apache2 apache2-utils apache2.2-bin apache2-common
    sudo apt-get autoremove
    which apache2  - should return a blank line
    sudo service apache2 start  - should return apache2: unrecognized service
