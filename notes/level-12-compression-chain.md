# Level 12 → 13: compression chain

`data.txt` is a hex dump of a file that has been compressed several times.

## Approach

```bash
mkdir /tmp/<dir>          # mktemp -d is the safer choice
cp data.txt /tmp/<dir>
cd /tmp/<dir>
xxd -r data.txt > data
file data                 # identify the layer, then unpack and repeat
```

| `file` reports | Unpack with |
|---|---|
| gzip compressed data | `mv data data.gz && gzip -d data.gz` |
| bzip2 compressed data | `mv data data.bz2 && bzip2 -d data.bz2` |
| POSIX tar archive | `tar xf data` |
| ASCII text | done |

## Mistakes worth remembering

- The command is `xxd`, not `xdd`.
- `mv data > file.gz` is not a rename; drop the `>`.
- Extensions don't tell you the file type. Check with `file` every time.
