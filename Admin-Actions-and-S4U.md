# Admin actions and S4U

In broker mode, when an admin does something in the SHIP console, the broker performs it **as that admin**. It uses a Windows
feature called *Service for User* (S4U): a service running on the DC can obtain a logon for a user **without that user's
password**, after it has verified who they are some other way.

The other way to act as an admin is how tools like LDAP Account Manager work: the admin types their directory password
into the web app, and the app binds to LDAP with it.

## Why S4U?

| | S4U through the broker | Bind with the admin's password |
|---|---|---|
| How admins can sign in | Anything the broker can verify: **Entra ID SSO** (with MFA, passkeys, Conditional Access) or an AD password | Directory username and password only. An Entra token can't be used for an LDAP bind |
| Admin's password passes through the web app | **No**, with SSO it's typed at Microsoft | **Yes, at every login.** A compromised web app can collect admin passwords |
| What's kept during the session | A short-lived ticket signed by the broker | The admin's password, so each request can bind again |
| Who decides what the admin may do | Active Directory, using the admin's own permissions | Same |
| Audit trail on the DC | Shows the admin as the actor | Same |

The key benefit is the first two rows: SSO for admins, and admin passwords never pass through the web tier.

## The trade-offs

- **The broker is a tier 0 component.** To get a logon for someone else, it runs as `LocalSystem` on the DC. A bug in how it
  verifies sign-ins could let an attacker act as anyone. So that code is deliberately strict: signature, tenant, audience,
  expiry, nonce, `onprem_sid` mapping, MFA and recent sign-in for sensitive actions, an AD group that gates console access,
  and a hard deny list (the built-in Administrator, `krbtgt` and similar).
- **Entra ID becomes a path to on-premises admin.** If your admins sign in with Entra, whoever controls an admin's Entra
  sign-in controls that admin in SHIP. With Entra Connect you're usually coupled this way already, but it makes
  phishing-resistant MFA and Conditional Access on admin accounts important.
- **Verified on Windows Server 2025.** Running as SYSTEM on a DC, the broker gets a full impersonation token for a user by S4U, and LDAP connections it opens while impersonating are seen by AD as that user, both via `localhost` and the DC's own name. No delegation settings are needed. Members of *Protected Users* still have to be tested.
- **It's Active Directory only.** S4U is a Windows feature. In Direct LDAP mode (Samba AD, OpenLDAP) the console binds with
  the admin's password, and asks for it when the console is opened.

## When an admin signs in with a password instead

If an admin signs in to SHIP with their AD password in broker mode, the broker validates it and uses that logon directly. S4U
is what makes sign-in *without* a password possible; it isn't needed when one is given.
