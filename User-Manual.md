# Container Expansion

The tool is able to expand recursivelly dozens of container formats, including all compressed formats supported by Apache Tika. Other container formats are supported. The 'expandContainers' option in 'IPEDConfig.txt' file controls this behaviour. Bellow is a summary (not up to date) list of supported formats:

```
Compressed: ZIP, RAR, TAR, 7Z, AR, JAR, GZIP, BZIP, BZIP2, XZ, CPIO, UNIX-DUMP
Mail formats: DBX, PST, OST, MSG, MBOX, EML
Documents: MS OFFICE, RTF, PDF, HTML
Other: ISO, SQLITE, MDB, EDB, OLE2
```

The conf/CategoriesToExpand.txt configuration file controls the categories that will be expanded or not. You can comment or uncomment categories to be expanded in that file.

# Regex Scan

IPED has a regex scan module that searches for bult-in or customizable regex patterns in all text extracted after file parsing. Like the data carving module, an unique finite state machine is built with all regex patterns and scanning usually takes only 2% of total processing time. Currently there are regexes for emails, urls, ip addresses, credit card numbers, swift codes, money values, bitcoin and monero wallets.

It is possible to write regex validators, to verify checksums, using javascript to discard false positives found by regexes. For example, there is a validator for bitcoin wallets, resulting in very few false positives.

Regex patterns are configured in conf/RegexConfig.txt file and you can look at conf/regex_validators folder for a regex script validator example.

# Data Carving

Currently IPED is able to recover more than 40 file formats:

`
bmp, emf, gif, png, jpg, cdr, webp, html, pdf, eml, ole2 and derived (doc, xls, ppt, msg, msi, thumbs.db), rar, zip and derived (docx, xlsx, pptx, odt, ods, odp, iwork, xps), wav, wma, cda, midi, avi, wmv, mp4, 3gp, mov, flv, mpg, shareh.dat, sharel.dat, known.met, vcard, kml, gpx, index.dat and sqlite
`

IPED has its own data carving engine written from scratch. It builds one unique finite state machine with all configured signatures. That algorithm is used by spell checkers to search in huge dictionaries. So it does not matter the number of signatures configured to search for, it will take the same time to search for 10 or 1000 file signatures. The time complexity is proportional to the amount of data scanned and number of signatures found, and not searched for.

It is so fast that all bytes are scanned, not only in cluster boundaries, so the tool is able to recover files contained in other files in the past, for example in odd offsets. Usually the data carving module takes less than 10% of total processing time. Of course processing of recovered files itself will take longer.

It is possible to configure new carvers in conf/CarverConfig.xml file using headers, footers and header offset position to get file length. It is also possible to write advanced carvers using javascript, with custom rules for file size calculation and validation.