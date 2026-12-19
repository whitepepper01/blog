---
title: "A learning opportunity - Kiosk (HackSmarter)"
date: 2026-12-18T16:08:00-08:00
draft: false
tags: ["hacksmarter", "windows", "linux", "web", "kiosk", "writeup"]
categories: ["Writeups"]
cover:
  image: "kiosk-01.png"
  relative: true
  alt: "Kiosk box overview"
ShowToc: true
TocOpen: false
---
Box: **Kiosk**

Author: **Ryan Yager**

Difficulty: **Medium**

Objective:

```
DarkHaven is deploying a new Virtual Desktop Infrastructure (VDI) to harden their corporate network. You have been engaged to assess the security of their VDI portal and underlying architecture. Your primary objective is to identify vulnerabilities that could allow an authenticated user to escape the virtualized environment and escalate privileges.
```

Given credentials:

```
vdiuser
VDI@DH2024!
```

Add our IP.

```
sudo nano /etc/hosts
```

Port scan time!

```
rustscan -a Kiosk -- -A
```

```
Open 10.1.13.17:80
Open 10.1.13.17:445
Open 10.1.13.17:3389
Open 10.1.13.17:5985
Open 10.1.13.17:8443
```

Checking the HTTP Page.

![](kiosk-02.png)

Checking SMB, looks like we can't read from remote.

```
nxc smb -u '' -p '' --shares
```

![](kiosk-03.png)

```
nxc smb Kiosk -u 'anonymous' -p '' --shares
```

![](kiosk-04.png)

Maybe we can still read but we get a logon failure.

Wanted to check the credentials we were given to see if they work against SMB.

![](kiosk-05.png)

No go.

Decided to do a check on the directories on the web page.

```
ffuf -u "http://Kiosk" -H "Host: Kiosk/FUZZ" -w /usr/share/seclists/Discovery/Web-Content/common.txt -ac
```

![](kiosk-06.png)

Decided to run a dirsearch as well. No luck.

```
dirsearch -u http://Kiosk -r
```

I was attempting to connect to the "8443" port, on firefox, but no luck. 

I have a feeling this is the `VDI` port.

![](kiosk-07.png)

I have not connected to a VDI on Linux before.

Nvm, I tried connecting with `Remmina` and we were able to get the VDI.

![](kiosk-08.png)

Noted that the URL says:

```
file:///C:/DarkhavenVDI/workspace.hta
```

I saw this `Open Network Document` and we can't open local files it seems.

![](kiosk-09.png)

I want to see if we can use NTLM theft to upload something. 

Wonder if we can reach a share like that.

![](kiosk-10.png)

Didn't think about it, but that's just the same user lol. But we can reach that which is nice.

Nvm I just can't type properly.

![](kiosk-11.png)

Our user can read SMB shares.

I decided to try a `rid-brute` to get a list of users.

![](kiosk-12.png)

And we got some!

I googled this command so we can get a users.txt from this command.

```
nxc smb <TARGET_IP> -u '<USERNAME>' -p '<PASSWORD>' --rid-brute | grep "SidTypeUser" | awk -F'\\' '{print $2}' | awk '{print $1}' > users.txt
```

I doubt we get anything from spraying this password, which seems to be unique to this account, but it might be worth a shot.

```
nxc smb Kiosk -u users.txt -p 'VDI@DH2024!' --continue-on-success
```

![](kiosk-13.png)

Figures. Since `svcuser` and `kioskuser` have the same naming convention, maybe they have the same password convetion?

`SQL@DH2024!` or `KIOSK@DH2024!`?

We created a password file with those two passwords.

![](kiosk-14.png)

Nothing there as well.

![](kiosk-15.png)

I typed in the IP SMB Share and this window popped up.

I tried to see if the UAC for this account was in place and yes it was.

![](kiosk-16.png)

Tried to open up some random privileged folder.

Maybe I want to get on a shell on this account since I don't think I have access to WinRM?

I randomly went to the `C:\DarkHaven\DarkHavenKiosk\Kiosk`

And opened this page.

![](kiosk-17.png)

This Kiosk program let's me see local files at least if I need to.

![](kiosk-18.png)

I randomly started clicking around and noticed our user at least has Read/Write to this folder.

![](kiosk-19.png)

I tried running powershell but I can't escape the folder here. I'm trying to figure out a way to get out of this mode.

![](kiosk-20.png)

What if I sent `Ctrl + Alt + Delete` and got task manager up to close this somehow?

