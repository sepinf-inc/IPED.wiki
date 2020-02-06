# OutOfMemoryError

This kind of issue is often caused when files are parsed by third party libraries with bugs or that was not coded to deal with truncated or corrupted data, commonly recovered by forensic softwares.

To solve it, try to turn on **enableExternalParsing** option inside profiles/[lang]/conf/AdvancedConfig.txt. This option will do file parsing in external processes, isolating these problems from the main application. So only the external processes will crash, and they will be restarted by the main process.

Paradoxically this option needs more memory. By default, each processing thread will start one external parsing process with a maximum of 512MB of heap. The maximum heap size and number of external parsing processes can be adjusted with **externalParsingMaxMem** and **numExternalParsers** options.

In some very rare cases, it was observed that **robustImageReading** option, explained bellow, exhausted the native system memory (OutOfMemoryError: native memory allocation (malloc) failed or OutOfMemoryError: native memory exhausted) because of Sleuthkit memory leaks. Try to disable that option.

# Processing freezed

# JVM Crashes