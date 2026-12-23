# Level 19 → 20: Setuid binary

**1.** The home directory has a setuid binary, `bandit20-do`, which runs a command as `bandit20`. Running `./bandit20-do cat /etc/bandit_pass/bandit20` reads the next password, which only `bandit20` can normally read (masked).

![setuid binary](01-setuid-binary.png)
