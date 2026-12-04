---
title: "Hunter (HackSmarter)"
date: 2026-12-04T13:20:00-08:00
draft: false
tags: ["hacksmarter", "web", "osint", "username-enumeration", "caido", "oscp", "writeup"]
categories: ["Writeups"]
cover:
  image: "cover.png"
  relative: true
  alt: "Hack Smarter Hunter objective"
ShowToc: true
TocOpen: false
summary: "A HackSmarter web box writeup. Objective: identify which of the OSINT usernames is valid on a client's external login portal."
---

![hunter-01.png](hunter-01.png)

Our objective: `You are an operator for the Hack Smarter Red Team, currently conducting a black-box assessment on a client's external login portal. As part of the initial reconaissance phase, our OSINT anaylsts have compiled a list of potential usernames. You need to identify which one is a valid username for the web application.`


First thing we did, we set up our `/etc/hosts` file with our hostname and IP to match.

![hunter-02.png](hunter-02.png)

We grabbed our initial usernames file and created a `users.txt`, which holds all the usernames given to us from the initial start of our assessment.

![hunter-03.png](hunter-03.png)

## Port Scan

```
Open 10.1.161.45:22                                
Open 10.1.161.45:80 
```

```
# Nmap 7.99 scan initiated Fri Dec  4 15:16:04 2026 as: /usr/lib/nmap/nmap --privileged -vvv -p 22,80 -4 -A -oA hunter_port_scan 10.1.161.45
Nmap scan report for Hunter (10.1.161.45)
Host is up, received reset ttl 62 (0.082s latency).
Scanned at 2026-12-04 15:16:05 EST for 16s

PORT   STATE SERVICE REASON         VERSION
22/tcp open  ssh     syn-ack ttl 62 OpenSSH 8.9p1 Ubuntu 3ubuntu0.13 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   256 41:1e:e9:68:50:9b:95:de:48:2a:42:f2:4b:62:43:06 (ECDSA)
| ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBLp9LmxR4lkvRLHwY3WMnEZ3AzGUY44Ir9QxF9EPmr0xt/St4yX7RzxiEChW+W1itPiY8vfpReA3M62do7y+Uno=
|   256 f1:8f:00:08:64:cb:ee:37:79:c4:81:2d:e3:fa:d2:4b (ED25519)
|_ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIO59FhimhHS9kvyflUz5FK5G/xLKECJFunTA8S6VxO/c
80/tcp open  http    syn-ack ttl 62 Werkzeug httpd 3.1.4 (Python 3.10.12)
|_http-title: HackSmarter Portal - Login
|_http-server-header: Werkzeug/3.1.4 Python/3.10.12
| http-methods: 
|_  Supported Methods: OPTIONS GET HEAD

```

Looks like only two ports are open right now. `22` and `80`. 

Our scope wants us to work on the web page, so let's look at that!

## Port 80

We confirmed out hostname resolves to an IP that shows our client's page!

![hunter-04.png](hunter-04.png)

Typically, I like to use an `admin` or `root` to test the page response for a possible known username. If the page responds with a generic error, it might be a little bit harder to gauge whether or not this is a valid user.

![hunter-05.png](hunter-05.png)

And we actually get no worded response on the page, interesting!

![hunter-06.png](hunter-06.png)

It goes back to default.

![hunter-07.png](hunter-07.png)

It's time to check and see iif `Forgot Password` has a more detailed response that the front-facing web page can show us.


![hunter-08.png](hunter-08.png)

It looks like we don't need to know the e-mail of the user, just the username!

![hunter-09.png](hunter-09.png)

Again we don't get a lot of information out of that response, it does not validate our account.

We decide to dive a little further into our requests and responses. We load up `Caido` and get to work.

![hunter-10.png](hunter-10.png)

It looks like a typical log in POST request. 

We send our response over to `Replay` and we check the response!

![hunter-11.png](hunter-11.png)

We got a `200` page which means the request went through, but we did not get redirected or see any new information on our page.

It's a good idea to check the response of our `Forgot Password` as well!

![hunter-12.png](hunter-12.png)

The response is also a `200` but, we still see the same thing we saw when we enumerated manually.

Since we don't get a lot of information already, we should try and check and see what happens when do a spray with our usernames on the webpage login, as well as the forgot password if need be.

We can check things like `response times` , `Content-Length`, and any other `HTTP response codes`.

Let's start with the login web page.

We have a list of users. Let's try an `Automate` attack, where we spray our usernames against the login to get some information!

![hunter-13.png](hunter-13.png)

We added a `payload position` to the username request.



![hunter-14.png](hunter-14.png)


We then used a `Simple list` and uploaded our `users.txt` from the start of our engagement.


We ran our payload and...

All statuses were `200`. All `lengths` were the same.

It looks like two users had a longer time in the `Round-Trip` section of our payload, but nothing alarming. It wasn't significant enough to warrant anything, in my opinion.

![hunter-15.png](hunter-15.png)


Let's try it on our `Forgot Password` page as well.

We do almost the same exact thing.

![hunter-16.png](hunter-16.png)

![hunter-17.png](hunter-17.png)

Bingo! The user Joey has a significantly longer round-trip time. It's likely that the e-mail was "sent out" and actually took the server longer to do so!

In my assessment, this is a significant enough finding to conclude this as a valid username, and it worked!

GG <3

