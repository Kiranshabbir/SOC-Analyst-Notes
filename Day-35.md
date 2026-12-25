# Day 35: Web Attacks and Cyber Kill Chain
Date: December 24, 2026


## 1. What I learned
- SQL injection is when a hacker types tricky input into a website's box (like a login box), and the website's database gets confused and gives away secret info — like letting them in without a password (e.g. typing `' OR 1=1 --`).
- XSS (Cross-site Scripting) is when a hacker puts a small piece of bad code into a website, and when other people open that website, the code runs in their browser and steals their info (like their login or cookies).
- The Cyber Kill Chain has 7 stages: 1. Recon (gather info) → 2. Weaponization (build the tool) → 3. Delivery (send it) → 4. Exploitation (use the weakness) → 5. Installation (stay inside) → 6. C2 (remote control) → 7. Actions (do the real damage).


## 2. What I did
- I read through the SQL Injection and XSS rooms on TryHackMe (reading only — the hands-on lab questions are still pending).
- I learned that a small trick like `' OR 1=1 --` can fool a login form, and that websites stop XSS by cleaning user input and using CSP.


## 3. New words
- SQL injection: tricking a website's database with bad input to steal or change data.
- XSS: putting bad code into a website so it runs on other people's computers.
- Database: where a website stores all its data (users, passwords, posts).
- Payload: the bad code or trick a hacker uses.
- Union-based SQLi: using UNION SELECT to add your own rows to the result.
- Blind SQLi: when you can't see the output, so you figure out data using yes/no answers or time delays.
- CSP: a website security setting that says which scripts are allowed to run.
- C2: the hacker's way to control a hacked computer from far away.


## 4. What was hard
- Some words were totally new (database, payload, blind SQLi). The 7 Kill Chain stages were hard to remember in order. XSS payloads work differently depending on where they're placed (HTML body, attribute, script tag) — that was confusing.


## 5. Explain in 2 sentences
- SQLi attacks the website's database, and XSS attacks the people who visit the website — both happen because the website treats user input as code. The Cyber Kill Chain is just the 7 steps of a hacker's attack, so defenders know where to stop them.
