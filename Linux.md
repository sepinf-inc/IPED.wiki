# Basic dependencies

## The Sleuthkit

Currently, to use IPED on a Linux system, it is needed to compile The Sleuthkit Library with Java support. The following fork is suggested, but not mandatory: https://github.com/lfcnassif/sleuthkit-APFS. It is based on sleuthkit-4.6.5, with APFS support integrated, fixes of sleuthkit-4.6.6 back ported, and some optimization patches used by IPED already applied.

After compilation it should generate a bindings/java/dist/sleuthkit-4.6.5.jar artifact. Its path must be configured in 'tskJarPath' parameter in IPED LocalConfig.txt file.

## Java 8  with JavaFx

Currently IPED is built and tested with Oracle java 8. If you use OpenJDK 8, JavaFx must be installed because it is used by the Map feature and by the HTML and EML viewers.

# Additional dependencies

To use all IPED features, the following dependencies should be installed or compiled:
- Libewf, libvmdk and libvhdi to decode e01, vmdk and vhd images respectively
- Tesseract version 4 and at least dictionaries for english and OSD (orientation and script detection)
- Imagemagick tool, to support hundreds of image formats not supported by java
- Mplayer tool to extract video thumbnails
- LibreOffice version 6, to support rendering dozens of formats. You need to install libreoffice-java-common and libreoffice-gtk2 packages and set environment variable SAL_USE_VCLPLUGIN='gtk'
- Libpff to decode Outlook OST 2013 format and to recover deleted mails from PST mailboxes (https://github.com/libyal/libpff/)
- Libesedb to decode windows EDB databases (https://github.com/libyal/libesedb)
- Perl module Parse::Win32Registry, used by RegRipper tool. To install:
`perl -MCPAN -e 'install Parse::Win32Registry'`
- Libmsiecf to decode Internet Explorer <= 9 histories (https://github.com/libyal/libmsiecf)
- Libscca to decode Windows prefetch files (https://github.com/libyal/libscca)
- Libagdb to decode Windows Superfetch files (https://github.com/libyal/libagdb)
- Libevt (https://github.com/libyal/libevt) and libevtx (https://github.com/libyal/libevtx) to decode Windows event logs
- Rifiuti and rifiuti-vista do decode Windows recycle bin files (https://github.com/abelcheung/rifiuti2)

It is recommended to disable Linux swap or to decrease Linux willingness to swap (set swappiness = 10). Most distributions prefer to free memory to use it as IO cache, and as hundreds or thousands of gigabytes are read from images while they are ingested, IPED and other auxiliary processes could be paged to disk.

# IPED Docker

Instead of building or installing all above dependencies, you could try the iped-docker project (https://github.com/iped-docker/iped). Please report any issues found directly to that project.