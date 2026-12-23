# Level 18 → 19: Bypassing a `.bashrc` logout

**1.** A normal login as `bandit18` prints "Byebye !" and closes the connection, because `.bashrc` logs the user out. Passing a command to `ssh` skips the interactive shell: `ssh bandit18@bandit.labs.overthewire.org -p 2220 -t /bin/sh` opens `/bin/sh` directly. `ls` shows `readme`, and `cat readme` prints the bandit19 password (masked).

![readme via sh](01-readme-via-sh.png)
