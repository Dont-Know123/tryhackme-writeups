# TryHackMe: Offensive Security Intro

**Path:** Cyber Security 101 | **Time:** about 15 minutes

## What I learned

**Offensive vs. defensive security.** Offensive security means thinking like
an attacker and testing a system for weak points, for example trying common
passwords on a test account. Defensive security means protecting systems and
responding to attacks: setting firewall rules, monitoring logs, and acting when
something goes wrong.

**How dirb works.** dirb tries page names from a wordlist (/admin, /backup,
 ...) against a site and reports only the pages that exist. This
is how I found a hidden page on the FakeBank lab.

**Why a hidden page is not a secure page.** Hiding a page does not protect it,
because tools like dirb guess page names automatically. A login or admin page
needs real protection: strong passwords, MFA, locking an account after a few
failed attempts, and restricting admin pages to trusted users.

## What I did in the lab

I used dirb to find a hidden admin page on FakeBank, opened it, and added money
to an account. where the page i accessed didnt ask for a password

## Takeaway

An attacker found this in minutes with a free tool. A defender would see it as
a burst of requests from one IP, which I could detect with log analysis.
