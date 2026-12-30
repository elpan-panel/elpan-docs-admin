---
title: Key exchange and host keys
description: "The key exchanges the server's TLS listeners, sshd and SFTP offer (post-quantum hybrid first, then P-384, then X25519), the SSH host keys and SSHFP records, and how to make sshd offer something else."
sidebar:
  order: 3
---

Every encrypted connection to the server starts by agreeing on a session
key. The server offers a post-quantum hybrid first, then P-384, then
X25519. There is nothing to set.

## TLS

| Listener | Key exchanges, in order |
| --- | --- |
| HTTPS (443/TCP) and HTTP/3 (443/UDP), the panels included | X25519MLKEM768, P-384, X25519 |
| IMAP (143, 993), POP3 (110, 995), ManageSieve (4190), submission (465, 587) | X25519MLKEM768, P-384, X25519 |
| FTPS (21, 990) | X25519MLKEM768, P-384, X25519 |
| SMTP (25) | X25519MLKEM768, P-384, X25519 |
| The telemetry agent's pull endpoint ([Telemetry](../operations/telemetry.md#pull)) | X25519MLKEM768, P-384, X25519 |

X25519MLKEM768 joins X25519 with ML-KEM, a post-quantum key exchange, so
that traffic recorded today can't be read later with a quantum computer.

Many mail servers, Postfix among them, offer the hybrid but send their
first message with only an X25519 key in it, and send the larger hybrid key
only when the receiving server asks. Port 25 asks, so mail from them also
uses the hybrid, at the cost of one extra round trip at the start of the
connection.

The server's own outgoing mail is the exception: its SMTP client offers
more, because some receiving servers offer little, and a message not
delivered is worse than one sent over a weaker exchange. It offers the
hybrid too, the way described above: an X25519 key first, and the hybrid
when the receiving server asks for it, because some receiving servers fail
on the larger first message.

To see what a listener accepts, offer one group at a time from another
machine:

```
openssl s_client -connect <hostname>:993 -groups secp384r1 </dev/null
```

Add `-starttls smtp` for port 25 or 587, `-starttls imap` for 143.

## SSH and SFTP

| | sshd (port 22, or the one `elpan-ssh-harden` set) | SFTP for shares (port 2222) |
| --- | --- | --- |
| Host keys | Ed25519 and RSA | Ed25519 and RSA |
| Key exchanges | From OpenSSH's defaults: the post-quantum hybrids with X25519 first, then Curve25519, then ECDH on P-384 and P-521 | Curve448, Curve25519, ECDH on P-521 and P-384, then the Diffie-Hellman groups; no post-quantum exchange yet |

sshd doesn't use the ECDSA host key in `/etc/ssh`. The panel publishes
SSHFP records for the Ed25519 and RSA host keys only, and the account
panel's SSH page lists only their fingerprints.

To offer something else, put your own `HostKey`, `KexAlgorithms` or
`HostKeyAlgorithms` lines in a file of `/etc/ssh/sshd_config.d/` that sorts
before `07-elpan-algorithms.conf`, e.g. `05-local.conf`: sshd takes the
first value it reads for a keyword. Then `systemctl reload sshd`.
