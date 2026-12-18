# Connection modes

SHIP can reach your directory in two ways. Both share the same directory code, so features work the same in each.

| | **Broker mode** | **Direct LDAP mode** |
|---|---|---|
| Directories | Microsoft Active Directory | Active Directory, Samba AD, OpenLDAP (more later) |
| Installed on the DC | A small Windows service | Nothing |
| Credential stored by SHIP | **None** | One least-privilege service account password |
| Forgot password | Broker resets with a delegated gMSA after its own one-time code check | Portal resets with the service account after a one-time code check |
| Admin console | Acts as the signed-in admin (S4U), so admins can sign in with Entra ID | Binds as the signed-in admin with their directory password |
| Admins can sign in with SSO for the admin console | Yes | SSO for the portal, plus a password prompt when opening the admin console |
| If the portal is compromised | Attacker can only make requests that still need proof | Attacker gets the service account: password resets for ordinary users in its OUs |

**Recommendation:** use broker mode with Active Directory if you can install a service on a DC. Use Direct LDAP mode for Samba,
OpenLDAP, or when installing software on the DC isn't an option.

## Direct LDAP mode details

### The service account

The setup wizard can create it for you, or you can bring your own. It needs only:

- read access to users and groups in the OUs SHIP manages
- the right to reset passwords in those OUs
- the right to create users in the registration OU (only if self-registration is on)
- write access to the profile attributes users may edit themselves (only if they can't write them on their own)

On Active Directory and Samba AD the wizard can create the account and delegate these rights on the OUs you pick. On OpenLDAP
the wizard creates the account and shows the ACL lines to add to `cn=config`, because ACL layout differs a lot between
installations.

Because of how AD protects privileged accounts (AdminSDHolder), delegated reset rights never apply to Domain Admins and other
protected accounts. So in Direct LDAP mode **admins can't use forgot-password self-service**. That's deliberate.

### Where the password lives

- As a Docker secret: set `Ship__Directory__BindPasswordFile=/run/secrets/ship_ldap_password`, or
- entered in the setup wizard and saved to `/config/keys` with mode `0600`.

It's never written to the settings file, logs or exports.

### Directory differences SHIP handles

| | Active Directory / Samba AD | OpenLDAP |
|---|---|---|
| Login name | `sAMAccountName`, `userPrincipalName` | `uid` |
| User object | `user` | `inetOrgPerson` |
| Set a password | `unicodePwd` over LDAPS or StartTLS | Password Modify extended operation (RFC 3062) |
| Disable / lockout | `userAccountControl`, `lockoutTime` | `pwdAccountLockedTime` (ppolicy) |
| Group membership | `member` | `member` (groupOfNames) or `memberUid` (posixGroup) |

Each directory type is a preset, and attribute names can be overridden for unusual schemas.
