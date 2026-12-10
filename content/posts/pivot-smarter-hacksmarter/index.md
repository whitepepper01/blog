---
title: "Pivot Smarter (HackSmarter)"
date: 2026-12-09T16:49:00-08:00
draft: false
tags: ["hacksmarter", "pivoting", "windows", "web", "sliver", "port-forwarding", "oscp", "writeup"]
categories: ["Writeups"]
cover:
  image: "cover.png"
  relative: true
  alt: "Sliver banner in green ASCII"
ShowToc: true
TocOpen: false
summary: "A HackSmarter pivoting box. We have creds for a web server but can't reach port 80 from our attack machine, so we use the Windows Server as a pivot point with Sliver to get to the web login."
---

Today's box will be about `Pivoting`, hence the name!

Our objective:
```
You're a penetration tester on the Hack Smarter Red Team. During the engagement, you have discovered credentials for a web server but your attack machine does NOT have direct access to port 80 on the web server.

Your goal:

1. Connect to the Windows Server.
2. Use the Windows Server as a pivot point to access the web server.
3. Discover the login for the web server.
4. Log in to demonstrate impact (and retrieve the flag).
```

## Adding to our /etc/hosts

Added two servers to our `/etc/hosts` 

`ws.lab` and `web.lab`

![pivot-02-hosts.png](pivot-02-hosts.png)

Scary static...

We were given starting credentials for both. 


## Windows Server Starting Credentials

```
j.smith
HackSmarter123
```


## Web Server Starting Credentials

```
t.ramsbey
HackSmarter123321123
```

## Our scanning for Windows

```
135/tcp   open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
139/tcp   open  netbios-ssn   syn-ack ttl 126 Microsoft Windows netbios-ssn
445/tcp   open  microsoft-ds? syn-ack ttl 126
3389/tcp  open  ms-wbt-server syn-ack ttl 126 Microsoft Terminal Services
| ssl-cert: Subject: commonName=EC2AMAZ-IIE0STR
| Issuer: commonName=EC2AMAZ-IIE0STR
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-12-08T07:58:09
| Not valid after:  2027-06-09T07:58:09
| MD5:     e6db 727f 6e23 0891 7c93 c67b dacf dbef
| SHA-1:   973a a968 53b9 7b6a 7475 81bf 40cf e915 c5c7 7ef7
| SHA-256: 817a d03c 7e0c f659 f46c 6dd2 a9bc 246b 0a75 a176 70eb 5566 3ec3 24ec 89e2 4f81
| rdp-ntlm-info: 
|   Target_Name: EC2AMAZ-IIE0STR
|   NetBIOS_Domain_Name: EC2AMAZ-IIE0STR
|   NetBIOS_Computer_Name: EC2AMAZ-IIE0STR
|   DNS_Domain_Name: EC2AMAZ-IIE0STR
|   DNS_Computer_Name: EC2AMAZ-IIE0STR
|   Product_Version: 10.0.20348
|_  System_Time: 2026-12-09T08:01:26+00:00
|_ssl-date: 2026-12-09T08:01:34+00:00; 0s from scanner time.
5985/tcp  open  http          syn-ack ttl 126 Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
|_http-server-header: Microsoft-HTTPAPI/2.0
|_http-title: Not Found
47001/tcp open  http          syn-ack ttl 126 Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
|_http-title: Not Found
|_http-server-header: Microsoft-HTTPAPI/2.0
49664/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49665/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49666/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49667/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49668/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49669/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49670/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49672/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
```

We see some typical Windows services, `RPC` `WINRM` `SMB` `RDP` but no `Domain` information, most likely a standalone Windows machine.

Since our objective tells us to start on  Windows, we will do a scan later for our web server!

So, let's check out what our user can do - share wise!

Before I did anything, I named three variables so I don't have to remember them for later.

```
export STARTER=j.smith           
export S_PASSWORD=HackSmarter123
export TARGET=10.1.239.199
```

Now let's run our `nxc` command to enumerate some shares!

```
nxc smb $TARGET -u $STARTER -p $S_PASSWORD --shares
```

![pivot-03-smb-shares.png](pivot-03-smb-shares.png)

Doesn't look like much. We can read IPC, but nothing really of value here at the moment.

Let's check for `RDP` and `WinRM`.

We tried `remmina`, an RDP tool first.

![pivot-04-rdp-fail.png](pivot-04-rdp-fail.png)

No luck!

## Access as the j.smith user

We are able to get access as the `j.smith` user for `WinRM`, sweet.

Decided to run a `whoami /all` immediately, nothing crazy. Regular built-in privileges.

![pivot-05-whoami-all.png](pivot-05-whoami-all.png)


Since our objective is to use the `Windows Server` to access the `Web Server`, it's a good idea to start that now.

I am under the assumption our windows host must be configured in some fashion to where it can reach the host through some firewall or access rules!

Let's use `Sliver`. This is great practice for C2 frameworks!

## Using Sliver

![pivot-01-sliver.png](pivot-01-sliver.png)

Before this we started it with ...
```
sudo systemctl start sliver
```

Then we are generating our `implant`, which is basically our way of communicating to the target machine. We will send commands through to this implant, we don't necessarily need to interact with it in the way we typically do in a CTF!

![pivot-06-generate-implant.png](pivot-06-generate-implant.png)

Perfect. Let's start our listener.

![pivot-07-mtls-listener.png](pivot-07-mtls-listener.png)

We used the `Invoke-WebRequest` alias to grab the file from a python server we set up in another terminal with our `.exe` that we made.

![pivot-08-python-server.png](pivot-08-python-server.png)

Looks like it worked! We got a `200` from the web server.

We ran our `.exe` file that we downloaded and.. 

![pivot-09-session.png](pivot-09-session.png)

Looks like we got a session! Let's check with `sessions`.

![pivot-10-sessions.png](pivot-10-sessions.png)

Perfect!

![pivot-11-test-netconnection.png](pivot-11-test-netconnection.png)

I also wanted to check if we can reach our host on the port using `Test-NetConnection` with the port that web server is supposed to be on, as well as the IP!

```
Test-NetConnection 10.1.110.183 -Port 80
```

Great!

Now we used a port forwarding command from the `BishopFox` [GitHub](https://github.com/BishopFox/sliver/wiki/Port-Forwarding/a53e8832380604c63488b9556a5b52d28d15dc47)!

![pivot-12-portfwd-wiki.png](pivot-12-portfwd-wiki.png)

So we want to see the IP and the port that we cannot access via our own machine. Let's add that IP and port, and see if we can reach it!

```
portfwd add --remote 10.1.110.183:80
```

## Accessing the web server

![pivot-13-portfwd.png](pivot-13-portfwd.png)

![pivot-14-apache-default.png](pivot-14-apache-default.png)

Nice! We can reach it on our `127.0.0.1:8080` local port!

Let's run a directory search, since we really don't see much!

We are looking for a `login` page.

![pivot-15-dirsearch.png](pivot-15-dirsearch.png)

This looks juicy!

![pivot-16-login.png](pivot-16-login.png)

We used our credentials that we were given and ...

![pivot-17-flag.png](pivot-17-flag.png)

We got our flag! 

GG <3.
