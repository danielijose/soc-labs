# SOC Practice Labs - Proof of Work

Analyst: Daniel Ijose
Date: 16 December 2026
Note: These are practice labs, not a real company incident.
Five labs, one attack story. Done on my phone, then written up properly.

## Lab 1 - Log investigation

I went through 138 login events looking for the pattern:
same user, same external IP, many failures, then success.

Found it. 185.220.101.4 hit the admin account 15 times
between 02:14 and 02:28, got in at 02:31, read /etc/passwd
at 02:33, then sent about 85 MB out to 45.155.204.9 at 02:35.

Verdict: brute force, password file access, data exfiltration.
Full report: lab1-incident-report.md

## Lab 2 - Phishing investigation

Three emails to analyse.
- Email A: legit IT password notice. No link pressure, no password request.
- Email B: fake Microsoft 365. Sender micros0ft-secure-login.com,
  urgent deletion threat, "Dear User" greeting, sent 02:47,
  link text said microsoft.com but the real link went elsewhere,
  plus an Invoice.html attachment.
- Email C: CEO fraud. ceo@novac0rp.com with a zero instead of o,
  asking for 5 gift cards of 50,000 naira each, telling me not
  to tell anyone. No link. This works by authority and secrecy.

SOC response: check who clicked, isolate affected accounts,
force password reset, block the sender, educate staff.
Email B is more dangerous long term: one stolen password can
open email, files and everything else, and spread.

## Lab 3 - Malware hunt, fake svchost.exe

Eight processes, one fake svchost.exe.
Real one: System32, running as SYSTEM.
Fake one: Temp folder, running as the user, CPU 87%,
beaconing to 45.155.204.9 every 60 seconds.
Same IP as Lab 1. It started 3 minutes after Invoice.html
from Lab 2 was opened. One attack story across the labs.

Method learned: twins, path, user, CPU, network.

## Lab 4 - Malware hunt, fake lsass.exe

Solved alone. Fake lsass.exe in Downloads, running as sarah
instead of SYSTEM, CPU 64%, beaconing to 91.240.118.7
every 30 seconds.
lsass normally guards Windows passwords, so attackers love
copying that name.
Correction noted: beaconing is calling out to the attacker.
Listening means waiting for connections in. Different things.

## Lab 5 - No hints, professional report

Host: FINANCE-PC-07. User: mike.
Finding: PID 8092 UpdateCheck.exe is malware disguised
as a software update, running under Mike's account.
Evidence: Temp path, CPU 58%, beaconing to 193.42.110.15
on port 4444 every 45 seconds, parent process was Excel.
Mike opened Budget_Q4.xlsm at 14:01, the macro launched
the malware at 14:03. Excel should never launch programs.
Port 4444 is a classic attacker remote-access port.
Risk: remote control of a finance PC, finance files stolen,
movement to other PCs, ransomware.
Actions: isolate the PC, keep evidence, check other systems
for the same process and IP, reset Mike's password.

## Method I learned today

Twins, path, user, CPU, network, parent process.
Same name, wrong everything else. That is how you catch it.

Next: Splunk Day 1, Thursday 17 December 2026.
