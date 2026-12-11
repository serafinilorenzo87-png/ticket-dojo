<p align="center">
  <img src="screenshots/icon.png" width="96" alt="Ticket Dojo">
</p>

<h1 align="center">Ticket Dojo</h1>

<p align="center">
  <b>A practice dojo for IT service desk work.</b><br>
  A fictional company, a live ticket queue, users who answer back, consoles that work,
  a remote desktop you can drive, and a grade at the end of every shift.
</p>

<p align="center">
  <a href="https://github.com/serafinilorenzo87-png/ticket-dojo/releases/latest"><b>Download for Windows</b></a>
</p>

<p align="center"><img src="screenshots/1-desk.png" alt="The desk: a queue of tickets waiting"></p>

---

## Why

Service desk skills are learned on real users, real outages and real mistakes. Ticket Dojo lets you
make those mistakes somewhere safe: a company that does not exist, with people who still get annoyed
when you close their Excel without saving.

## Working consoles

Every case comes with the consoles a first- and second-line engineer actually uses: **PowerShell on
the user's laptop, the file server, the domain controller, the switch, the Wi-Fi controller and the
cloud admin shell**. Type `ipconfig /all`, `Get-ADUser`, `ping`, `gpresult /r`, `show interfaces status` and get
answers that match the case in front of you: the stale DNS entry, the locked account, the port in
the wrong VLAN are really there for you to find.

<p align="center"><img src="screenshots/3-terminal.png" alt="PowerShell on the user's laptop: commands and their output"></p>

<p align="center"><img src="screenshots/3b-console.png" alt="The access switch for the same laptop: interfaces and neighbours"></p>

## A remote desktop you can drive

Start a **remote session** and you are on the user's Windows laptop: open Settings, Task Manager,
Event Viewer, Network Connections or a Command Prompt, look around, change things, while the user
keeps chatting with you on the side. What you do there is real for the case: fix the right setting
and the problem goes away; end the wrong process and the user loses their work, and tells you so.

<p align="center"><img src="screenshots/4-remote.png" alt="Remote session on the user's laptop"></p>

## Users who answer back

Each ticket has a reporter with their own voice. They answer your questions within seconds, in plain
English, sometimes with the wrong first explanation, never with the cause. Ask the right questions,
check the knowledge base, follow the diagnosis ladders, then fix the problem, route it to the right
team with a proper hand-over, or close it.

<p align="center"><img src="screenshots/2-case.png" alt="A case open: the ticket and the chat with the user"></p>

## A grade for every shift

When you stop, every case is graded with concrete points: what you asked, what you checked, what you
changed, what you should have looked at first, and how the user felt about it.

<p align="center"><img src="screenshots/5-review.png" alt="The grade for one case: your answer next to the expected one"></p>

## What is inside

- **About 190 practice cases** over 8 areas: sign-in and MFA, e-mail and Outlook, network and Wi-Fi,
  printers and labels, access and permissions, security and phishing, handheld scanners, factory and OT.
- **A sample company** ready in a minute, or **your own**: pick name, mail domain, departments, 40 to
  500 people and up to 6 sites, and the people, devices and network are generated for you.
- **Two ways to work tickets**: inside the app, or on your own Jira Service Management Cloud site with
  the knowledge base in Confluence.
- **Safe by design**: everything is simulated. It never scans or touches a real network and never
  stores passwords.

<p align="center"><img src="screenshots/6-wizard.png" alt="Build your own company: name, mail domain, sites, people and devices"></p>

## Install

1. Download **Ticket-Dojo-1.0.0-Setup.exe** from [Releases](https://github.com/serafinilorenzo87-png/ticket-dojo/releases/latest) and run it.
   One installer, no prerequisites, no administrator rights.
2. Windows SmartScreen may say *"Windows protected your PC"* because the installer is not code-signed:
   click **More info**, then **Run anyway**.

Requirements: Windows 10 or 11 (64-bit).

## Contact

Questions or feedback? Write to **ticketdojo.exemplary783@passmail.net**.

This is an alias I created just for Ticket Dojo, so that my personal address does not end up all
over the web. Mail sent to it reaches me directly.

---

<p align="center">Created by <b>Lorenzo Serafini</b> · © 2026 · All rights reserved, see <a href="LICENSE">LICENSE</a>.</p>
