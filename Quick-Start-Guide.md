# Basic Configuration (optional)

After you have built or downloaded the tool, it is recommended to set up its local configuration file _LocalConfig.txt_. It basically contains environment information about your computer.

It is recommended, but not mandatory, to change the temporary processing folder:

`indexTemp = default`

_default_ value uses the user's temporary directory. Put it on a volume different of your operating system volume, not monitored by antivirus, system indexing or restoring. Using a SSD disk is highly recommended, if you configure it on a SSD, enable _indexTempOnSSD_ option.

## NIST NSRL Import

Optionally, you may want to configure _kffDb_, where the hash index database will be stored. It is a full path to kff.db file, that will be created when you import a [NIST NSRL hash database](https://www.nist.gov/itl/ssd/software-quality-group/national-software-reference-library-nsrl/nsrl-download/current-rds). To import NSRL hashes, after you have configured _kffDb_, downloaded and decompressed NSRL zip file, use the following command:

`iped.exe -importkff NSRLFile.txt_parent`

where _NSRLFile.txt_parent_ is the parent folder of NSRLFile.txt file. On Linux systems, use `java -jar iped.jar` instead of `iped.exe`.

# Starting a new case

To start a new case with the default processing options, simply run:

`iped.exe -d image.dd -o output_folder`

where _image.dd_ is the full path to the forensic image you want to process and _output_folder_ is the folder where the case will be created. It must not exists or must be an empty folder.

After the case is processed, you can open the _IPEDSearchApp.exe_ program located inside the _output_folder_ to start the case analysis.

# Additional commands

If you want to use an alias for the image name:

`iped.exe -d image.dd -dname alias -o output_folder`

If you want to add more than one image at the same time:

`iped.exe -d image1.dd -d image2.dd -o output_folder`

If you want to add an image to an existing case:

`iped.exe -d image1.dd -o output_folder --append`

where _output_folder_ is the path to the existing case.