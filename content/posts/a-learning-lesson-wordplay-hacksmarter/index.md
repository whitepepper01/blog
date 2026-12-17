---
title: "A learning opportunity - Wordplay (HackSmarter)"
date: 2026-12-16T18:30:00-08:00
draft: false
tags: ["hacksmarter", "linux", "wordpress", "nfs", "writeup"]
categories: ["Writeups"]
cover:
  image: "wordplay-01.png"
  relative: true
  alt: "The Wired WordPress page on the Wordplay box"
ShowToc: true
TocOpen: false
---
Started off with `tmux new -s Wordplay`

Added our IP to `/etc/hosts`.

Performed a `rustscan` next.

```
Open 10.0.27.217:22
Open 10.0.27.217:80
Open 10.0.27.217:111
Open 10.0.27.217:2049
Open 10.0.27.217:34191
Open 10.0.27.217:37661
Open 10.0.27.217:40767
Open 10.0.27.217:43705
Open 10.0.27.217:44097
```

We see some interesting ports, I see `SSH`, `HTTP`, `NFS`, and possibly some RPC ports?

Here's a more in depth look into the ports from nmap.

```
22/tcp    open  ssh      syn-ack ttl 62 OpenSSH 10.2p1 Ubuntu 2ubuntu3.2 (Ubuntu Linux; protocol 2.0)                                       
80/tcp    open  http     syn-ack ttl 62 Apache httpd 2.4.66 ((Ubuntu))
| http-methods:
|_  Supported Methods: GET HEAD POST OPTIONS
|_http-title: The Wired
|_http-server-header: Apache/2.4.66 (Ubuntu)
|_http-generator: WordPress 6.9.4
111/tcp   open  rpcbind  syn-ack ttl 62 2-4 (RPC #100000)             
| rpcinfo:
|   program version    port/proto  service
|   100000  2,3,4        111/tcp   rpcbind
|   100000  2,3,4        111/udp   rpcbind
|   100000  3,4          111/tcp6  rpcbind
|   100000  3,4          111/udp6  rpcbind
|   100003  3,4         2049/tcp   nfs
|   100003  3,4         2049/tcp6  nfs
|   100005  1,2,3      40767/tcp   mountd
|   100005  1,2,3      41266/udp   mountd
|   100005  1,2,3      48600/udp6  mountd
|   100005  1,2,3      52043/tcp6  mountd
|   100021  1,3,4      33482/udp6  nlockmgr
|   100021  1,3,4      44097/tcp   nlockmgr
|   100021  1,3,4      45645/tcp6  nlockmgr
|   100021  1,3,4      46518/udp   nlockmgr
|   100024  1          34191/tcp   status
|   100024  1          53581/udp6  status
|   100024  1          55025/udp   status
|   100024  1          56461/tcp6  status
|   100227  3           2049/tcp   nfs_acl
|_  100227  3           2049/tcp6  nfs_acl
2049/tcp  open  nfs_acl  syn-ack ttl 62 3 (RPC #100227)               
34191/tcp open  status   syn-ack ttl 62 1 (RPC #100024)               
37661/tcp open  mountd   syn-ack ttl 62 1-3 (RPC #100005)             
40767/tcp open  mountd   syn-ack ttl 62 1-3 (RPC #100005)             
43705/tcp open  mountd   syn-ack ttl 62 1-3 (RPC #100005)             
44097/tcp open  nlockmgr syn-ack ttl 62 1-4 (RPC #100021)
```

Here's our landing page for the website.

![](wordplay-02.png)

We see web, let's see directories. We run `ffuf`.

```
ffuf -u "$URL/FUZZ" -w "$WORDLIST" -ac -o "$BASE/web/ffuf.json"
```

![](wordplay-03.png)

We see `WordPress` , so we will try a wordpress scan. But we also see something important, we have a host to add!

```
lklinux1.local
```

![](wordplay-04.png)

Anytime  I get a host like this, I like to run dirsearch again.

We ran it, checked out the admin page, but nothing special yet.

![](wordplay-05.png)

Checked `wp-content/uploads`, didn't find anything there.

I want to point my attention to the `NFS` ports and services, because we really haven't looked there yet.

I was able to find an NFS mount on the IP using..

```
showmount -e Wordplay
```

![](wordplay-06.png)

The HackTricks.wiki says to use Version 2 when mounting because it does not require authentication.

![](wordplay-07.png)

I guess Version 2 wasn't supported, so I tried to go up to 3.

Well, let's see what happened.

![](wordplay-08.png)

Looks like it worked regardless, we were able to see some pdf!

One was just a typical handbook, didn't see anything too crazy in here.

![](wordplay-09.png)


The Internal News I didn't see a lot either.

![](wordplay-10.png)

