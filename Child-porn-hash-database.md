Currently IPED supports a specific child porn hash database format of another software called LED, also developed in Brazilian Federal Police, used to triage data in the field.

The database is built by one or more of txt files stored inside a directory. Each txt file, named as you want, should contain one line of information about each file in the database. Each line contains different hash values and other file info, separated by " *" (without the quotes), as follows:

MD5 *MD5(first 64K) *Edonkey *SHA1 *MD5(first 512bytes) *FileSize *FileName *MD5(first 1MB) *SHA256