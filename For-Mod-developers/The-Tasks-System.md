# Introduction

The tasks system is the main way Mutatum will be able to know how to run the game.<br>
Any lines starting with \# in such a file are comments and will be completely ignored.<br>
If lines start with \* after a given section, all such lines will be taken as a list.

The file consists of multiple sections defining different details:
- Tasks:&emsp;&emsp;&emsp;&emsp;&emsp;The main section detailed down below.
- AutoExit:&emsp;&emsp;&emsp;&ensp;Should be followed by `true` or `false`.<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;&hairsp;&hairsp;If set to true, Mutatum will self-close when no errors are thrown during runtime
- CopyTasksPath:&ensp;&nbsp;Used for versioning the given `tasks.txt` file.<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;&hairsp;&hairsp;When read by Mutatum a copy will be generated in the provided folder.
- DevMods:&emsp;&emsp;&emsp;The replacement of optional dependencies.<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;&hairsp;&hairsp;The provided mods will be merged into the dev dll, allowing you to use their code.<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;&hairsp;&hairsp;But will not be reqiered to run the mod. **Always test your mod without these optional dependencies!**

# Tasks

Each task has a type followed by the arguments. For example:<br>
```
* devMerge --onlyOnChange --mergeXML -id "template_modid" 
```
Arguments starting with -- are flags, while the ones starting with - take in the next one as parameters.

Here is a list of all different tasks:

## Strings
```
* strings --onlyOnChange
```
Generates the string dumping for the game.
#### --onlyOnChange:
Only generate the string dumping if one doesn't already exist for the given game version.

## Intermediary 
```
* intermediary --onlyOnChange
```
Generates many of the intermediary assemblies required for modding.<br>
Note: *`If you update the mapping files you have to re-run this step. For this remove --onlyOnChange.`*
#### --onlyOnChange:
Only generate the assemblies if they don't already exist for the given game version.

## Merge 
```
* merge --onlyOnChange --asNamed --mergeXML
```
Generates the modded game from the mod assemblies.<br>
Note: *`If you add new non-code mods you might have to re-run this step. For this remove --onlyOnChange.`*
#### --onlyOnChange:
Only merge if the game or the mod assembies differ.
#### --asNamed:
Merge the mods with the named assembly. **Required**
#### --mergeXML:
Merge the documentation files too when merging the game.

## Run 
```
* run --readLogs --attachDebugger -args "-devEnv -pseudoLang"
```
Runs the modded game.<br>
#### --readLogs:
Outputs the contents of the log file into the console.
#### --attachDebugger:
Currently does nothing. Shouldn't be used.
#### -args "A B C ...":
The arguments to run the game with.

## NewMod 
```
* newMod -name "FolderName"
```
Creates a new folder for a mod, or clears the contents of the existing one.<br>
#### -name "FolderName":
The folder name of the mod to create. **Required**

## Copy  
```
* copy -toMod "FolderName" -from "D:\Path\To\My\Mod\modMeta.jsonc"
```
Copies a file or a directory to a mod, or a path.<br>
#### -to "Path":
The path to copy the file/directory to.
#### -toMod "FolderName":
The folder name of the mod to copy the file/directory to.
#### -from "Path":
The path to copy the file/directory from. **Required**

## DevMerge 
```
* devMerge --onlyOnChange --mergeXML -id "my_modid" -nameOverride "DevLightning.dll"
```
Generates the dev assembly modded game from the mod assemblies that the mod with the provided ID depends on.<br>
Any mod listed under `DevMods:` will also be added. 
#### --onlyOnChange:
Only merge if the game or the mod assembies differ.
#### -id "ModId":
The name of the mod to create the dev assembly for. **Required**
#### --mergeXML:
Merge the documentation files too when merging the game. **Should be set.**
#### -nameOverride "DevLightning.dll":
Overrides the file name of the generated dev assembly. The default value is `DevLightning.dll`.

## Export
```
* export -name "FolderName" -outputPath "D:\Path\To\My\Mod\TestEnvironment\_builds"
```
Exports the mod with the folder name to the provided path.<br>
The export is asynchronous.
#### -name "FolderName":
The folder name of the mod to export. **Required**
#### -outputPath "Path":
The path to generate the output to. **Required**
