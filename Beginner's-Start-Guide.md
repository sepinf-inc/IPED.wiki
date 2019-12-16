If you are on a Linux system, please first refer to the [Linux section](https://github.com/lfcnassif/IPED/wiki/Linux). After that, use `java -jar iped.jar` instead of `iped.exe` for all commands bellow.

# Basic Configuration (optional)

After you have built or downloaded the tool, it is recommended to set up its local configuration file _LocalConfig.txt_. It basically contains environment information about your computer.

It is recommended, but not mandatory, to change the temporary processing folder:

`indexTemp = default`

_default_ value uses the user's temporary directory. If you use \ (backslash), you need to quote it with another backslash.

Put it on a volume different of your operating system volume, not monitored by antivirus, system indexing or restoring. Using a SSD disk is highly recommended, if you configure it on a SSD, enable _indexTempOnSSD_ option.

## NIST NSRL Importing (optional)

Optionally, you may want to configure _kffDb_, where the hash index database will be stored. It is a full path to kff.db file, that will be created when you import a [NIST NSRL hash database](https://www.nist.gov/itl/ssd/software-quality-group/national-software-reference-library-nsrl/nsrl-download/current-rds). To import NSRL hashes, after you have configured _kffDb_, downloaded and decompressed NSRL zip file, use the following command:

`iped.exe -importkff NSRLFile.txt_parent`

where _NSRLFile.txt_parent_ is the parent folder of NSRLFile.txt file.

# Starting a new case

To start a new case with the default processing options, simply run:

`iped.exe -d image.dd -o output`

where _image.dd_ is the full path to the forensic image you want to process and _output_ is the folder where the case will be created. It must not exists or must be an empty folder.

Currently the following image formats are supported: dd/raw, e01, aff, iso, vhd, vmdk, ad1. UFDR reports are also supported.

After the case is processed, you can open the _IPEDSearchApp.exe_ program located inside the _output_ folder to start the case analysis.

## Timezone

If you are going to process an image with a FAT file system from (used at) a different timezone, you have to specify its timezone:

`iped.exe -d image.dd -tz GMT-3 -o output`

If unspecified, local system timezone is applied.

## Additional commands

If you want to use an alias for the image name:

`iped.exe -d image.dd -dname alias -o output`

If you want to add more than one image at the same time:

`iped.exe -d image1.dd -d image2.dd -o output`

If you want to add an image to an existing case:

`iped.exe -d image1.dd -o output --append`

where _output_ is the folder path to the existing case.

# Processing options

All the main processing options can be found in the _IPEDConfig.txt_ file. For example, you can enable or disable hash computation, hash lookup, signature analysis, container expansion, data carving, indexing, regex search, OCR...

Please refer to the comments inside _IPEDConfig.txt_ file, they describe each processing option. There are many of them to describe in a quick start guide.

## Profiles

The tool comes with some pre built-in profiles. Each profile has different options enabled or disabled in _IPEDConfig.txt_ and other advanced configuration files. You can specify a processing profile by:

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