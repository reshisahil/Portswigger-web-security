# What I Learned by Trying to Hijack My Own Sessions
## Why I did this

One uncle recently had almost every account he uses — Gmail, Outlook, LinkedIn — compromised after installing a third-party tool. He had to reset every password, and his 2FA didn't stop it. That surprised me: if 2FA is supposed to be strong, how did the attacker get in anyway?

I'd read the term "session hijacking" before, but I wanted to actually see it work instead of just explaining it in theory. So I tested it on my own accounts, across different browser profiles.

## Background: what a session cookie actually is

When you log in to a site, the server doesn't ask for your password on every click. Instead, it gives your browser a cookie — a small signed piece of data that says "this browser already authenticated." From then on, the browser sends that cookie with every request, and the server trusts it.

That means: whoever holds a valid session cookie is treated as logged in, with no password and no OTP required. If an attacker can get a copy of that cookie, they don't need to "break in" at all — they just present the same proof your browser was already presenting.

This is exactly how infostealer malware works: it doesn't crack your password, it just reads the cookies already sitting in your browser's storage and sends them to the attacker.

## Experiment 1: Gmail

**Hypothesis:** if I export my Gmail session cookie from Chrome and import it into Firefox or a different Chrome profile, that browser should become "logged in" as me.

**What I did:**

Logged into Gmail in Chrome.
Used the Cookie-Editor extension to export the cookies for mail.google.com.
Tried importing them into a different Chrome profile / Firefox.

**Result:** It didn't work. The second browser stayed logged out.

**Why (most likely):** Google's session cookies include ones marked HttpOnly, which browser-extension tools generally can't read or export, by design. That flag exists specifically to stop scripts (including malicious ones) from reading session cookies. Google also ties sessions to signals like device and IP, which adds another layer of resistance. So this wasn't a failed experiment — it was a defense working as intended.

Side finding: when I manually deleted Gmail's cookies while logged in, it instantly forced me to log in again. That's a clean, simple proof that the cookie is the session — nothing else is being checked continuously.

## Experiment 2: GitHub

I wanted to isolate whether the issue was my method or Google's defenses specifically. So I repeated the exact same test against a simpler target: my own GitHub account.

## What I did:

Logged into GitHub in one Chrome profile.
Exported all cookies for github.com (not just one).
On a second Chrome profile, opened GitHub's sign-in page — and importantly, did not log in.
Imported the cookies, then refreshed.

**Result:** It worked. The second profile was instantly logged in as me, with no password entered.

**A detail that mattered:** my first attempt at this failed too — because I had already tried logging in (and failed/seen the sign-in page load) before importing the cookies. Only when I imported the cookies while sitting on a fresh,
un-authenticated sign-in page, then refreshed, did it work. That tells you something real about how this works: session validation happens at request time, not continuously. The browser doesn't "notice" a cookie appearing — the server only checks the cookie on the next request it receives. So the cookie has to be in place before the request that will be evaluated.

**What this demonstrates, overall**
A session cookie is the entire proof of login — not the password, not 2FA after the fact.
An exported, complete set of session cookies can be replayed in a different browser/profile to fully impersonate a logged-in user.
Not all sites are equally resistant: GitHub's session handling allowed this; Gmail's did not, most likely due to HttpOnly cookies and device/IP-based checks.
The exact timing of when the cookie is injected relative to the page's auth check determines whether the hijack succeeds.

**Why this matters (and how it maps to defenses)**

This is the same technique behind real-world incidents where infostealer malware grabs cookies from an infected machine and attackers reuse them elsewhere — no password cracking needed. Real mitigations that address this, mapped to what I saw:

- HttpOnly cookies — prevents scripts/extensions from reading the session cookie at all (this is likely what stopped the Gmail test).
- Device/IP-bound sessions — flags or blocks a session appearing on a new device unexpectedly.
- Short session lifetimes — limits how long a stolen cookie stays useful.
- Re-authentication for sensitive actions — even with a hijacked session, critical actions (changing a password, adding a payment method) ask for the password again.
- Remote session logout ("sign out of all devices") — invalidates a stolen cookie server-side, even if the attacker still has the value.


## If this happens to you: what to do immediately-

If you suspect your accounts have been accessed this way (unexpected logins, password reset emails you didn't request, OTPs you didn't ask for), act in this order:

-**Don't use the infected device for anything sensitive.** If you installed unfamiliar or cracked software and now see suspicious activity, assume that device is compromised. Ideally wipe and reinstall the OS once you've backed up essential files.
-**Change your email password first, from a clean/different device. Email usually controls password resets for everything else, so it's the most important account to secure.
Sign out of all active sessions, not just change the password. Most services have a "Sign out of all devices" or "Manage sessions" option (Google: Security → Your devices; similar on Outlook, LinkedIn, etc.). This invalidates the stolen cookie server-side — changing the password alone doesn't always do that.
Check for anything the attacker may have set up, especially in email: forwarding rules, filters, recovery email/phone changes. Attackers often add rules that hide security alerts in spam so you don't notice.
Change passwords on other important accounts, especially banking, UPI apps, and anywhere you reuse a password.
Turn on 2FA via an authenticator app (not SMS) going forward, and avoid installing cracked or unverified third-party software, which is the most common way this kind of theft happens in the first place.
In India, report it at cybercrime.gov.in or by calling 1930 if money or sensitive accounts were affected.



## Disclaimer

All testing was done only on my own accounts, across my own browser profiles, for learning purposes. No other person's account, device, or data was involved.
