# Level 6 → 7: `find` by owner, group and size

**1.** A first look around `/home`, which did not lead to the answer.

![exploring home](01-exploring-home.png)

**2.** `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null` locates the password file.

![find by owner](02-find-by-owner.png)

