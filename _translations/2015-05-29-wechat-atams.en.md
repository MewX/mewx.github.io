---
ref: 2015-05-29-wechat-atams
lang: en
translation_type: ai
translation_model: "Gemini"
translation_date: 2026-11-22
title: "A WeChat Subscription Account-Based Academic Affairs Management System"
subtitle: "A WeChat Official Account built in 3 days for a competition—my first brush with secure messaging on the platform"
---

I've been grinding away at code nonstop for a competition over the past couple of days—totally wrecked myself staying up until 4 AM two nights in a row.

The competition prompt called for an academic affairs management system built on top of the WeChat Official Accounts Platform. This was my very first time doing WeChat development, and also my first time writing a fairly large project in PHP.

First, you have to register an Official Account at `https://mp.weixin.qq.com/`. If you're just running a regular account, there isn't much to configure—just find message broadcasting in the left sidebar. However, the competition required us to develop it ourselves, meaning I had to implement WeChat's messaging service on my own server. I skimmed through the docs to grasp the basic communication mechanism: receive `GET` messages and return `RAW` `XML` data in a `specific format`.

Since I'd been working on the Android app for `Light Novel Library` (styled in Material Design, which required a ton of third-party compatibility libraries), I already had plenty of experience hunting down libraries on `GitHub`. This time was no exception—searching for `WeChat SDK` turned up tons of WeChat dev tools. Earlier when I searched on Baidu, I even saw visual drag-and-drop dev tools—I was speechless, Chinese devs really are next-level.

I narrowed it down to two representative libraries. One is `dodgepudding/wechat-php-sdk`, which has the most stars and the richest feature set; the other is `netputer/wechat-php-sdk`, the most lightweight package where every message reply supports overriding. The only catch was that it didn't support WeChat's `Safe Mode` (encrypted mode), which the competition explicitly required for transmitting data. Because the codebase was so clean and simple, I forked it and added message encryption and decryption myself—you can check it out at `MewX/wechat-php-sdk`. I only updated the text response part, though extending the rest is super easy: just mirror the changes made to `getResponseText(...)` in the other similar functions.

As for server hosting, to save on SAE (Sina App Engine) bandwidth, I used the NAT traversal feature of `New PeanutHull` (`新花生壳`). Originally my Tenda router came with built-in PeanutHull public IP DDNS, but it turned out not to work because our campus China Unicom broadband is itself behind carrier-grade NAT... So I had no choice but to use their intranet port mapping feature. It costs 1 RMB, and honestly it works pretty well. Once port mapping is enabled in PeanutHull, you have to use port 80—otherwise WeChat won't accept it—and then just map port 80 to your local machine via the router's `DMZ Host` settings.

# System Features

> 1    Account Operations
>
> - 11 Bind account (syntax: 11+username+password): e.g. 11+MewX+pwd \| Hey, maybe don't read your password out loud!
>
> - 12 Query profile info (syntax: 12)
>
> - 13 Change password (syntax: 13+old\_password+new\_password)
>
> - 14 Unbind account (syntax: 14+password)

----

> 2    Grade Queries
>
> - 21 All grades (syntax: 21)
>
> - 22 Course list (syntax: 22)
>
> - 23 Grade for a specific course (syntax: 23+course\_number)

----

> 3    Timetable Queries
>
> - 31 Today's timetable (syntax: 31)
>
> - 32 Tomorrow's timetable (syntax: 32)
>
> - 33 Yesterday's timetable (syntax: 33)
>
> - 34 This week's timetable (syntax: 34)
>
> - 35 Next week's timetable (syntax: 35)
>
> - 36 Specific date's timetable (syntax: 36+8-digit date, e.g. 36+20150513)

----

> 4    Notice Queries
>
> - 41 Notice list (syntax: 41)
>
> - 42 View notice (syntax: 42+notice\_number)

----

> 5    Exam Queries
>
> - 51 Upcoming exams (syntax: 51)
>
> - 52 Past exams (syntax: 52)

# Database Design

**Note: While writing this I already realized the `grade` table design isn't great, but I'm too lazy to change it now ㄟ(▔，▔)ㄏ**

