---
title: "MartiniAD (HackSmarter)"
date: 2026-12-01T00:00:00-08:00
draft: false
tags: ["hacksmarter", "active-directory", "windows", "smb", "ldap", "kerberoasting", "winrm", "oscp", "writeup"]
categories: ["Writeups"]
cover:
  image: "cover.jpg"
  relative: true
  alt: "Hack Smarter MartiniAD objective"
ShowToc: true
TocOpen: false
summary: "An adult beverage company \"Martini Bars\" recently had a corporate breach and the compliance and risk team dictates they perform a penetration test at one of their branch offices. The Hack Smarter team has been authorized to perform an internal black box pentest."
---

Today we have a lab from HackSmarter from `Ross Keddy`.

No provided credentials.

We added our IP to our `/etc/hosts` and to our `target` environment variable so we can use the `$target` to specify an IP instead of typing it out each time.

It's good practice to ping our in-scope hosts before we try any port scans or any enumeration.

![ping](martiniad-01-ping.png)

Confirmed we can see our target, awesome.

We do a `rustscan` for our port scanning.

```
rustscan -a MartiniAD -- -A
```

```
Open 10.0.25.50:53
Open 10.0.25.50:88
Open 10.0.25.50:135
Open 10.0.25.50:139
Open 10.0.25.50:389
Open 10.0.25.50:445
Open 10.0.25.50:464
Open 10.0.25.50:593
Open 10.0.25.50:636
Open 10.0.25.50:3268
Open 10.0.25.50:3269
Open 10.0.25.50:3389
Open 10.0.25.50:5985
Open 10.0.25.50:9389
```

We see some very promising ports of a `DC`, `Kerberos`, `LDAP`, `SMB`, `RPC`, `WINRM`, `RDP`, etc.

We see a DC01 hostname, a Domain, and some more information.

![rustscan](martiniad-02-rustscan.png)

Let's add these to our `/etc/hosts`.

![hosts](martiniad-03-hosts.png)

First thing I like to check for in AD environments is to see if we can find an SMB share with guest or anonymous access. Since we don't have any credentials, there isn't a ton we can do in an AD environment.

![smb guest](martiniad-04-smb-guest.png)

It looks like we have `Read/Write` access to notes, and `Read` for `IPC$`.

Notes seems interesting, let's check it out!

We use `smbclient` to read our share!

```
smbclient //$target/'notes' -U 'guest'
```

![notes share](martiniad-05-notes-share.png)

Nice we found some creds!

```
mprice:REDACTED
```

Let's recheck our shares with `SMB`!

![smb mprice](martiniad-06-smb-mprice.png)

Nothing too crazy. We do have `NETLOGON` and `SYSVOL` if we get stuck some time.

Let's see if we can see some users with `LDAP`.

![ldap users](martiniad-07-ldap-users.png)

We have a few users!

```
mprice
Guest
krbtgt
athena.t0
ATHENA_SVC
```

Looks like we might need to do some lateral movement.

Let's try to collect with BloodHound with `nxc`.

![bloodhound nxc](martiniad-08-bloodhound-nxc.png)

Looks like it may not be possible with this tool. Let's try `bloodhound-python`!

![bloodhound python](martiniad-09-bloodhound-python.png)

No-go again.

I'm thinking of trying `kerberoasting` next, I'm not sure if it works because of the LDAP signing, but it's worth a try.

Here's a description from the netexec wiki.

![kerberoasting wiki](martiniad-10-kerberoasting-wiki.png)

```
nxc ldap 10.0.25.50 'mprice' -p 'REDACTED' --kerberoasting kerb.txt
```

![kerberoasting](martiniad-11-kerberoasting.png)

Nice we got a TGS for `ATHENA_SVC`. Huge!

The first thing I like to try when finding a kerberoasting hash is to try and crack it.

We can use `hashcat` to try this.. and we can search examples on the wiki to find which hashcat mode to use. Let's try a big wordlist like `rockyou.txt`.

![hashcat mode](martiniad-12-hashcat-mode.png)

Let's try `-m 13100`.

```
hashcat -m 13100 kerb.txt /usr/share/wordlists/rockyou.txt
```

![hashcat crack](martiniad-13-hashcat-crack.png)

Nice! It worked! We got some credentials.

```
ATHENA_SVC:REDACTED
```

Let's check our credentials against the DC to make sure they work.

![athena creds](martiniad-14-athena-creds.png)

We can see here in our rectangle that our credentials worked!

Since we have `WIN-RM` and `RDP` , we can try looking into those as well.

Perfect! It worked.

![evil-winrm](martiniad-15-evil-winrm.png)

The first thing we should probably check is the users home directories, our privileges, groups, and anything about the host.

![home tree](martiniad-16-home-tree.png)

Nothing is sticking out here initially.

![whoami groups](martiniad-17-whoami-groups.png)

Our user is a part of some basic groups, and we can confirm the WIN-RM and RDP access with the groups as well.

I prefer RDP I think I may switch over to that.

![rdp login](martiniad-18-rdp-login.png)

Actually it looks like we don't have the permission, never mind.

But this Privilege marked seems non-default. `SeMachineAccountPrivilege`? We can check that out soon.

Let's try to read powershell history as well, it's a low hanging fruit sometimes users will leave credentials in their history.

I like to use this command to view powershell history

```
powershell -c type $env:APPDATA\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt
```

![powershell history](martiniad-19-ps-history.png)

And look at that! There are some credentials for the user `Administrator`!

Let's try it out.

`Administrator:REDACTED`

![admin winrm](martiniad-20-admin-winrm.png)

And it worked! But our HackSmarter lab has a question that isn't related to this account specifically.

![lab question](martiniad-21-lab-question.png)

Let's use some post exploitation to figure this out..

We know from our Active Directory knowledge that `NTDS` can hold hashes for accounts, especially the `KRBTGT` hash.

There's a tool with `nxc` we can use to dump that NTDS.dit (that's the name of the database file).  This is done over `SMB`.

The command looks something like this.

```
nxc smb $target -u 'user' -p 'password' --ntds
```

![ntds dump](martiniad-22-ntds-dump.png)

And now we have our hashes!

GG <3.
