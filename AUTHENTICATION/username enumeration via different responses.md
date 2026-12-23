# Username enumeration via different responses (Apprentice)

**Lab:** Find a valid username, brute-force its password and access the account page.

**Bug:** The login page gives a different message for a wrong username than for a wrong password, and doesn't effectively limit login attempts.

**How I solved it:**
1. Sent the `POST /login` request to Burp Intruder.
2. Ran a Sniper attack on `username` with the candidate list. One response had a different length and said "Incorrect password".
3. Fixed that username and ran Sniper on `password`.
4. One request returned `302` instead of `200`. Logged in with that password and the username i got in the first sniper attack i ran

**Fix:** Show the same response for both failures and rate-limit login attempts.

Example (my illustration, not the lab's code):
```python
if too_many_attempts(username, ip):
    return "Try again later", 429

if not valid_login(username, password):
    record_failure(username, ip)
    return "Invalid username or password"
```
