# Container Expansion

The tool is able to expand recursivelly dozens of container formats, including all compressed formats supported by Apache Tika. Other container formats are supported. The 'expandContainers' option in 'IPEDConfig.txt' file controls this behaviour. Bellow is a summary (not up to date) list of supported formats:

```
Compressed: ZIP, RAR, TAR, 7Z, AR, JAR, GZIP, BZIP, BZIP2, XZ, CPIO, UNIX-DUMP
Mail formats: DBX, PST, OST, MSG, MBOX, EML
Documents: MS OFFICE, RTF, PDF, HTML
Other: ISO, SQLITE, MDB, EDB, OLE2
```

The conf/CategoriesToExpand.txt configuration file controls the categories that will be expanded or not. You can comment or uncomment categories to be expanded in that file.