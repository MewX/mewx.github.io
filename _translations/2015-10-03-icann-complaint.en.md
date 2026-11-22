---
ref: 2015-10-03-icann-complaint
lang: en
translation_type: ai
translation_model: "Gemini"
translation_date: 2026-11-22
title: "Transferring a Domain Out via an ICANN Complaint (from 163ns)"
subtitle: "Documenting all the hassles of transferring a domain away from a shady domestic registrar, filing an ICANN complaint, reluctantly handing over personal ID info, and the tear-jerking journey of finally moving to the super-affordable NameSilo (not really)!"
---

There are tons of domestic domain registrars in China, and when I first got into this with `mewx.org`, I just *had* to pick the notoriously awful `China Inter (163ns)`. Seeing all the perks of overseas registrars now, I finally decided to transfer out. Like I said though, this registrar is ridiculously shady and piles on all sorts of hoops to jump through: they demand that you print out forms, mail them along with a copy of your ID card to their headquarters, pay a 50 RMB transfer-out fee (not even a renewal!), and then pester customer support endlessly. I almost actually went through with it...

Then I thought about it: domestic prices aren't *that* expensive, and the transfer fee alone would cover a whole year of renewal, so I chickened out... I even considered just switching domains to `mewx.me` and setting up a 301 permanent redirect on the old domain via CloudFlare, though I'd still have to renew the old one anyway. Ugh, I'm just so lazy...

