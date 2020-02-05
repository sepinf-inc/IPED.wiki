To import a [NIST NSRL hash database](https://www.nist.gov/itl/ssd/software-quality-group/national-software-reference-library-nsrl/nsrl-download/current-rds), first you must configure, in the _**LocalConfig.txt**_ file, the _kffDb_ option, where the hash index database will be stored. It is a full path to _kff.db_ file that will be created when you import the database. To import NSRL hashes, download and decompress the NSRL zip file, then use the following command:

`iped.exe -importkff NSRLFile_parent`

where _NSRLFile_parent_ is the parent folder of NSRLFile.txt file.

You should configure the _conf/KFFTaskConfig.txt_ file, where programs that will receive **alert** status should be listed. All other programs not listed will receive **ignore** status.