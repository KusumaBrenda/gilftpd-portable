<h1 align="center">Gilftpd Portable - Lightweight FTP Server on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-ffa500?style=flat&labelColor=24292e" alt="Release v1.0"></p>

<p align="center"><i>Gilftpd Portable - portable FTP server, passive mode, virtual directories, user accounts</i></p>

<p align="center"><img src="./assets/cover.png" alt="Gilftpd Portable on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Setup on Windows 10/11</h2>

<p align="center">
  <a href="https://kusumabrenda.github.io/gilftpd-portable/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A workshop IT coordinator at a small print shop has run Gilftpd Portable for about four years, using it to hand off large artwork files between the prepress machines and client upload folders.

## Opening question

> Q: What does a normal day with Gilftpd Portable look like for you?

Most mornings it is already running from a USB stick on the prepress PC. I check the account list, confirm the two client drop folders are mapped, and that is it. The passive mode settings stay as I left them, so transfers from outside the shop just work without me touching the router.

## On the workflow

> Q: How do you start a new job in Gilftpd Portable?

I duplicate the base config folder, rename it for the job, and edit the user accounts so the client gets a single login with write access to one folder only. The virtual directory mapping is the part I lean on, because the client sees one tidy tree while the files actually land on whichever drive I pointed them at.
​
> Q: What happens in the middle of a busy session?

I keep the connection log open on the second monitor and watch for stalled uploads. If a client keeps dropping, I nudge the passive port range in the server options and restart the instance. The log tells me fast whether it is a timeout or a permissions mistake on my side.
​
> Q: How do you wrap up and deliver?

When the uploads are in, I shut off the client account rather than deleting it, so the audit trail stays intact. Then I copy the received files across to the archive share. The session log gets saved next to the job folder, which has saved me twice when someone asked who sent what and when.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Passive mode | worth setting up before you need it |
| Virtual folders | worth learning early |
| Anonymous logins | best left off entirely |
| Port ranges | keep them narrow |
| Config files | back them up before editing |

## Closing question

> Q: What would you tell someone starting with Gilftpd Portable today?

Set a tight passive port range in the server options on day one and write it down. Everything else can be adjusted later, but a wide open range is the thing that makes firewall troubleshooting miserable, and you will be the one debugging it at the worst possible moment.

## Notes
​
Gilftpd Portable is an independent FTP server tool for Windows. Windows is a trademark of Microsoft Corporation. File transfer behavior depends on network configuration, and the settings described here reflect one user's experience.

<!-- m:dba42ac133 -->

