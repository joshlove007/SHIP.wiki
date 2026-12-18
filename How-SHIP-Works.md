# How SHIP works

SHIP has two parts that can run on different machines.

```
 Browser ──HTTPS──> reverse proxy ──> SHIP Portal (Docker container)
                                         ▲
                                         │  mutual TLS, both certificates pinned
                                         │  connection opened BY the broker
                                         │
                                      SHIP Broker (Windows service on a DC)   ← broker mode only
                                         │
                                         ▼
                                  Active Directory
```

| Part | Where it runs | What it does |
|---|---|---|
| **Portal** | A Docker container (Linux, non-root, read-only filesystem) | The website: self-service pages, the admin console, the setup wizard, sessions and rate limiting |
| **Broker** | A Windows service on a domain controller | Verifies who is asking, then performs the directory change. Sends one-time codes. Writes an audit trail to the Windows event log |

The broker is optional. In **Direct LDAP mode** the portal talks to your directory itself using a least-privilege service
account, which also works with Samba AD and OpenLDAP. See [[Connection Modes]].

## What happens when...

### A user forgets their password (broker mode)

1. The user enters their username on the SHIP site.
2. The portal asks the broker to start a reset. The **broker** looks up the recovery email stored in AD, generates a one-time
   code and emails it. The portal never sees the code.
3. The user types the code into SHIP. The portal passes it to the broker, which checks it.
4. The broker sets the new password using a narrowly delegated managed service account (gMSA). That account can reset
   passwords only in the OUs you chose, and never on protected admin accounts.

### A user signs in (broker mode)

1. The user enters their username and password on the SHIP sign-in page.
2. The portal passes them to the broker over the pinned channel. The **broker** checks the password with Windows itself.
3. The broker answers with a session ticket: signed with a key that only exists in the broker's memory, valid for 8 hours,
   and tied to that one browser session. The portal keeps it in an encrypted, HTTP-only cookie.
4. Every later request for the user (for example *My profile*) carries the ticket. The broker checks it, looks the account up
   again (so disabling an account ends its sessions immediately) and reads the directory **as that user**.
5. Sessions end after 30 minutes without activity, when the user signs out, when the ticket expires, or when either the portal
   or the broker restarts.

### An admin resets someone's password in the console (broker mode)

1. The admin signs in to SHIP with Microsoft Entra ID (or their AD password).
2. The broker verifies the sign-in itself and issues a short-lived, signed session ticket.
3. When the admin clicks *Reset password*, the request carries that ticket. The broker verifies it and performs the reset
   **as that admin**, so Active Directory applies the admin's own permissions. See [[Admin Actions and S4U]].

### The broker is installed

The setup wizard pairs the portal and the broker with a one-time code and pins each side's certificate. After that the broker
keeps an outbound connection open to the portal. Details in [[Security Model]] and [[Installing the Broker]].

## Where things are stored

| What | Where | Secret? |
|---|---|---|
| Portal settings (forms, branding, OUs) | `/config` in the container | No |
| Portal private keys (cookie protection, channel certificate) | `/config/keys`, mode `0700` | Yes, but they can't change your directory |
| Which broker is trusted | `/config/broker.json` (a certificate fingerprint) | No |
| Broker private key | The DC's machine key store, marked non-exportable | Yes, never leaves the DC |
| Broker settings (portal address and fingerprint) | `C:\ProgramData\SHIP Broker\broker.json` | No |

SHIP never writes automatic configuration backups, and exports never include keys.