We did find some usernames potentially.

```
Taylor Phillips
Shir Rosenstein
Chanchal Sharma
```

Let's see if there is any data with these PDFs with `exiftool`.

![](wordplay-11.png)

Potential other username, `JBergin`?

I'm running out my own knowledge already here, I'm going to try and use a tool to analyze this share and see if there's anything.

https://github.com/hvs-consulting/nfs-security-tooling

I was running out of things to try so I tried to look through WordPress enumeration.

You can use `wpscan` to enumerate for users? I did not know that.

```
wpscan ... --enumerate u
```

Going to add that to my methodology. When I did my scan, I thought it would do that, but it doesn't.

This time when I ran it, I found..

![](wordplay-12.png)

And then I just tried `admin:[REDACTED]`, `john:[REDACTED]`, `john:[REDACTED]` ... and that worked! `john:[REDACTED]`.

![](wordplay-13.png)

The first thing I try to do when I got onto a WordPress site is to check for `themes`, `plpugins`, etc to see if I can edit them and create a reverse shell of some kind.

Couldn't find any themes, plugins, or tools. I don't think we are more than just a basic user.

I checked the dashboard and saw `WordPress 6.9.4` 

Looked up vulnerabilities for that version.

![](wordplay-14.png)

I saw a GitHub page for a `wp2shell` vulnerability! Listed below.

https://github.com/Icex0/wp2shell-poc

![](wordplay-15.png)

Possibly our verison too..

![](wordplay-16.png)

Couldn't get it to run, and ignore the fact that I had accidentally git cloned this into the repo of another tool's repo LOL.

And this is where I went to the official writeup. Shout out to Lain! [Writeup](https://github.com/raskolnikov90/OSCP-LK-Writeups/blob/main/Wordplay.pdf)

![](wordplay-17.png)

My plugin enumeration did not grab the plugin that was apparently vulnerable.

How I attempted to resolve my issue.

1) `wpscan --update` -> not successful.
2) Used an `API token` from wpscan.com -> not succesful.
3) Tried using hostname vs IP. -> not successful.

I wasn't able to get it with the methods I tried. I will have to do some more research on wpscan to see if maybe I needed to do something different.

For the rest of the writings here,  we are going to use Lain's write-up as a learning tool.

![](wordplay-18.png)

We created a shell in this folder, remember, we saw `/var/nfs/documents` earlier. That means if there is LFI, we can get there.

The vulnerable plugin was `post-slides`. 

https://wpscan.com/vulnerability/eb0424cc-e60c-44a5-aa24-cd1fe042b27a/

It was version 1.0.1. So this is going to require chaining exploits together.

We need to add a page as `John`.

![](wordplay-19.png)

Find `Shortcode` and post the vulnerability.

![](wordplay-20.png)

We have to check the text a bit.

```

../../../../../../../../../../../../../../../var/nfs/documents/[nameofshell]
```

Don't add .php, apparently it's part of the vulnerability.

When you press enter, it's going to execute that plugin.

![](wordplay-21.png)


From there, a shell should pop on your listener!

I was running typical commands for Linux privesc.

`id`, `groups`, `sudo- l` .

Looked for binaries and capabilities and finally saw something interesting.

![](wordplay-22.png)

These two I don't normally see.

![](wordplay-23.png)

I tried /etc/shadow and it worked!

Can we crack the hash?

Nope.

Maybe we try to get `Martin` we saw them in the /home folder.

They probably have .ssh.

We can try to use nxc's `nfs` module to see if we can view the folder, since we don't have permissions on the `www-data` account. I just learned about this module recently.

![](wordplay-24.png)

So Martin has an .ssh key.

You can use the `--get-file` flag to grab via nxc nfs.

![](wordplay-25.png)

Basic enumeration on `martin` and ..

![](wordplay-26.png)

How do we use this?

Let's see...

![](wordplay-27.png)

That didn't work.

![](wordplay-28.png)

Let's check the documentation.

I tried switching to user root and no luck.

Never fails to check `gtfobins`

![](wordplay-29.png)

Guess we can spawn a shell this way?

![](wordplay-30.png)

That didn't work hm..

I tried the same with `nc` in the shell command area.

![](wordplay-31.png)

Just kept failing and have no idea why.

Tried python, no go. `Busybox` worked though!

![](wordplay-32.png)

![](wordplay-33.png)

GG <3.

Needed so much help!

## Lessons learned

1) Try different reverse shells outwards -> nc vs busybox vs python ... etc etc.
2) Make sure tools are up to date each time you use them! You can miss something. Like how I missed the vulnerable wordpress plugin.
3) Just try different stuff in general. Don't follow too hard on a playbook.
4) Figure out why busybox worked and nc didn't.