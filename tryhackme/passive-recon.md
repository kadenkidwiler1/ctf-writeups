# Passive Reconnaissance

- **Platform:** TryHackMe
- **Room:** [Passive Reconnaissance](https://tryhackme.com/room/passiverecon)
- **Completed:** December 23, 2026
- **Tools:** `whois`, `nslookup`, `dig`, DNSDumpster, Shodan

## Overview

This room covers gathering information about a target from publicly available sources, without directly engaging the target's systems. Flags and answers are left out.

## Passive vs. active recon

| Type | Meaning | Examples |
| --- | --- | --- |
| Passive | Uses public information, with no direct contact with the target | Looking up public DNS records, reading job ads or news about the company |
| Active | Interacts directly with the target | Connecting to its servers, social engineering its employees |

The question to ask is: **am I interacting with the target itself, or only with a third party that holds information about it?**

## WHOIS

WHOIS servers listen on TCP port 43 and return domain registration records.

```bash
whois tryhackme.com
```

Useful fields:

- **Registrar:** the company the domain was registered through
- **Creation, update, and expiry dates**
- **Name servers:** often reveal the DNS provider
- **Registrant contact details:** often hidden by a privacy service


## nslookup and dig

Both tools query DNS records. A public resolver such as `1.1.1.1` can be specified in either one.

| Record | Returns |
| --- | --- |
| `A` | IPv4 addresses |
| `AAAA` | IPv6 addresses |
| `CNAME` | Canonical name (alias) |
| `MX` | Mail servers |
| `SOA` | Start of authority |
| `TXT` | Text records |

```bash
nslookup -type=A tryhackme.com 1.1.1.1
nslookup -type=MX tryhackme.com
```

```bash
dig tryhackme.com MX
dig @1.1.1.1 tryhackme.com MX
```

`dig` shows more detail by default, including the TTL of each record.

The room also asks for the TXT record of `thmlabs.com`, which contains a flag:

```bash
dig thmlabs.com TXT
```

**My output:**

```text
TODO: paste the output, with the flag redacted
```

## DNSDumpster

`nslookup` and `dig` only answer questions about names you already know, so they don't discover subdomains by themselves. [DNSDumpster](https://dnsdumpster.com) searches for a domain's known subdomains and shows its DNS records in tables and a graph.

This matters because a forgotten subdomain may run outdated or poorly secured software.

**What I found:** TODO: describe the results or add a screenshot

## Shodan

[Shodan](https://www.shodan.io) continuously scans internet-connected devices and makes the results searchable. Because Shodan did the scanning, looking up its results is passive for us.

A search can reveal:

- IP address and open ports
- Hosting provider and location
- Server software and version

I used it to look at the countries and ports most associated with Apache and nginx servers. These results change over time, so they may differ from older writeups.


## Command summary

| Purpose | Command |
| --- | --- |
| WHOIS lookup | `whois DOMAIN` |
| A records | `nslookup -type=A DOMAIN` |
| MX records using a chosen server | `nslookup -type=MX DOMAIN 1.1.1.1` |
| A records | `dig DOMAIN A` |
| MX records using a chosen server | `dig @1.1.1.1 DOMAIN MX` |
| TXT records | `dig DOMAIN TXT` |

## Takeaways

- Public records can reveal a lot about a target before any direct contact.
- WHOIS and DNS lookups show registration, hosting, and mail details.
- DNSDumpster and Shodan add subdomains and exposed services.
- Defenders can run the same searches to find what their organization exposes.
