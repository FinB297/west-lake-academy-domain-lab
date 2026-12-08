# West Lake Academy — Windows Domain Lab

I used a fictional school to practise a first-day IT support task: verifying that a teacher could sign in on a classroom PC with a school account.

## Lab setup

- DC01 — Windows Server 2025 domain controller for school.test
- CLASS01 — Windows 11 Enterprise classroom PC
- Platform — Oracle VirtualBox on a private lab network

## What I verified

- The teacher and student accounts existed in Active Directory.
- The teacher account was enabled.
- CLASS01 belonged to the school.test domain.
- I signed in on CLASS01 as SCHOOL\teacher.avery and confirmed the computer and account using hostname and whoami.
