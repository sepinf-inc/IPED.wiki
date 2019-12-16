# Basic Configuration (optional)

After you have built or downloaded the tool, it is recommended to set up its local configuration file "LocalConfig.txt". It basically contains environment information about your computer.

It is recommended, but not mandatory, to change the temporary processing folder:

`indexTemp = default`

**default** value uses the user's temporary directory. Put it on a volume different of your operating system volume, not monitored by antivirus, system indexing or restoring. Using a SSD disk is highly recommended, if you configure it on a SSD, enable **indexTempOnSSD** option.

# NIST NSRL Impport (optional)

Optionally, you may want to configure "kffDb", where the hash index database will be stored. It is a full path to "kff.db" file, that will be created when you import a NIST NSRL hash database (https://www.nist.gov/itl/ssd/software-quality-group/national-software-reference-library-nsrl). To import NSRL hashes, after you have configured "kffDb", downloaded and decompressed NSRL zip file, use the following command:

`iped.exe -importkff NSRLFile.txt_parent`

where NSRLFile.txt_parent is the parent folder of NSRLFile.txt file. On Linux systems, use `java -jar iped.jar` instead of `iped.exe`.

# Starting a new case

To start a new case with the default processing options, simply run:

`iped.exe -d image.dd -o output_folder`

where **image.dd** is the full path to the forensic image you want to process and **output_folder** is the folder where the case will be created. It must not exists or must be an empty folder.

After the case is processed, you can open the **IPEDSearchApp.exe** located inside the **output_folder** to start the case analysis.

# Additional commands

If you want to use an alias for the image name:

`iped.exe -d image.dd -dname alias -o output_folder`

If you want to add more than one image at the same time:

`iped.exe -d image1.dd -d image2.dd -o output_folder`

If you want to add an image to an existing case:

`iped.exe -d image1.dd -o output_folder --append`

where **output_folder** is the path to the existing case.