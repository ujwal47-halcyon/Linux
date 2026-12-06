# Level 13 → 14: SSH key authentication

**1.** Using the private key against `localhost` on the default port 22: wrong port, access denied.

![ssh default port](01-ssh-default-port.png)

**2.** Retrying on port 2220: the server blocks logins from `localhost`.

![localhost blocked](02-localhost-blocked.png)

**3.** Copying the key to Windows with `scp`. Connecting to `localhost` from there fails, and PowerShell has no `chmod`.

![copy key to windows](03-copy-key-to-windows.png)

**4.** Logged in as `bandit14`.

![logged in](04-logged-in.png)

**5.** Reading `/etc/bandit_pass/bandit14`.

![read password file](05-read-password-file.png)

