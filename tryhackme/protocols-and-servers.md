# Protocols and Servers

- **Platform:** TryHackMe
- **Room:** [Protocols and Servers](https://tryhackme.com/room/protocolsandservers)
- **Difficulty:** Easy
- **Completed:** December 27, 2026
- **Tools:** `nmap`, `telnet`, `ftp`

## Overview

This room covers common application protocols and what they look like when you talk to a server directly: Telnet, HTTP, FTP, SMTP, POP3, and IMAP.

These are my notes on the protocols, not a walkthrough. Flags, answers, and room-specific details are left out or redacted.

The main lesson is that these protocols were designed to send data in **cleartext**. Without encryption, anyone able to capture the traffic can read it, including any credentials.

## Protocol summary

| Protocol | Purpose | Default TCP port | Port with TLS |
| --- | --- | --- | --- |
| Telnet | Remote terminal access | 23 | 992 (rarely used; SSH is preferred) |
| HTTP | Web pages | 80 | 443 (HTTPS) |
| FTP | File transfer | 21 | 990 (FTPS) |
| SMTP | Sending email | 25 | 465 (SMTPS) |
| POP3 | Downloading email | 110 | 995 (POP3S) |
| IMAP | Syncing email | 143 | 993 (IMAPS) |

## Identifying services

I used Nmap's service detection to see what the lab machine was running:

```bash
nmap -sV MACHINE_IP
```

![Nmap service scan of the lab machine](images/nmap-service-scan.png)

The `-sV` option probes open ports to identify the software and version behind them. The scan found eight open TCP ports:

- **FTP:** vsftpd on port 21
- **SSH:** OpenSSH on port 22
- **SMTP:** Postfix on port 25
- **HTTP:** nginx on port 80
- **POP3 and IMAP:** Courier on ports 110 and 143, with TLS versions on 995 and 993

Telnet's default port, 23, was not among the open ports. The `telnet` client is still useful because it can connect to other text-based TCP services.

## Telnet

Telnet provides command-line access to a remote system. Usernames, passwords, and commands are all sent in cleartext, so SSH has replaced it for remote administration.

## HTTP

HTTP transfers web content between a client and a server. Because HTTP/1.1 is text-based, a request can be typed by hand:

```bash
telnet MACHINE_IP 80
```

```http
GET /PATH HTTP/1.1
host: telnet
```

A blank line marks the end of the request headers.

![Manual HTTP request sent with Telnet, with the path and flag redacted](images/http-telnet-request.png)

What the response shows:

- **`200 OK`:** the request succeeded
- **`Server`:** the web server's software and version
- **`Content-Type` and `Content-Length`:** the type and size of the returned content
- **Body:** the content itself, after the blank line

This is what a browser normally does behind the scenes.

## FTP

FTP transfers files between a client and a server. It uses two connections:

- **Control:** carries commands and replies, on port 21 by default
- **Data:** carries directory listings and files

| Mode | How the data connection opens |
| --- | --- |
| Active | The server connects back to the client, traditionally from port 20 |
| Passive | The client connects to a port chosen by the server |

![FTP session with the username, filename, and flag redacted](images/ftp-session.png)

This session shows both connections at work:

- **`220`:** the server's banner, which reveals its software and version
- **`331` and `230`:** a password is required, then the login succeeds
- **`229 Entering Extended Passive Mode`:** the server gives the client a port for the data connection
- **`150` and `226`:** the transfer starts, then completes

A new data port is used for the directory listing and for the download. The `ftp` client hides the password on screen, but plain FTP still sends it unencrypted.

| Command | Purpose |
| --- | --- |
| `ls -a` | List files, including hidden ones |
| `get FILE` | Download a file |
| `ascii` / `binary` | Set the transfer mode |
| `exit` | Close the session |

## SMTP

SMTP sends email and passes it between mail servers. Email delivery involves several components:

| Component | Role |
| --- | --- |
| Mail User Agent (MUA) | The email client |
| Mail Submission Agent (MSA) | Receives and checks messages from the client |
| Mail Transfer Agent (MTA) | Routes messages between mail servers |
| Mail Delivery Agent (MDA) | Delivers messages to the recipient's mailbox |

An SMTP server sends a banner as soon as a client connects:

```bash
telnet MACHINE_IP 25
```

![SMTP banner with the flag redacted](images/smtp-banner.png)

The `220` code means the service is ready. This banner also reveals the server's hostname and mail software, Postfix.

Common commands:

| Command | Purpose |
| --- | --- |
| `HELO` / `EHLO` | Introduce the client |
| `MAIL FROM` | Set the sender |
| `RCPT TO` | Set the recipient |
| `DATA` | Start the message, ended by a line containing only `.` |
| `QUIT` | Close the session |

## POP3

POP3 downloads email from a server. Clients often delete the server's copy afterward, which makes it a poor fit for reading mail on several devices.

| Command | Purpose |
| --- | --- |
| `USER` / `PASS` | Log in |
| `STAT` | Show the number of messages and their total size |
| `LIST` | List messages |
| `RETR N` | Retrieve message `N` |
| `QUIT` | Close the session |

## IMAP

IMAP keeps email on the server and syncs folders and read status across devices.

Each command starts with a tag chosen by the client, such as `c1`. The server repeats the tag in its reply so the two can be matched.

| Command | Purpose |
| --- | --- |
| `c1 LOGIN USER PASS` | Log in |
| `c2 LIST "" "*"` | List mailboxes |
| `c3 EXAMINE INBOX` | Open the inbox as read-only |
| `c4 LOGOUT` | Close the session |

### POP3 vs. IMAP

| | POP3 | IMAP |
| --- | --- | --- |
| Mail storage | Usually downloaded to one device | Kept on the server |
| Multiple devices | Limited | Well supported |
| Folder syncing | No | Yes |

## Security takeaways

- **Encrypt traffic:** use SSH, HTTPS, SFTP or FTPS, and TLS for email.
- **Limit banners:** software names and versions help attackers look for known vulnerabilities.
- **Reduce exposure:** turn off services that aren't needed and restrict access to the rest.
- **Don't reuse passwords:** credentials captured from one cleartext service may work on others.
