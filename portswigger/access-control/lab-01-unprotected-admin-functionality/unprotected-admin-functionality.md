# Lab 1: Unprotected Admin Functionality

**Platform:** PortSwigger Web Security Academy
**Topic:** Access Control
**Level:** Apprentice
**Tool used:** Burp Suite (Community Edition)
**Vulnerability type:** Vertical privilege escalation

---

## Goal

Get access to the admin panel and delete the user `carlos`.

## What I Learned (Summary)

- How to capture and inspect a request in Burp Suite
- How to use Intercept and edit the URL of a request
- How `robots.txt` can leak the location of sensitive pages
- Why hiding a URL is not real security

---

## Steps I Followed

1. Opened the lab website through Burp Suite and captured the request.
2. Used **Intercept** to modify the URL and checked whether other paths were possible.
3. Used the lab hint and added `/robots.txt` to the website URL.
4. The file showed a `Disallow` entry containing `/administrator-panel`.
5. Added `/administrator-panel` to the website URL.
6. The admin panel opened without any login or role check.
7. Deleted the user `carlos` and the lab was solved.

---

## What is robots.txt?

`robots.txt` is a text file that tells search engine bots (crawlers) which pages they should not crawl or index.

**Important:** it is **not a security control**. It only asks bots to stay away. It does not stop a human or an attacker from visiting those paths. The `Disallow` list can even help an attacker, because it points to pages that the site owner considers sensitive.

---

## Root Cause of the Vulnerability

The admin panel had **no access control check**. The server never verified whether the person making the request was an admin. Anyone who knew the URL could open it.

The developer relied only on keeping the URL hidden. This is called **security through obscurity**, and it does not work. Even if `robots.txt` did not exist, an attacker could guess or brute-force common paths such as `/admin`.

**Type:** Vertical privilege escalation (a normal or unauthenticated user performs admin-level actions).

---

## How to Fix It

- Add a **server-side authorization check** on every admin request. Verify that the user's session and role is `admin`, and return `403 Forbidden` if it is not.
- Use **deny by default**: only allow access that is explicitly needed.
- Do not depend on hidden URLs or `robots.txt` for protection. Security must be enforced on the server.

---

## Key Takeaways

- Hiding a URL is not access control.
- `robots.txt` is for bots, not for security, and it can leak sensitive paths.
- Every sensitive function must be protected by a server-side role check.

---

## Disclaimer

This write-up is for educational purposes. The lab was completed on PortSwigger's own intentionally vulnerable training platform. Only test systems you own or have written permission to test.
