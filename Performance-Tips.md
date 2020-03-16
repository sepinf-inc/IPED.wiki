Configure indexTemp folder preferably in a SSD disk, different from your operating system disk or partition, free of antivirus scanning, system indexing or shadow copy services.

Use different disks for temp folder, output directory and forensic images. If possible, put your forensic images in a non parity RAID disk array.

Use java 8 64bits version. You need a minimum of 8GB of RAM. Do not allocate all your memory to IPED processing, it often uses about 4 to 6 GB of RAM, that increases if you have dozens of cpu cores. You need free memory to run external tools (imagemagick, mplayer, tesseract...) and to be used as IO cache for your images and case index.

If you are processing E01 images and have some free memory, enable robustImageReading in conf/AdvancedConfig.txt. It will decompress data from e01 images in parallel using your multiple cpu cores and can result in great speed ups. Without that, just one item is decompressed at a time by libewf/sleuthkit and it will bottleneck.