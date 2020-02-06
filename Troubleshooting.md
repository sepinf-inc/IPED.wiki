# OutOfMemoryError

This kind of issue is often caused when files are parsed by third party libraries with bugs or that were not coded to deal with truncated or corrupted data, commonly recovered by forensic softwares.

To solve it, try to turn on **enableExternalParsing** option inside profiles/[lang]/conf/AdvancedConfig.txt. This option will do file parsing in external processes, isolating these problems from the main application. So only the external processes will crash, not the main process, and external processes will be restarted.

Paradoxically this option needs more memory. By default, each processing thread will start one external parsing process with a maximum of 512MB of heap. The maximum heap size and number of external parsing processes can be adjusted with **externalParsingMaxMem** and **numExternalParsers** options.

In some very rare cases, it was observed that **robustImageReading** option, explained bellow, exhausted the native system memory (OutOfMemoryError: native memory allocation (malloc) failed or OutOfMemoryError: native memory exhausted) because of Sleuthkit memory leaks. Try to disable that option.

If none of the solutions above work, maybe the memory leak was caused by an internal IPED module. Please, check if a *.hprof heap dump file was created in your current directory. If not, run the processing again with -XX:+HeapDumpOnOutOfMemoryError java option. Open an issue, attach the processing log and a link to the compressed heap dump, it will be too large to attach to the issue.

# Processing freezed

It rarely occurs, because problematic modules already have timeout control. But, sometimes, new version of libraries have new bugs and very simple tasks, without timeout control, like checking file signatures, could freeze. It will be solved in the future when timeout control is generalized for all modules. Please report the issue, taking a screenshot of the processing window and a thread dump (using jvisualvm or jstack) and attach them to the new issue.

For now, to workaround the problem, take the fullpath of the problematic file from the processing window and create a conf/scripts/IgnoreFile.js script (based on conf/scripts/ExampleScriptTask.js) with a rule like below to ignore the file:

```
function process(item){
    if(item.getPath().indexOf(path_from_screenshot) != -1){
        item.setToIgnore(true);
    }
}
```
That script must be installed as the **first** task in profiles/[lang]/conf/TaskInstaller.xml so other modules will not try to process the file. Unfortunatelly, you will need to stop and restart the processing.

# JVM Crashes