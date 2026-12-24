# Level 20 → 21: Local listener and `suconnect`

`suconnect` connects to a port on localhost. If the other side sends the current password, it sends back the next one. So I need my own listener.

**1.** First attempts: `./suconnect 8888` says "Could not connect" because nothing listens. Starting `echo <password> | nc -l localhost -p 8888 &` in the background exits at once with the `nc` usage text, so that syntax doesn't work here. Switching to port 9999 with `nc -lvp 9999` in a second session, then `./suconnect 9999` prints "Password matches, sending next password". Passwords are masked.

![suconnect side](01-suconnect-side.png)

**2.** The listener session: it receives the connection from `suconnect`. The first line is the password I sent from the first session, and the second line is the password for `bandit21` (both masked).

![listener side](02-listener-side.png)
