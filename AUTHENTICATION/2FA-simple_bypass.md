# 2FA simple bypass (Apprentice)

**Lab:** Access Carlos's account with his password but without his 2FA code.

**Bug:** The server treats the user as logged in after the password and never checks that the 2FA code was entered. ( the victims credentials were given)

**How I solved it:**
1. Logged in as `wiener` and noted the account page URL, `/my-account`.
2. Logged out and logged in as `carlos`.
3. when it asked for the verification code, i manually modified the url and added /my-account to it and it let me in which means the server did not actually verify the 2nd step 

**sol:** Check on the server that 2FA is complete before showing any protected page.
**Fix:** Don't log the user in until the 2FA code is verified.

Example (my illustration, not the lab's code):
```python
if password_is_correct:
    session["pending_user"] = username   # not logged in yet

if code_is_correct:
    session["user"] = session.pop("pending_user")
```
