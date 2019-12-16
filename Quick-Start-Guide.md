# Basic Configuration

After you have built or downloaded the tool, it is recommended to set up its local configuration file "LocalConfig.txt". It basically contains environment information about your computer.

It is recommended, but not mandatory, to change the "indexTemp" processing folder, "default" value uses the user's temporary directory. Put it on a volume different of your operating system volume, not monitored by antivirus, system indexing or restoring. Using a SSD disk is highly recommended, if you configure it on a SSD, enable "indexTempOnSSD".

Optionally, you may want to configure "kffDb", where the hash index database will be stored. It is a full path to "kff.db" file, that will be created when you import a NIST NSRL hash database (https://www.nist.gov/itl/ssd/software-quality-group/national-software-reference-library-nsrl). To import NSRL hashes, after you have configured "kffDb", downloaded and decompressed NSRL zip file, use the following command:

`iped.exe -importkff NSRLFile.txt_parent`

where NSRLFile.txt_parent is the parent folder of NSRLFile.txt file. On Linux systems, use `java -jar iped.jar` instead of `iped.exe`.