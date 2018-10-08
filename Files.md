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

## Text files

```bash
# detect encoding
file file.txt

# convert encoding from UTF-16 to UTF-8 (supported encodings: iconv -l)
iconv -f UTF-16 -t UTF-8 file.txt
```

### XML files

```bash
# format xml file
xmllint --format file.xml

# format from std input
xmllint --format -
```