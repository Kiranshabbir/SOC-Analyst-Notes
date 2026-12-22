# Day 33: Regular Expressions and Log File Analysis
Date: December 22, 2026


## 1. What I learned
- I learned what regex is — a pattern used to search inside text.
- I learned that `re.findall()` pulls out all matches as a list, and that an IP address pattern is `\b\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}\b` (4 groups of 1-3 digits separated by dots).
- I also practiced reading files with `open()` and `readlines()`, looping through lines, and using `set()` so duplicate usernames are not counted twice.


## 2. What I did
- Created `regex_ip.py` to extract all IP addresses from a sample text.
- Created `login_log.txt` and `login_checker.py` to count FAILED logins and list which usernames failed.
- Added comments to both scripts explaining each line.
- Ran both scripts and confirmed the output: 3 IP addresses extracted, 4 FAILED attempts from usernames admin and root.


## 3. New words
- regex (regular expression) — a pattern for finding text
- re.findall() — returns all matches as a list
- \d — any digit (0-9)
- \. — a literal dot
- \b — word boundary (start/end of a word)
- set() — a collection with no duplicates
- readlines() — reads all lines into a list
- split() — breaks a string into parts
- strip() — removes extra spaces/newlines


## 4. What was hard
- The folder name had a space ("day 33"), so I had to use quotes in `cd`.
- I ran the script from the wrong folder and got an error — lesson: always run from the folder where the file is.
- Understanding `\b` and `\.` in the regex pattern took some time.


## 5. Explain in 2 sentences
- Regex is a pattern that finds text, and `re.findall()` returns all matches. Today I used it to pull IP addresses and counted FAILED logins from a file.
