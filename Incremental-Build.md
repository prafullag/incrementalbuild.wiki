# Incremental Build
## Purpose
For multi-module maven projects the main pain is that once we are done with changes in our source code we have to either build all modules (which is time consuming) or go to each module and build it independently. For this we have to keep track of modules in which we have made changes, build one by one, and copy the jar in WEB-INF/lib folder.

This plugin solves this problem by keeping track of which all files are changed and build only those modules and automatically copy them in WEB-INF/lib directory.

## How to use
For the ease of users a sample example is checked in src/test directory

##Limitations
Currently this plugin supports only modules for which we create jar files. It does not support detecting changes in view.