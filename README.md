# Linux practice: OverTheWire Bandit

My notes and screenshots from working through [Bandit](https://overthewire.org/wargames/bandit/), as groundwork for cloud security.

**Progress:** levels 0 → 21 done. Next: 21 → 22.

| Level | Topic | Screenshots |
|---|---|---|
| 0 → 1 | Reading a file | [view](proofs/level-00-01) |
| 1 → 2 | Filename starting with `-` | [view](proofs/level-01-02) |
| 2 → 3 | Spaces in filenames | [view](proofs/level-02-03) |
| 3 → 4 | Hidden files | [view](proofs/level-03-04) |
| 4 → 5 | Finding the readable file | [view](proofs/level-04-05) |
| 5 → 6 | `find` by size | [view](proofs/level-05-06) |
| 6 → 7 | `find` by owner, group and size | [view](proofs/level-06-07) |
| 7 → 8 | Searching inside a file | [view](proofs/level-07-08) |
| 8 → 9 | `sort` and `uniq` | [view](proofs/level-08-09) |
| 9 → 10 | `strings` and `grep` | [view](proofs/level-09-10) |
| 10 → 11 | Base64 | [view](proofs/level-10-11) |
| 11 → 12 | ROT13 with `tr` | [view](proofs/level-11-12) |
| 12 → 13 | [Hex dumps and compression](notes/level-12-compression-chain.md) | [view](proofs/level-12-13) |
| 13 → 14 | SSH key authentication | [view](proofs/level-13-14) |
| 14 → 15 | Local service over `telnet` | [view](proofs/level-14-15) |
| 15 → 16 | TLS with `ncat --ssl` | [view](proofs/level-15-16) |
| 16 → 17 | Port scan with `nmap`, then `ncat --ssl` | [view](proofs/level-16-17) |
| 17 → 18 | Comparing files with `diff` | [view](proofs/level-17-18) |
| 18 → 19 | Running `/bin/sh` over `ssh` to skip a `.bashrc` logout | [view](proofs/level-18-19) |
| 19 → 20 | Setuid binary | [view](proofs/level-19-20) |
| 20 → 21 | Local listener with `nc` and `suconnect` | [view](proofs/level-20-21) |

## Notes

- [Command reference](notes/command-reference.md)
- [Level 12: compression chain](notes/level-12-compression-chain.md)

Passwords are masked, following the wargame's request not to publish them.
