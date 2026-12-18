<p align="center">
  <img src="https://raw.githubusercontent.com/joshlove007/SHIP/main/docs/branding/ship-mark-128.png" alt="SHIP" width="96">
</p>

# Welcome to the SHIP wiki

**SHIP (Self-Hosted Identity Portal)** is a web portal for your directory. Users reset forgotten passwords, change
passwords and keep their profile and photo up to date. Admins get the everyday tools from *Active Directory Users and
Computers* in the browser. It's meant to replace [PWM](https://github.com/pwm-project/pwm) and
[LDAP Account Manager](https://github.com/LDAPAccountManager/lam) for homelabs and small businesses.

What makes SHIP different is **where the power lives**. Password portals usually keep a privileged directory account's
password on the web server, often encrypted with a key stored right next to it. If that server is compromised, so is your
directory. SHIP can run with **no directory credential in the web container at all**. A small broker on a domain controller
does the privileged work, and only after checking proof from the person asking.

> **Project status:** early development. See [[Roadmap]] for what works today and what's coming.

## Start here

| If you want to... | Read |
|---|---|
| Understand the moving parts | [[How SHIP Works]] |
| Know why the broker trusts (or doesn't trust) a request | [[Security Model]] |
| Choose between the broker and a plain LDAP connection | [[Connection Modes]] |
| Understand how admin actions are performed | [[Admin Actions and S4U]] |
| Install the broker on a domain controller | [[Installing the Broker]] |
| Ask "why not just encrypt the password?" | [[FAQ]] |

## Supported directories (planned for 1.0)

- Microsoft Active Directory (broker mode or Direct LDAP mode)
- Samba Active Directory (Direct LDAP mode)
- OpenLDAP (Direct LDAP mode)

## Reporting security issues

Please use [private vulnerability reporting](https://github.com/joshlove007/SHIP/security/advisories/new), not a public issue.
