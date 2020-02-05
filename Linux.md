# Dependencies

Currently, to use IPED on a Linux system, it is needed to compile The Sleuthkit Library with Java support. The following fork is suggested, but not mandatory: https://github.com/lfcnassif/sleuthkit-APFS. It is based on sleuthkit-4.6.5, with APFS support integrated, fixes of sleuthkit-4.6.6 back ported, and some optimization patches used by IPED already applied.

After compilation it should generate a bindings/java/dist/sleuthkit-4.6.5.jar artifact. Its path must be configured in 'tskJarPath' parameter in IPED LocalConfig.txt file.