# Security model

The broker has to answer two different questions before it does anything:

1. **Is this really our SHIP portal?**
2. **Is the person behind this request really who they say they are?**

SHIP answers them separately, and that separation is the core of the design: the portal being genuine is never treated as
proof of *who the user is*.

## 1. Is this really our SHIP portal?

| Protection | What it stops |
|---|---|
| **The broker has no listening port.** It makes a single outbound connection to the address in the pairing command you ran on the DC. | Nobody on the network can connect to the broker at all. |
| **The broker pins the portal's certificate.** The pairing command contains the SHA-256 fingerprint of the portal's certificate. Every TLS handshake must prove possession of the matching private key. | Look-alike servers, a man in the middle on the LAN, a hijacked DNS name. |
| **The portal pins the broker's certificate.** A broker is trusted only after presenting a one-time pairing code (valid 30 minutes, single use). | A rogue "broker" connecting to the portal to receive user requests. |
| **Pairing codes are hard to obtain.** Before any broker is paired, the setup page is unlocked by a code that is only printed in the container log. | Strangers pairing their own broker during first-time setup. |
| **Every request has an id and an expiry.** The broker rejects duplicates and anything stale or dated in the future. | Replaying a captured request later. |
| **The broker channel has its own port.** That port serves nothing else, and the website port refuses the channel path. | Reaching the channel through the public reverse proxy. |

To talk to the broker, an attacker needs the portal's private key (in `/config/keys`). In practice that means they have
already compromised the portal or its host. Section 3 covers what they can do then.

## 2. Is this really the person they claim to be?

**The broker never takes the portal's word for who the user is.** A request that only says *"I'm the admin, reset this
password"* is rejected. Each request must carry proof the portal can't create on its own:

| Proof | How the broker checks it | Why the portal can't fake it |
|---|---|---|
| **Microsoft Entra ID token** | Downloads Entra's signing keys itself and checks the signature, your tenant, the audience (SHIP's own app registration), expiry, nonce, MFA and how recently the person signed in. Maps the person to their AD account through the `onprem_sid` claim. | Only Microsoft can sign it. |
| **AD password** | Validates it against Active Directory itself. | The portal would need the real password. |
| **One-time code** (forgot password) | The broker generates the code, emails it to the recovery address **stored in AD**, and checks it. | The portal never sees the code it's supposed to know. |
| **Session ticket** (after sign-in) | Signed with the broker's private key, bound to the user's SID and the portal session, short-lived. | The signing key can't be exported from the DC. |

After the proof checks out, **Active Directory has the final say**: admin actions run as the admin's own identity, so they can
only do what that admin could do in ADUC. See [[Admin Actions and S4U]].

## 3. What if the portal itself is compromised?

Assume the worst: an attacker runs code inside the SHIP container. They hold the channel key, so they *can* send requests
to the broker. What they can and can't do:

| They **can't** | They **can** |
|---|---|
| Become an admin out of nothing. There's no credential in the container that can change the directory. | Reuse proof that passes through the portal **while a real admin is using it**, for the few minutes a ticket or token is valid. Short lifetimes and "recent sign-in" checks limit this. |
| Reset someone's password without the one-time code that went to that person's email. | Capture passwords that are **typed into SHIP** while it's compromised. This is why admins should sign in with Entra ID: the password is then typed at Microsoft, not SHIP. |
| Read stored passwords, because there are none. | Trigger reset emails. Those go to the users, not the attacker. |

### Planned: confirm dangerous actions with a passkey

For the most sensitive actions (resetting an admin's password, adding someone to Domain Admins), SHIP will ask for
**per-action passkey confirmation**. The broker creates a challenge describing the exact action, your passkey signs it in
your browser, and the broker verifies the signature. The portal only relays it, so it can't forge your approval or reuse it
for something else.

## 4. What SHIP can't protect against

- **Root on the domain controller, or on whatever hosts it.** If your DC is a virtual machine, anyone who controls the
  hypervisor host can read the DC's disk. No protocol can fix that; keep DCs on hosts you treat as tier 0.
- **A compromised Entra tenant.** If Entra sign-in is used for admins, control of Entra sign-in for an admin is control of
  that admin in SHIP. Protect admin accounts with phishing-resistant MFA and Conditional Access.
- **Direct LDAP mode stores a credential.** That mode trades some of these guarantees for simplicity and wider directory
  support. See [[Connection Modes]].

## Implementation status

Section 1 (pairing, certificate pinning both ways, replay protection, port isolation) is implemented. The proofs in section 2
and the passkey confirmation arrive with the sign-in and admin console work. See [[Roadmap]].
