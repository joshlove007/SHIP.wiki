# Roadmap

| Area | Status |
|---|---|
| Portal shell: light/dark theme, security headers, Organizr embedding, reverse-proxy support | ✅ Done |
| Container image: non-root, read-only, multi-arch (amd64/arm64), built-in health check | ✅ Done |
| Broker channel: pairing, certificate pinning both ways, replay protection, port isolation | 🔄 In review |
| Shared directory layer with presets for Active Directory, Samba AD and OpenLDAP | 🔜 Next |
| Direct LDAP mode, including a wizard that creates a least-privilege service account | 🔜 Next |
| Sign-in: directory password and Microsoft Entra ID | Planned |
| Self-service: forgot password (one-time code), change password with live policy checklist | Planned |
| Self-service: profile and photo editing, new account registration (optional email verification and approval) | Planned |
| Admin console: users, groups, computers and OUs; reset, unlock, enable/disable, move, membership, attribute editor | Planned |
| Broker: S4U admin actions, broker-owned one-time codes, audit to the event log | Planned |
| Per-action passkey confirmation for dangerous admin actions | Planned |
| Setup wizard installs the broker over WinRM | Planned |
| Signed broker releases | Planned |
| Migration helper for PWM and LDAP Account Manager settings | Planned |

Follow progress in [pull requests](https://github.com/joshlove007/SHIP/pulls).
