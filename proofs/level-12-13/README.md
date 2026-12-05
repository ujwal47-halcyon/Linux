# Level 12 → 13: Hex dump and repeated compression

**1.** Work in `/tmp`, reverse the dump with `xxd -r`, then unpack the first gzip layer.

![hexdump gzip](01-hexdump-gzip.png)

**2.** Alternating bzip2, gzip and tar layers, checking each with `file`.

![bzip2 tar](02-bzip2-tar.png)

**3.** The last layers, ending in ASCII text.

![final layers](03-final-layers.png)

**4.** The final file opened in `nano`.

![result](04-result.png)