```sql
    create table student(
    	stuid bigint not null primary key,
        wxid varchar(50),
        pwd varchar(256) not null,
        name varchar(20) not null,
        sex char(1) default 'M' check (sex in ('M','F')),
        ethnicgroups varchar(20) not null default '汉族',
        address varchar(50),
        birthplace varchar(50),
        birthday date,
        comments varchar(100) default '无',
        politicalstatus varchar(20),
        idcard char(18)
    );

    create table notice(
    	notid int not null primary key,
        title varchar(256) not null,
        content text(1024),
        time datetime not null
    );

    create table teacher(
    	R int not null primary key,
        name varchar(10) not null
    );

    create table classroom(
    	clsid int not null primary key,
        name varchar(20) not null,
        capacity int not null
    );

    create table course(
    	corid int not null primary key,
        name varchar(50) not null,
        tchid int,
        clsid int,

        constraint fk_cor_clsid foreign key (clsid) references classroom(clsid),
        constraint fk_cor_tchid foreign key (tchid) references teacher(tchid)
    );

    create table schedule(
    	schid int not null primary key,
        corid01 int, -- 45 min per
        corid02 int,
        corid03 int,
        corid04 int,
        corid05 int,
        corid06 int,
        corid07 int,
        corid08 int,
        corid09 int,
        corid10 int,
        corid11 int,
        corid12 int,

        constraint fk_sch_corid01 foreign key (corid01) references course(corid),
        constraint fk_sch_corid02 foreign key (corid02) references course(corid),
        constraint fk_sch_corid03 foreign key (corid03) references course(corid),
        constraint fk_sch_corid04 foreign key (corid04) references course(corid),
        constraint fk_sch_corid05 foreign key (corid05) references course(corid),
        constraint fk_sch_corid06 foreign key (corid06) references course(corid),
        constraint fk_sch_corid07 foreign key (corid07) references course(corid),
        constraint fk_sch_corid08 foreign key (corid08) references course(corid),
        constraint fk_sch_corid09 foreign key (corid09) references course(corid),
        constraint fk_sch_corid10 foreign key (corid10) references course(corid),
        constraint fk_sch_corid11 foreign key (corid11) references course(corid),
        constraint fk_sch_corid12 foreign key (corid12) references course(corid)
    );

    create table daytime(
    	dayid int not null primary key,
        schid int not null,
        stuid bigint not null,
        daydate date,

        constraint fk_day_stuid foreign key (stuid) references student(stuid),
        constraint fk_day_schid foreign key (schid) references schedule(schid)
    );

    create table exam(
    	exmid int not null primary key,
        name varchar(50) not null,
        clsid int not null,
        begtime datetime not null,
        duration int not null,
        corid int not null,

        constraint fk_exm_clsid foreign key (clsid) references classroom(clsid),
        constraint fk_exm_corid foreign key (corid) references course(corid)
    );

    create table grade(
    	grdid int not null primary key,
        stuid bigint not null,
        corid int not null,
        gradenew decimal(4,1),
        gradeold decimal(4,1),

        constraint fk_grd_stuid foreign key (stuid) references student(stuid),
        constraint fk_grd_corid foreign key (corid) references course(corid)
    );
```

# Codebase Structure

**I'll release the source code once the competition is over, so nobody just straight-up copies it.**

**Update: [Full Source Code](https://github.com/MewX/WeChat-AcademicTeachingAffairManagementSystem)**

- wechat.php

Entry point—the URL configured in WeChat's `Developer Center`. Configure `TOKEN`, `AppID`, and `EncodingAESKey`, then instantiate the wrapped SDK class.

----

- utils/pinyin\_engine.php

Converts Chinese characters to Pinyin. Since it's heuristic-based, the accuracy isn't great; there are plenty of dictionary-based alternatives on GitHub worth trying.

----

- utils/shell.php

Defines database-related utilities, local and SAE server parameters, and creates the PDO object.

----

- utils/sql\_no\_injection.php

A GPL-licensed collection of SQL injection prevention functions.

----

- utils/wechat\_sdk.php

The SDK package, already introduced in the opening section above.

----

- utils/official\_crypt/...

The encryption and decryption library taken straight from WeChat's official Safe Mode demo.

----

- serve/...

Handler modules dispatched to from `wechat.php`; all of them perform database operations.
