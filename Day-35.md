## Day 35: Web Attacks and Cyber Kill Chain
Date: December 24, 2026


## 1. What I learned
- SQL injection is when a hacker types tricky words into a website's box (like the login box) and the website's database gets confused and gives away secret info — like letting them in without a password.
- XSS (Cross-site Scripting) is when a hacker puts a small bad code into a website, and when other people open that website, the code runs on their computer and steals their info (like their login or cookies).
- The Cyber Kill Chain has 7 stages: 1. Look around (Recon) → 2. Make the tool (Weaponization) → 3. Send it (Delivery) → 4. Break in (Exploitation) → 5. Stay inside (Installation) → 6. Control from far (C2) → 7. Do the damage (Actions).


## 2. What I did
- I completed the SQL Injection and XSS rooms on TryHackMe (reading only — labs pending).
- I found/learned that a small trick like ' OR 1=1 -- can fool a login form, and websites can stop XSS by cleaning user input and using CSP.


## 3. New words
- SQL injection: Tricking a website's database with bad input to steal or change data.
- XSS: Putting bad code in a website so it runs on other people's computers.
- Database: Where a website stores all its data (users, passwords, posts).
- Payload: The bad code or trick a hacker uses.
- CSP: A website safety rule that says which code is allowed to run.
- C2: The hacker's remote control over a hacked computer.


## 4. What was hard
- Some words were totally new (like database, payload, blind SQLi). The 7 Kill Chain stages were hard to remember in order. XSS payloads work differently in different places — that was confusing.


## 5. Explain in 2 sentences
- SQLi attacks the website's database, and XSS attacks the people who visit the website. The Cyber Kill Chain is just the 7 steps of a hacker's attack, so defenders know where to stop them.

