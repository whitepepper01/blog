---
title: "A learning opportunity - Embedded (HackSmarter)"
date: 2026-12-13T20:50:00-08:00
draft: false
tags: ["hacksmarter", "web", "xss", "mfa", "api", "linux", "writeup"]
categories: ["Writeups"]
cover:
  image: "cover.png"
  relative: true
  alt: "Two-Factor Authentication page on the Embedded box"
ShowToc: true
TocOpen: false
summary: "A Medium HackSmarter box from Tyler Ramsbey."
---

This is a box from `Tyler Ramsbey`, named `Embedded` with a rating of `Medium`.

We started our box, VPN'd in.

`sudo nano /etc/hosts`

Add our IP.

![](embedded-01.png)

We have some open ports.

```
Open 10.0.22.213:22
Open 10.0.22.213:2222
Open 10.0.22.213:8080
```

We get our starting homepage. We have some initial credentials from our objective and our scope.

```
brian:HackSmarter123!
```

We also have some usernames in a `usernames.txt` file and one password to use for maybe one user!

```
cJ2yxWMs3XEHbO
```

![](embedded-02.png)

Here's our initial page once we logged in as brian.

![](embedded-03.png)

I decided to change my name to admin for fun.

![](embedded-04.png)

We checked `Wappalyzer` to see what it thinks is running on the page.

`Gunicorn`

![](embedded-05.png)

Keep in mind `Python` is running on the server.

![](embedded-06.png)

I wanted to check and see if `XSS` (Cross-site scripting) was possible. I sent a message I could open myself. And it was!

![](embedded-07.png)

We are also potentially able to view messages from other people. We can change the `messages` parameter and view messages, so far only our own.

![](embedded-08.png)

We also have some files and folders "viewable" but don't seem to open.

![](embedded-09.png)

I tried to intercept the `update profile` request and see what we have.

![](embedded-10.png)

So far just `username` and a session cookie. Interesting.

Not a whole lot to see, yet. Let's use our usernames and our password that we potentially found out.


![](embedded-11.png)

We try a payload test against the `/login`.

![](embedded-12.png)

`Matrix` attack it is.

![](embedded-13.png)

Welp. Too many requests! Rate-limited.

![](embedded-14.png)

No password based authentication here. Darn.

I have one more trick up my sleeve..

![](embedded-15.png)


Let's check, there is no rate-limiter here.

Maybe we can see some different output for a username that may already exist?
## Access as tommy?

![](embedded-16.png)

`tommy` seems to be an account that works! 

We use our password that our team was able to find from our initial engagement.

```
cJ2yxWMs3XEHbO
```

And it worked!

![](embedded-17.png)

Darn..

Is there a way to disable this?

And this is where I got stuck..

## The sticking point

Thankfully, members of the Hack Smarter community have some very nice write-ups.

I used Husky's write-up! Check it out [here](https://peat-lobster-bbe.notion.site/Embedded-Hack-Smarter-Labs-Writeup-ec8355cf1d108225a463812aecee9cf5)

Apparently you can send a payload to the API under `/api/mfa/disable`.

Neat!

![](embedded-18.png)

I don't completely understand this yet, but apparently adding `credentials` in our post request allows us to authenticate?


The user: `Tommy` can have their credentials kept with a specific payload. We can finally disable the MFA.

Here's an image of the page where you could possibly enumerate this.
![](embedded-19.png)


Here's our homepage for `tommy`.

![](embedded-20.png)

In this directory, which was under the `Generate Report` section in the dashboard, we find this page.

![](embedded-21.png)

If you click this button here, you can actually go into a mode where you can see the text (top left).

![](embedded-22.png)

This is the payload I tried to see tommy's ssh key, which I assumed was available due to ssh being on the box

```
<img src="file:///home/tommy/.ssh/id_rsa">
```

When I tried to include an image source with a file, all I got was image error.

![](embedded-23.png)

I ended up going to `Caido` and looking at the request itself, and you can actually base64 decode the image!

![](embedded-24.png)

We sent a request to see if tommy had an `.ssh` key, because we saw in our initial port scan that 22 was open.

I learned about this through the community write-up from [nguyenthanhvu240](https://github.com/nguyenthanhvu240/ctf-writeups/blob/main/Hacksmarter/embedd/image-3.png). Thank you!

We get our `SSH` key. We made a file called `id_rsa`. We edited with `chmod 600`. 

We tried `port 2222`.

```
ssh -i id_rsa tommy@Embedded -p 2222
```

![](embedded-25.png)

And the flag is located in the directory!

GG <3. 

## Some tips to take into other boxes

1. **Enumerate with a better wordlist** - maybe we could changed exploits together if we saw the two endpoints.
2. **Learn a bit more about crafting your own requests for things like APIs**.  - I don't think I could have came up with that request on my own. We can come back to this request. 
3. If you have a rendering issue, check request in **Caido** or **Burp**.