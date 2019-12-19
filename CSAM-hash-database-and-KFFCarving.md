Currently IPED supports a specific child porn hash database format of another software called LED, also developed in Brazilian Federal Police, used to triage data in the field.

The database is built by one or more of txt files stored inside a directory. Each txt file, named as you want, should contain one line of information about each file in the database. Each line contains different hash values and other file info, separated by " *" (1 space and 1 star, without the quotes), as follows:

`MD5 *MD5_first_64K *Edonkey *SHA1 *MD5_first_512 *FileSize *FileName *MD5_first_1MB *SHA256`

* MD5_first_64K is the md5 of the first 64KB of the file
* MD5_first_512 is the md5 of the first 512 bytes of the file
* MD5_first_1MB is the md5 of the first 1MB of the file

Those partial hashes are used by LED software for fast hash lookup at crime scenes, without the need to compute full file hashes.

Those partial hashes are used by IPED for the hash based data carving, thanks to its author Wladimir Leite, enabled with _enableKFFCarving_ option in _IPEDConfig.txt_. Basically, IPED scans unallocated space, computing hashes of blocks of 512 bytes at sector boundaries. When a block hash matches some MD5_first_512 into the database, the hash of the next 64KB block is computed. If it matches a MD5_first_64K into the database, the hash of the 1MB block is computed if the file size stored in the database is greater than 1MB. If it also matches or if file size is less than 1MB, IPED uses the file size info stored in the database to carve the file.

This technique allows recovering of file formats not recovered by the default data carving module, if the file is present in the database. Furthermore, it allows recovering of partially overwritten files, that had their footer overwritten for example, what is not done by the default carving module by default.