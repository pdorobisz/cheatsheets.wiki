# Files

## Byte content

```bash
# byte content (first column is offset in the file for the first byte in line)
hexdump file

# bytes and ASCII characters
hexdump -C file

# first 16 bytes
hexdump -n 16 file

# bytes starting from 16th byte
hexdump -s 16 file
```