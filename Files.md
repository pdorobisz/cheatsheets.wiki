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

`xmlstartlet` can be used to extract data from XML file. It uses XSLT internally to transform given XML file.
```bash
# converting following XML file to csv (use secondary address only when primary one doesn't exist):
# <users>
#   <user>
#     <firstName>John</firstName>
#     <lastName>Smith</lastName>
#     <addresses>
#       <address type="primary">
#         <town>London</town>
#      </address>
#       <address type="secondary">
#         <town>Oxford</town>
#       </address>
#     </addresses>
#   </user>
# </users>
xmlstarlet sel -t -m /users/user -o '"' -v 'firstName' -o '","' -v 'lastName' -o '",' --if 'addresses/address[@type="primary"]' -m 'addresses/address[@type="primary"][1]' -o '"' -v town -o '"' -b --else -m 'addresses/address[@type="secondary"][1]' -o '"' -v town -o '"' -b -b -n test.xml

# use -C to display generated XSLT
xmlstarlet sel -C -t -m /users/user -v 'firstName'
```

### Json files

Example file:

```json
{
  "tasks": [
    {
      "name": "task1"
    },
    {
      "name": "task2"
    }
  ]
}
```

```bash
# extract all task names from above file
jq '.tasks[].name' file.json

# pretty-print file
jq '.' file.json
cat file.json|jq
```
