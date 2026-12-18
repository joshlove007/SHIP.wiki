# Roadmap

The first release focuses on **broker mode with Active Directory**, the mode that keeps every directory credential out of the
web container. Direct LDAP mode (Samba AD, OpenLDAP) follows.

| Area | Status |
|---|---|
| Portal shell: light/dark theme, security headers, Organizr embedding, reverse-proxy support | ✅ Done |
| Container image: non-root, read-only, multi-arch (amd64/arm64), built-in health check | ✅ Done |
| Broker channel: pairing, certificate pinning both ways, replay protection, port isolation | 🔄 In review |
| Broker directory operations on Active Directory, broker-signed session tickets | 🔜 Next |
| Sign-in through the broker: AD password, then Microsoft Entra ID | 🔜 Next |
| Self-service: forgot password with broker-owned one-time codes, change password with live policy checklist | Planned |
| Self-service: profile and photo editing, new account registration (optional email verification and approval) | Planned |
| Admin console as the signed-in admin (S4U): users, groups, computers and OUs; reset, unlock, enable/disable, move, membership, attribute editor | Planned |
| Per-action passkey confirmation for dangerous admin actions | Planned |
| Setup wizard installs the broker over WinRM | Planned |
| Signed broker releases | Planned |
| Direct LDAP mode for Active Directory, Samba AD and OpenLDAP, with a least-privilege service account wizard | After 1.0 broker work |
| Migration helper for PWM and LDAP Account Manager settings | Planned |

Follow progress in [pull requests](https://github.com/joshlove007/SHIP/pulls).
