# FAQ

### Why not just encrypt the service account password?

Because the key has to be somewhere the app can read it. PWM, for example, stores its LDAP proxy password encrypted, but the key
is in the same configuration file. Anyone who can read the file (or one of its automatic backups) can decrypt it.

### Couldn't the password live only in memory, inside a compiled binary?

It's a natural idea, but it doesn't stop the attacker who matters. Anything a process can use without a human present, someone
with root on the same machine can use too. Root can read process memory, attach a debugger, dump the heap, replace the binary,
or simply call the app's own API and let it use the secret for them. Obfuscation only moves the key.

Real isolation needs hardware, such as a key sealed in a TPM or a secure enclave, and typical NAS and small-server hardware
doesn't offer that in a usable way. SHIP's answer is to **remove** the powerful credential from the web host (broker mode)
rather than try to hide it.

### Is there still any secret in the container?

Yes, but none that can change your directory:

- ASP.NET data protection keys, which encrypt cookies
- the portal's channel certificate key, which lets the portal prove itself to the broker

Both are in `/config/keys` (mode `0700`). Someone who steals them can pretend to be the portal *to the broker*, but every request
still needs proof from a real user. See [[Security Model]].

### How does the broker know it's talking to my SHIP and not an attacker?

Certificate pinning in both directions, set up by a one-time pairing code, and the broker only ever connects out. See
[Security Model: is this really our SHIP portal?](Security-Model#1-is-this-really-our-ship-portal).

### What stops someone from telling the broker "I'm the admin"?

The broker ignores who the portal *says* the user is. Every request needs proof the portal can't make: a token signed by
Microsoft, a password the broker checks itself, a one-time code the broker generated, or a session ticket signed by the broker.
See [Security Model: is this really the person they claim to be?](Security-Model#2-is-this-really-the-person-they-claim-to-be).

### Does the broker need Domain Admin rights?

The broker runs as `LocalSystem` on the DC so it can act as signed-in users (see [[Admin Actions and S4U]]). It doesn't use an
all-powerful account of its own: admin actions run with the admin's own permissions, and forgot-password resets use a gMSA that
can only reset passwords in the OUs you choose.

### Can forgot-password reset a Domain Admin's password?

No. Delegated reset rights never apply to AD's protected accounts, and that's intentional. Admins can change their own password
when signed in, and admins can reset other admins from the console if their AD permissions allow it.

### Does SHIP work without Microsoft Entra ID?

Yes. Users and admins can sign in with their directory password. Entra ID sign-in is optional and adds SSO, MFA and passkeys.

### Can I embed SHIP in Organizr or another dashboard?

Yes. Set `Ship__Hosting__FrameAncestors__0=https://your-dashboard.example.com` and SHIP will allow that site to frame it.

### Why does the channel need its own port?

So it can never be reached through your public reverse proxy, and so the broker can't reach the website. Each port only serves
its own purpose.
