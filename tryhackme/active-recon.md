# Active Reconnaissance

- **Platform:** TryHackMe
- **Room:** [Active Reconnaissance](https://tryhackme.com/room/activerecon)
- **Difficulty:** Easy
- **Completed:** December 24, 2026
- **Tools:** Web browser, `ping`, `traceroute`, `telnet`, `nc`

## Overview

This room covers gathering information by interacting directly with a target, using simple tools found on most systems. Answers are left out.

Unlike passive recon, active recon makes contact with the target. It can leave traces in logs, such as the source IP address and connection time, so it should only be done with **explicit authorization**.

### Developer Tools

Open Developer Tools with `F12` or `Ctrl+Shift+I` (`Cmd+Option+I` on macOS). They can be used to inspect:

- Page source and JavaScript files
- Cookies
- Network requests and responses
- The site's folder structure

The room's exercise shows that details about how a page works can be found by reading its client-side JavaScript.

## Ping

`ping` checks whether a host is reachable by sending an ICMP Echo Request and waiting for an ICMP Echo Reply.

```bash
ping -c 10 MACHINE_IP
```

| Option | Purpose |
| --- | --- |
| `-c` | Number of packets to send on Linux/macOS (`-n` on Windows) |
| `-s` | Size of the data carried in the request on Linux/macOS |

No reply doesn't prove that a host is offline. Other possible causes include:

- A firewall is blocking ICMP
- The host is still booting or has crashed
- There is a network or routing problem

## Traceroute

`traceroute` maps the routers, or hops, between you and a target.

```bash
traceroute MACHINE_IP
```

It relies on the IP header's **Time To Live (TTL)** field:

1. The first packets are sent with a TTL of 1.
2. Each router lowers the TTL by 1.
3. When the TTL reaches 0, the router drops the packet and usually returns an ICMP Time-to-Live Exceeded message, revealing its IP address.
4. The TTL is increased until packets reach the target or the hop limit.

When reading the results:

- `*` means no reply was received for that probe.
- Routes can change, so two runs may show different paths.
- Some routers don't reply, so the path may be incomplete.

## Telnet

Telnet is a remote administration protocol that uses TCP port 23 by default. It sends everything in cleartext, including credentials, so SSH is the secure alternative.

The `telnet` client can still connect to other TCP services and read their banners:

```bash
telnet MACHINE_IP 80
```

For a web server, type the following and then press **Enter** twice:

```http
GET / HTTP/1.1
host: telnet
```

The `Server` response header may reveal the web server's name and version.

## Netcat

Netcat (`nc`) can act as a client or a server and supports both TCP and UDP.

### Connecting as a client

```bash
nc MACHINE_IP 21
```

Some services, such as FTP, send a banner as soon as a client connects.

### Listening as a server

```bash
nc -lvnp 1234
```

| Option | Purpose |
| --- | --- |
| `-l` | Listen for connections |
| `-v` | Show verbose output |
| `-n` | Skip DNS resolution |
| `-p` | Set the port number |

Listening on a port below 1024 usually requires root privileges on Linux.

## Command summary

| Purpose | Command |
| --- | --- |
| Check whether a host responds | `ping -c 10 MACHINE_IP` |
| Map the route to a host | `traceroute MACHINE_IP` |
| Connect to a TCP port | `telnet MACHINE_IP PORT` |
| Connect as a client | `nc MACHINE_IP PORT` |
| Listen for a connection | `nc -lvnp PORT` |

## Takeaways

- Basic built-in tools can reveal a lot before using a dedicated scanner.
- A failed ping doesn't always mean that a host is down.
- Service banners can expose software versions, which can then be checked for known vulnerabilities.
- Defenders can reduce exposure by limiting banner details, closing unused ports, and replacing Telnet with SSH.
- Active recon can be logged, so permission and scope matter.
