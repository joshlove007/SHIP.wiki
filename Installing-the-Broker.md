# Installing the broker

The broker is a single self-contained `ship-broker.exe` (no .NET install needed) that runs as a Windows service on a domain
controller. It connects **out** to the SHIP portal, so the DC needs no new inbound firewall rule.

> **Coming soon:** the setup wizard will install the broker for you over WinRM, using domain admin credentials that it keeps
> in memory only for the install. If WinRM isn't reachable it will show the same steps as a one-line PowerShell command.
> Until then, install it by hand as below.

## 1. Make the channel port reachable from the DC

The portal listens for the broker on container port `8443` (TLS). Publish it to a port the DC can reach on your LAN, and
**don't** route it through your reverse proxy.

```yaml
services:
  ship:
    image: joshlove007/ship:latest
    ports:
      - "8091:8080"   # website: behind your reverse proxy
      - "8443:8443"   # broker channel: LAN only
```

## 2. Get the broker

Open the [CI runs for pushes to `main`](https://github.com/joshlove007/SHIP/actions/workflows/ci.yml?query=branch%3Amain+event%3Apush),
pick the latest successful one, and download the `ship-broker-win-x64` artifact. Only `main` pushes publish it, so it's always
reviewed, merged code. **Never install a broker built from a pull request or a fork**: it runs as `LocalSystem` on your domain
controller. Signed releases will replace this step.

## 3. Install the service

In an elevated PowerShell window on the DC:

```powershell
$dir = "$env:ProgramFiles\SHIP Broker"
New-Item -ItemType Directory -Path $dir -Force | Out-Null
Copy-Item .\ship-broker.exe $dir -Force
New-Service -Name 'SHIP Broker' -BinaryPathName "`"$dir\ship-broker.exe`"" -DisplayName 'SHIP Broker' `
    -Description 'Performs directory changes for the SHIP portal after verifying the requester.' -StartupType Automatic
sc.exe failure 'SHIP Broker' reset= 86400 actions= restart/5000/restart/30000/restart/60000 | Out-Null
```

## 4. Pair it with the portal

1. Read the setup code from the container log: `docker logs ship`.
2. Open `https://<your SHIP site>/setup` and enter the code.
3. Enter the address the DC uses to reach the channel port, for example `wss://192.168.1.10:8443/broker/channel`, and create
   the pairing command.
4. Run the command on the DC, then start the service:

```powershell
& "$env:ProgramFiles\SHIP Broker\ship-broker.exe" enroll SHIP1.eyJ1cmwiOi...
Start-Service 'SHIP Broker'
```

The setup page shows **Connected** with the DC's name within a few seconds.

### What pairing does

- Creates a key pair in the DC's machine key store, **marked non-exportable**, with a self-signed certificate
  (`LocalMachine\My`, friendly name *SHIP Broker channel*).
- Connects to the portal and checks its certificate against the fingerprint in the command before sending anything.
- Presents the one-time code; the portal then pins the broker's certificate.
- Saves the portal address and fingerprint (nothing secret) to `C:\ProgramData\SHIP Broker\broker.json`.

It's safe to run the same command again if pairing was interrupted.

## Troubleshooting

| Symptom | Cause |
|---|---|
| `Pairing failed: ... 403` | The command was already used by a different broker, is older than 30 minutes, or a newer one was created. Create a new one. |
| `The remote certificate is invalid` | The address reaches something other than this SHIP portal. Check the host and port. |
| Setup page never shows *Connected* | Check the Windows **Application** event log (source *SHIP Broker*) and that the service is running. |

To move the broker to a different portal, run `enroll` with a new command. To pair a different broker with the portal, delete
`broker.json` from the portal's config folder and restart the container (an admin option in the UI will replace this).

## Event log

The broker writes to the Windows **Application** log under the source **SHIP Broker**. Sign-ins and refusals are recorded
here so you have an audit trail on the DC itself.

| Event ID | Meaning |
|---|---|
| 1001 | Sign-in succeeded |
| 1002 | Sign-in refused (the reason is in the text: no such user, wrong password, account not allowed) |
| 1003 | Sign-in throttled after repeated attempts for one account |
| 1004 | Windows refused a logon for a specific reason (expired, locked out, disabled, logon hours) |
| 1005 / 1006 / 1007 | Password changed / password change refused / Windows refused a password change |
| 2001 | Connected to the SHIP portal |
| 2002 to 2006 | Channel problems (portal not reading answers, overload, unexpected or rejected requests) |
| 3001 to 3005 | Service problems (unsafe settings folder, not paired, certificate missing, portal unreachable, reconnecting) |

Wrong passwords, unknown users and disallowed accounts all look the same to the person signing in, and every failed attempt
takes at least 3.5 seconds, so SHIP can't be used to find out which usernames exist. The event log tells the admin exactly
what happened.

## Accounts that can't sign in through SHIP

The built-in **Administrator**, **Guest** and **krbtgt** accounts, computer accounts and disabled accounts are always
refused. Use a named admin account instead.
