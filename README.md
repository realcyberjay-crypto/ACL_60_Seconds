# ACLs in 60 Seconds: a visual explainer

**Live page:** https://realcyberjay-crypto.github.io/ACL_60_Seconds/

An animated, Apple-style visual tour of **Cisco IOS / IOS XE IPv4 access control lists**. It's the quick "start here" companion to the full [Cisco Access Control Lists guide](https://realcyberjay-crypto.github.io/Cisco_Access_Control_list/).

Part of the **CyberJay Field Notes** series.

---

## What you'll see

- **ACLs in 60 seconds:** the core ideas on one screen, with the bouncer-and-guest-list analogy.
- **The lab:** an illustrated topology of R1 with USERS, SERVERS and MGMT, and packets moving between them.
- **Top-down, first match (interactive):** pick a packet and watch R1 check ACL 110 line by line until a line matches or the implicit deny drops it. Includes a shadowed-line example.
- **Inbound vs outbound:** an animated packet passes the IN check, the routing decision, then the OUT check, and a reply flows back.
- **Wildcard calculator (interactive):** type an address and drag the prefix slider to see mask and wildcard bits flip, the first and last address, and a ready-made ACE.
- **ACL types:** standard, extended and named, with the numbered ranges.
- **Anatomy of an extended ACE:** each part of an example line highlights in turn.
- **Placement (interactive):** compare a standard ACL near the source, a standard ACL near the destination, and an extended ACL near the source.
- **Worked example:** a named extended ACL that gives GUEST web-only access, with Copy buttons.
- **13 golden rules** and a **command cheat sheet**.

## The lab

| Device | Address | Role |
|---|---|---|
| R1 Gi0/0 / Gi0/1 / Gi0/2 | 10.1.10.1 / 10.1.20.1 / 10.1.50.1 | Gateways for USERS, SERVERS, MGMT |
| PC1, PC2 | 10.1.10.11, 10.1.10.12 | Normal users |
| GUEST | 10.1.10.99 | Web access only |
| WEB1 | 10.1.20.10 | Web server (TCP 80, 443) |
| APP1 | 10.1.20.20 | Legacy app server (Telnet 23, SSH 22) |
| ADMIN | 10.1.50.5 | Administrator workstation |

## Using it

- Open the live link, or download `index.html` and open it in any modern browser. It is a single file.
- Works on desktop and mobile, and respects reduced-motion settings.
- It loads the Inter and JetBrains Mono fonts from Google Fonts when online, and falls back to system fonts offline.

## Want the full depth?

The [full guide](https://realcyberjay-crypto.github.io/Cisco_Access_Control_list/) has 51 topics, a 32-question quiz, an ACL decoder and packet tester, a placement advisor, four demos, guided triage and a symptom map.

## Accuracy

The content follows Cisco IOS / IOS XE documentation. Behaviour can vary by release and platform, so verify on your own device before making production changes.

## Deployment

Hosted on GitHub Pages. The workflow in `.github/workflows/static.yml` deploys on every push to `main`.

---

**Author:** CyberJay · [@Real_CyberJay](https://x.com/Real_CyberJay)
