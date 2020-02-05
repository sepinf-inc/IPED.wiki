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

# Report Creation

To generate a report with bookmarked data, you have to click on the options button (or right click anywhere on the items table) and click on the last option _**Create Indexed Report**_.

You have to select the bookmarks you want to include in the report. For each selected bookmark, it is possible to check the _ThumbsOnly_ checkbox, so only image or video thumbnails will be exported to the report, the raw file content will not. It is useful when you have huge amounts of images or videos to report.

By default, the tool automatically exports email and chat attachments. You can disable that behaviour, so only bookmarked attachments will be exported.

You must configure the output folder where the report will be generated. It must not exist or must be an empty folder.

Optionally, you can provide a keyword list you used during the analysis, so it will be included in the report.

You must fill in case information, like case number, examiner name, requester name, evidence description... You can manually fill in that information or you can load it from a json file. The json file format can be seen in the example bellow:

```
{
reportNumber:"001/2019",
reportDate:"12/12/2019",
reportTitle:"Computer Forensic Examination",
examiners:["Luis Filipe da Cruz Nassif"],
caseNumber:"Case number 001",
requestForm:"Letter 001/2019",
requestDate:"01/12/2019",
requester:"Prosecutor John",
labCaseNumber:"001/2019",
labCaseDate:"01/12/2019",
evidences:[{id:"1",desc:"Computer 001"},{id:"2",desc:"External hard disk 001"},{id:"3",desc:"Thumbdrive 002"}]
}
```

Finally, just click on _Create_ button. It will generate a HTML report with selected bookmarks and a portable case with the items included in those bookmarks, so you can send the portable case to the report requester.

He/She will be able to open the case and view analysed data the same way the examiner or investigator did. It will be possible to do keyword searches on the portable case and perform additional analysis too.

