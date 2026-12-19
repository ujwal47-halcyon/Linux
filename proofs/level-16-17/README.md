# Level 16 → 17: Finding the right port

**1.** `nmap -sV -T5 -p 31000-32000` with no target scans nothing. Adding `localhost` finds five open ports. Only 31790 is an SSL service that isn't echo.

![nmap port scan](01-nmap-port-scan.png)

**2.** `ncat --ssl localhost:31790` fails because host and port are separate arguments. `ncat --ssl localhost 31790` accepts the current password and returns a private key. Password and key are masked.

![ncat ssl private key](02-ncat-ssl-private-key.png)

**3.** Saving the key to `/tmp/level17/sshkey` and setting `chmod 400`.

![save key and chmod](03-save-key-and-chmod.png)

**4.** The key I loaded on Windows fails with `error in libcrypto: unsupported`, so I copy the file straight from the server with `scp`.

![scp key to windows](04-scp-key-to-windows.png)

**5.** Logged in as `bandit17` with `ssh -i ~/key1.key -p 2220`.

![logged in as bandit17](05-logged-in-bandit17.png)