So I did a bunch of digging and came across [a miserable case](http://www.happysky.org/archives/1385), [a badass case](http://club.domain.cn/forum.php?mod=viewthread&tid=1102054), and [a discussion thread](http://club.domain.cn/forum.php?mod=viewthread&tid=1975504). Then I happened to search `ICANN complaint`, and it turns out filing a complaint to transfer a domain out of a domestic registrar is practically the standard way to do it!

## A Quick Chat About Domain Registrars

### Domestic Registrars

Before jumping into any domestic registrar, I strongly suggest checking their pricing and transfer-out process, and searching keywords like `163ns trash` online—otherwise if you just search `how is 163ns`, all you'll get is official PR fluff.

As for the advantages of domestic registrars, pretty much the only one is being able to register `.cn` domains at a lower price. (In fact, `.cn` domains are getting cheaper and cheaper—35 RMB a year right now; the main thing is overseas registrars don't offer `.cn` registration.) Beyond that, I honestly can't find any other perks. Take WHOIS privacy protection, for example: it only works for specific TLDs like `.com`, `.net`, and `.org`. By the time I filed my complaint, 163ns had already discontinued privacy protection for `.org`. Yeah, right.

The biggest headache is real-name verification. If you don't do real-name verification for a domestic domain, they might just kill your DNS resolution out of nowhere, plus they spam you with reminder emails all day long nagging you to verify your identity...

If you *have* to register domestically, I'd just recommend `HiChina (万网)` (currently acquired by `Alibaba`).

### Overseas Registrars

The most famous one is GoDaddy, but it's still a bit pricey—a `.com` domain costs over 100 RMB a year, and adding privacy protection brings it to several hundred RMB annually. Even if the service is great, that's way too expensive to stomach...

After lots of research, the cheapest registrar with a solid reputation is [namesilo](https://www.namesilo.com/): rock-bottom prices, free privacy protection, free domain email forwarding, and so on—basically everything I need. The only downside is that their DNS propagation/TTL takes a bit long, all over 1000s. My workaround is pointing DNS to CloudFlare, which gives me both DNS and a CDN, and the speed in China is actually pretty decent.

## The ICANN Complaint Process

Honestly, there isn't much of a "process"—you just fill out a form and you're done.

### Pros (Copy-Pasted)

1. No need to mail any documents—protects your privacy;
2. No fees to pay—completely free;
3. No dealing with the registrar's attitude—peace of mind;
4. As long as the registrant email is yours, nothing else matters—you can transfer the domain out;
5. Get your transfer auth code quickly and move out;

### The Complaint Form

(Click to view the full-resolution image)

<center><a href="{{ site.baseurl }}/imgs/201510/icann-complaint-big.jpg" target="_blank"><img src="{{ site.baseurl }}/imgs/201510/icann-complaint.jpg" style="max-width:100%;"/></a></center>  

Once submitted, just sit back and wait for the email:

<center><img src="{{ site.baseurl }}/imgs/201510/icann-received.jpg" style="max-width:100%;"/></center>

Word has it that domain resellers get fined if complaints are filed against them, so no need to say much—just wait for their email~

*P.S. For WHOIS lookups, I recommend [ChinaZ](http://whois.chinaz.com/) and [whois.net](https://www.whois.net/).*

----

## Update: 2015/10/06

Yesterday I received a confirmation email from ICANN letting me know they've nudged the registrar for me:

    Dear xyz,

    Thank you for submitting a Transfer complaint concerning the domain name mewx.org. Your report has been entered into ICANN's database. For reference your ticket ID is: XOG-066-xxxxx.

    A 1st Notice will be sent to the registrar, and the registrar will have 5 business days to respond.

    For more information about ICANN's process and approach, please visit http://www.icann.org/en/resources/compliance/approach-processes .

    Sincerely,

    ICANN Contractual Compliance

    ############################################

    The problem summary ... ...

Today I got a **canned template email** from the registrar. Pretty annoying—they didn't just send me the transfer auth code directly:

    Dear Customer,

    Hello!
    We have received a notification from ICANN regarding your transfer-out request for the domain [ mewx.org], and we are contacting you regarding this transfer.
    To protect the rights and interests of the domain owner and prevent malicious transfers by others, we need to verify the domain owner's identity. If you cannot provide the relevant proof, we have reason to suspect an identity dispute over this domain. ICANN also requires verifying that the transfer applicant is the true domain owner before processing a transfer-out. According to ICANN's transfer policy, domains with an identity dispute cannot be transferred out.

    If you confirm that you initiated this transfer yourself, please cooperate with us by sending scanned copies of the following materials from the domain owner's email address to registrar@55hl.com. Once we receive and review your materials, we will send the domain transfer code to the domain owner's email address. Thank you for your cooperation.

    Required materials:
    1. Scanned copy of the domain owner's ID document
    2. Scanned copy of the Transfer Application Form with personal signature (or company seal if registered to a company)
    3. Scanned copy of the Disclaimer Form with personal signature (or company seal if registered to a company)

    Upon receiving your confirmation reply, Jiangsu Bangning will send the transfer code to the registrant's email address within 5 business days.
    If this request was not initiated by you, please reply to this email as soon as possible to inform us.

    We will report your response truthfully to ICANN.
    Please cooperate. Thank you!

What they're asking for in this email is such a hassle—printing, signing, scanning, and all that. Even developer verification wasn't this annoying, and ICP filing just took sending a photo. Totally unacceptable!

And look at the sender and company name on this email—what the heck, I clearly registered through "China Inter (163ns)", so how did it turn into `Jiangsu Bangning (55hl.com)`?! I really don't get these domestic companies. Even the forms attached to the email list the company as `Shangxun International (商讯国际)`. Tsk tsk tsk, super unprofessional—you can tell just from the parent company's domain name.

So I went looking for more domain transfer cases, but most of them were from years ago (2009–2013) with nothing recent. I wasn't 100% sure what ICANN's exact rules say, so to save time I replied with a photo of my ID card attached, and for the forms they wanted printed, filled out, signed, and scanned, I just sent them back as digital files without signatures:

    Dear Staff,

    Hello, first of all, thank you for your company's prompt response!
    I am xyz (xyz), the holder of the domain "mewx.org". In accordance with ICANN regulations, I need to verify my personal identity, so I have attached the original photo of my ID card.
    Regarding your company's requirement to print and scan two additional forms, this increases both the time span and difficulty of transferring the domain, and is not stipulated in ICANN's rules. I believe this practice obstructs customers from smoothly transferring their domains out. However, out of respect for your company's procedures, I have attached digital versions of both forms.
    As an individual customer, I hope to receive the transfer code as soon as possible. Thank you again for your prompt reply!

    2015/10/06
    xyz


    ---------- In English ----------

    Dear staff:

    Thank you for quick response!
    I am xyz, the domain holder of "mewx.org". And as is asked in regulation of ICANN, I provide my personal identity by attaching the photo of my ID cardin this email.
    Your company's asking me to print 2 forms and scan them, increases the span of transferring time and the difficulty of my getting Auth-code, which it's not defined by ICANN. I believe this action is not favorable for customers to transfer domain, it's an obstacle! However, for respectful purpose, I attach the 2 docs in digital version.
    As a personal customer, I am hoping to get Auth-code as quick as possible. Thanks again!

    Best wishes
    xyz


    ------------------ Original ------------------

    ... ...

I CC'd `compliance-tickets@icann.org`, though because I wrote it in a hurry, I forgot to include two things:

1. First confirming there wouldn't be any further requirements before sending my personal info—otherwise sending them my ID only for them to demand money afterward would be such a pain (that's literally what I'm worried about right now);
2. Citing ICANN's actual complaint clause to push back: `I am the Registered Name Holder and my email address is listed as the registrant's in the registration information, but the registrar requested proof of my identity.`;

If you're a reader with time on your hands, you can try going back and forth with them using that clause above, arguing that the registration agreement is bound to your email address and they shouldn't require extra proof of identity. (Though in China, I figure it's better to just suck it up—plenty of people have already handed over their personal info anyway... better to save time.) Going back and forth can easily drag on for months; past cases took around 1–3 months.

First of all, folks like me don't really have a bulletproof excuse to demand the auth code outright—I just didn't want to pay that fee, since it's enough to renew for a whole year, which really ticked me off. ICANN rules do allow registrars to charge a transfer fee, so we don't have the high ground there. Where we *do* have the high ground is when the registrar obstructs the transfer—like I said, making me print, sign, and scan forms is way too time-consuming, so I stayed polite while trying to save time (read: be lazy).

As for whether you should push back aggressively: in my opinion, while your domain is still in their hands, you just have to swallow your pride and play nice. People online who acted all high and mighty got their transfer code only to find their domain locked so it couldn't be transferred! That's what happens when you try to act tough. No matter how pissed you are inside, save the cursing until *after* the transfer goes through lol. Hoping the next email is straight-up the auth code!

----

## Update: 2015/10/08

Alright, sure enough, this email has the transfer code! Here's what it says:

    Dear User,

    Hello!
    Our company has received your request to transfer your domain out of Xinnet. Below is the relevant domain transfer information—please check it carefully.
    Domain domain[  mewx.org ]
    Domain transfer password: [ owner-invalid   ]

    Please contact your new registrar promptly to complete the transfer.
    Leaking your domain transfer authorization code may result in changes to domain ownership and management rights, so please keep and use it safely. To ensure the security of your domain, the system will automatically change this domain's transfer authorization code after 15 days.

Now the registrar somehow turned into `Xinnet (新网)`!

*P.S. If the reply you get isn't the transfer code, and instead the registrar demands money, you should point out the logical commitment in their previous email ("send scanned copies of the following materials from the domain owner's email address to registrar@55hl.com. Once we receive and review your materials, we will send the domain transfer code to the domain owner's email address"), explain that you would never have sent your most sensitive personal information had there been extra strings attached, and CC ICANN again. Registrars have the right to charge a fee, but they don't have the right to go back on their word.*

Just like the domain name itself, the transfer code nonsensically had leading and trailing spaces. I clicked `transfer` on NameSilo, searched my domain, saw it was eligible for transfer, entered the auth code, and waited. I entered `'owner-invalid'`, and then began a brutal battle! Wrong password!!! People online said to replace spaces with plus signs (`+`), but how am I supposed to know how many spaces there are? And does replacing them with `+` even work? NameSilo doesn't accept spaces when submitting—it automatically `trim`s them—so I tried tons of combinations with `+`... all to no avail... Here's the NameSilo log:

    DATE                ACTION
    2015-10-07 21:31:32
    Retrieved imewx@qq.com as the Administrative Contact Email.

    2015-10-07 21:31:33
    We could not request to transfer mewx.org since the authorization code you provided is not correct. The authorization code you gave us was:
    owner-invalid
    Please retrieve the correct transfer authorization code from your current registrar, and then enter it in the Transfer Manager. Remember that the authorization code is case-sensitive and must be entered exactly as it was provided by your current registrar.
    Once this has been done, please click the link to Re-Send the Administrative Email.

    2015-10-07 21:45:24
    We could not request to transfer mewx.org since the authorization code you provided is not correct. The authorization code you gave us was:
    owner-invalid+
    Please retrieve the correct transfer authorization code from your current registrar, and then enter it in the Transfer Manager. Remember that the authorization code is case-sensitive and must be entered exactly as it was provided by your current registrar.
    Once this has been done, please click the link to Re-Send the Administrative Email.

    2015-10-07 22:00:24
    We could not request to transfer mewx.org since the authorization code you provided is not correct. The authorization code you gave us was:
    owner-invalid++
    Please retrieve the correct transfer authorization code from your current registrar, and then enter it in the Transfer Manager. Remember that the authorization code is case-sensitive and must be entered exactly as it was provided by your current registrar.
    Once this has been done, please click the link to Re-Send the Administrative Email.

    2015-10-07 22:15:46
    We could not request to transfer mewx.org since the authorization code you provided is not correct. The authorization code you gave us was:
    owner-invalid
    Please retrieve the correct transfer authorization code from your current registrar, and then enter it in the Transfer Manager. Remember that the authorization code is case-sensitive and must be entered exactly as it was provided by your current registrar.
    Once this has been done, please click the link to Re-Send the Administrative Email.

    2015-10-07 22:30:26
    We could not request to transfer mewx.org since the authorization code you provided is not correct. The authorization code you gave us was:
    +owner-invalid+++
    Please retrieve the correct transfer authorization code from your current registrar, and then enter it in the Transfer Manager. Remember that the authorization code is case-sensitive and must be entered exactly as it was provided by your current registrar.
    Once this has been done, please click the link to Re-Send the Administrative Email.

    2015-10-07 23:15:24
    We have emailed the current administrative contact to get their necessary approval to transfer the domain to your NameSilo account. The person who receives email at imewx@qq.com has until 2015-10-21 to approve the request or else it will be considered as being declined and the domain will not transfer.
    If imewx@qq.com is not an email address that is actively monitored, please change the administrative contact email address with the current registrar for this domain. Once the new email account is reflected in WHOIS, click the link to Re-Send the Administrative Email from within the Transfer Manager of your NameSilo account.

Helpless—just when I thought I could finally reclaim control of my domain! Turns out I still had to swallow my pride... and ask the registrar to issue me a different auth code:

    Dear Staff,

    Hello, thank you once again for your company's prompt response!
    I am xyz (xyz), the holder of the domain "mewx.org". No matter what I try, the domain transfer password "[ owner-invalid   ]" your company provided does not work—the system tells me the password is incorrect. Could your company please change the domain transfer password (without spaces or other special characters) and send it to me again?
    The passwords I have tried are: "owner-invalid", "owner-invalid+", "owner-invalid++", and "+owner-invalid+++". The target system does not support leading or trailing spaces.
    Thank you once again!

    2015/10/08
    xyz


    ---------- In English ----------

    Dear staff:

    Thank you for quick response again!
    I am xyz, the domain holder of "mewx.org". I've recieved the Auth-code from your previous email. But the Auth-code "[ owner-invalid   ]" cannot be verified. The system notifies me it's a wrong code!
    So I need you to change the Auth-code, which notcontain space and other special characters.
    The passwords I've tried are: “owner-invalid”、“owner-invalid+”、“owner-invalid++”、“+owner-invalid+++”, because the target system does not support leading spaces.
    Thanks once more!

    Best wishes
    xyz

I wrote that email in 5 minutes, so please don't mind the clunky wording. I was rushing to catch a train back to school, so I just tweaked my previous email and CC'd ICANN again. Playing nice really gets things done—they sent me a new code within half an hour:

    Hello:
           Reset password: 24528038-bb3

I was on the bus at the time and hurriedly submitted it to NameSilo, and verification went through right away. (Honestly I'm still pretty annoyed—they didn't even apologize in their reply... after causing me all that extra trouble!)

Don't celebrate too early though: NameSilo reminded me that the old registrar still has 5 days to cancel the transfer... So I'm not quite the master of my own domain just yet!

----

## About NameSilo

Now that this whole saga is basically wrapped up, let's talk about NameSilo.

ICANN originally allowed free privacy protection, then scrapped that policy in May this year, leaving my address and everything out on full display in WHOIS! That was super frustrating, so I searched online for registrars with privacy protection and found NameSilo. It seems to be the only overseas registrar still offering free privacy protection, and you can even customize the contact email for it~

*P.S. Domestically, pretty much only HiChina (acquired by Alibaba Cloud) comes with built-in domain privacy protection—and only for international TLDs. For domestic domains, CNNIC doesn't allow privacy protection and mandates real-name verification for everything, so you're out of luck =。=*

NameSilo actually has the cheapest renewal rates in the world, plus there are evergreen $1-off promo codes floating around online, and they even support Alipay!

Oh right, it also comes with built-in domain email forwarding! (Basically a custom domain email.)

----

## Transfer Complete — Time to Rant! 163ns, Jiangsu Bangning, and Xinnet Are Total Trash!!!

Finally took back ownership of my domain! 163ns (China Inter), Jiangsu Bangning, and Xinnet are trash! Trash! Trash!

All the WHOIS info up above is now privacy-protected, so I'll just do a force push to wipe out my personal info lol

After 11 days, I finally got my domain transferred out... The cost was handing over my personal info to Jiangsu Bangning, though at least they didn't charge me money. I checked their renewal price—it used to be 65 RMB, and now they hiked it to 70 RMB, whereas on NameSilo it only costs me 50 RMB! That saves me enough for two meals \_(:3」∠)\_

Then I received the complaint-closed email from ICANN:

    Dear xyz,

    Thank you for submitting a Transfer complaint concerning the domain name mewx.org. ICANN has reviewed and closed your complaint because:

    - According to the Whois records, the transfer of the domain name has been completed.


    ICANN considers this matter now closed.  If you require future assistance, please submit a new complaint to ICANN at http://www.icann.org/resources/compliance/complaints .

    Please do not reply to this email (replies to closed complaints are not monitored by ICANN staff).

    ICANN is requesting your feedback on this closed complaint. Please complete this optional survey at https://www.surveymonkey.com/s/8F2Z6DP .

    Sincerely,

    ICANN Contractual Compliance

The funniest part is that my domain still shows up in 163ns's dashboard, and I can even click into the management panel. So what happens if I try editing the info? `Auth info` failure lmao

Going through this transfer actually taught me how the whole thing works under the hood: a registrar's main job is holding onto your domain transfer code, and one of the key pieces between the registrar and ICANN's API is the `Auth-code` (what we call the transfer password). In fact, that same transfer password also serves as authentication when the registrar modifies domain info with ICANN.