![](kiosk-21.png)

Not much we can do there. 

![](kiosk-22.png)

I thought maybe this is running on a task because it opens every time I try to login.

I kept going through files and randomly found this robots.

![](kiosk-23.png)

Might be userful later.

Found a login portal thing as well.

![](kiosk-24.png)

Oh nice I was able to run a cmd shell at least. 

I went to the File Explorer bar and typed this. 

![](kiosk-25.png)

Searching around we found our first flag.

![](kiosk-26.png)

Searching around in `KioskData` we found a very helpful configuration file.

![](kiosk-27.png)

I tried to open up Internet Explorer to see if I can access some of these new ports and found the taskbar, lol. And the internet? Possibly.

![](kiosk-28.png)

We may need to pivot in here, but I am going to wait.

I was running out of things to try and it looks like it `ConsoleHost_History` there is something..

![](kiosk-29.png)

Can we write to this?

Tried the same thing, no luck.

![](kiosk-30.png)

Tried spinning up PowerUp to see if we can see anything.

![](kiosk-31.png)

Windows Defender seems to be on.

After fiddling around awhile, I tried to check and see if these ports were closed from our Kiosk configuration file.

![](kiosk-32.png)

Nvm, I think they are always coming up filtered.


And it's five hours in and I have nothing to show. I decided it is time for a write-up.

I ended up looking at Masum's [writeup](https://medium.com/@masum1419/kiosk-medium-hack-smarter-5371a45a6951?postPublishedType=initial). Thank you.

I scrolled until I saw winPEAS, which I didn't try because I assumed Windows Defender would catch it, since it caught the PowerView.

I decided to go back to my Sliver and start a shell since it's more stable.

![](kiosk-33.png)

Like I assumed, I think we need some obfuscated version of winPEAS.

![](kiosk-34.png)

Obfuscated winPEAS didn't work either.

I looked around and went to the write-up from [0xb0b](https://0xb0b.gitbook.io/writeups/hack-smarter-labs/2026/kiosk) (like always, really good writeups.)

Ctrl + D to go back on Sliver.

I tried `sharup` from the write-up and it didn't work.

But I tried `sharpup audit` and it did!

![](kiosk-35.png)

Now we see this Install file.

And we see a base64 value for a password for the next  user.

![](kiosk-36.png)

And we base-64 decode it.

![](kiosk-37.png)

We have a password.

![](kiosk-38.png)

Confirmed to work.

This one we can escape with `Browse Local Files`.

![](kiosk-39.png)

We  open the command prompt and find the flag in the user's desktop.

![](kiosk-40.png)

I liked to type `taskmgr` to get rid of the kiosk thing in the background.

![](kiosk-41.png)

We are finally able to see C:\Program Files\Darkhaven Kiosk Services.

I noticed that there is a monitor.exe process from our earlier `sharup` has some spaces in the characters, so we might be able to input an `.exe`.

![](kiosk-42.png)

Can we query this service as our user?

![](kiosk-43.png)

I guess you can check it with `sc.exe qc DH_KioskMonitor`

So this is owned by dh_admin!

![](kiosk-44.png)

I checked to see if we could stop it and we can!

So let's input our `.exe` to take this over.

We use..

```
git clone https://github.com/izenynn/c-reverse-shell.git
```

The shell from [izenynn](https://github.com/izenynn/c-reverse-shell)! Thanks! 

![](kiosk-45.png)

Change our IP and Port.

![](kiosk-46.png)

We made our DH.exe because we are going to input it in the directory up.

When I tried to input my payload, I got an Anti-virus issue and I had to reset the box.

Going to try and generate an exe that I can use with `Sliver`.


![](kiosk-47.png)

Sent it over on a Python Server.

![](kiosk-48.png)

Got a session!

![](kiosk-49.png)

We are now `dh_admin`.

![](kiosk-50.png)

Flag 3 found!

![](kiosk-51.png)

Right off the bat we see SeImpersonate.

I tried to download `EfsPotato` and compile but csc wasn't a recognized command, and I couldn't get into the .NET framework folder.

![](kiosk-52.png)

By the time I go to run it, Defender threw it away.

![](kiosk-53.png)

I found a way to do it with sliver but it kept dying. Maybe I try to go back to the SigmaPotato version?

Omg it worked.

![](kiosk-54.png)

I still couldn't read the flag. I'm going to have to change the Administrator password.

*![](kiosk-55.png)

![](kiosk-56.png)

There we go. GG.

