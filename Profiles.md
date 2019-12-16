The tool comes with some pre built-in profiles. Each profile has different options enabled or disabled in _IPEDConfig.txt_ and other advanced configuration files. You can specify a processing profile running:

`iped.exe -d image.dd -o output -profile profile`

If you does not specify a profile, the default one will be used. Bellow there is a summary of the built-in profiles.

### default

Default features are enabled, like hash computation, signature analysis, container expansion, file indexing, thumbnail generation and regex scanning. Data carving is not enabled. File slacks and unallocated space are not processed. Although, file recovery based on file system tables is done.

### forensic

All features enabled in default profile, plus data carving, file slack and unallocated space processing. NSRL hash database lookup is also enabled, you need to configure NSRL hash index database, refer to [NIST NSRL Importing](https://github.com/lfcnassif/IPED/wiki/Beginner's-Start-Guide#nist-nsrl-importing-optional)

### pedo

All features of forensic are enabled, plus nudity detection, photoDNA (if you are law enforcement, contact sepinf.inc@dpf.gov.br), [child porn hash database](https://github.com/lfcnassif/IPED/wiki/Child-porn-hash-database) lookup, child porn hash database based data carving and emule known.met carving. Data carving for videos is also enhanced.

### fastmode

Fastest processing mode to be used at crime scenes to preview data. All features that need access to file content are disabled, like hash computation, signature analysis, indexing, carving, regex scanning, thumbnail generation. It basically does ls on file system tree. But files are still categorized based on extension, you can preview file content, browse file system tree, use the image gallery and apply filters based on any file metadata, like name, path, size or mac times.

### triage

Like the fastmode, but index file content of some file formats (office, pdf, html, emails, txt...) in common user directories. So you can do some index searches in triage scenarios. Time to finish processing is very unpredictable, depends a lot on user data volume. This profile is considered experimental to be used in the field, still unstable when executed in computers with limited resources.

### blind

Profile for automatic data extraction. It automatically extracts data from an evidence, generates a HTML report and a portable case with file categories configured in _profiles/lang/blind/conf/CategoriesToExport.txt_ OR files containing keywords or regexes defined in _profiles/lang/blind/conf/KeywordsToExport.txt_