# Introduction

The tasks system is the main way Mutatum will be able to know how to run the game.<br>
Any lines starting with \# in such a file are comments and will be completely ignored.<br>
If lines start with \* after a given section, all such lines will be taken as a list.

The file consists of multiple sections defining different details:
- Tasks:&emsp;&emsp;&emsp;&emsp;&emsp;The main section detailed down below.
- AutoExit:&emsp;&emsp;&emsp;&ensp;Should be followed by `true` or `false`.<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;&hairsp;&hairsp;If set to true, Mutatum will self-close, even if no errors are thrown during runtime.
- CopyTasksPath:&ensp;&nbsp;Used for versioning the given `tasks.txt` file.<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;&hairsp;&hairsp;When read by Mutatum, a copy will be generated in the provided folder.
- DevMods:&emsp;&emsp;&emsp;The replacement of optional dependencies.<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;&hairsp;&hairsp;The provided mods will be merged into the dev dll, allowing you to use their code,<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;&hairsp;&hairsp;but they will not be required to run the mod. **Always test your mod without these optional dependencies!**

See the [example](The-Tasks-System#example) at the end for further reference or one of the following repositories for their own:
* [Quintessential](https://github.com/Fate-of-Adrastus/Quintessential/blob/dev/tasks.txt) ( This is much more advanced than what an average mod needs. )
* [UnstableElements CE test port](https://github.com/Fate-of-Adrastus/UnstableElementsCE-Test/blob/master/tasks.txt)

# Tasks

Each task has a type followed by a list of arguments. For example:<br>
```
* devMerge --onlyOnChange --mergeXML -id "template_modid" 
```
Arguments starting with -- are flags, while arguments starting with - take in the next argument as a parameter.<br>
They will be executed in a sequential order, each task* waiting for the next to complete.

<p style="line-height: 1.2;"><sub>
* With the exception of the export task. <br>
</sub></p>

## Strings
```
* strings --onlyOnChange
```
Generates the string dumping for the game.<br>
You should **only** have **one** of this in your list, as the **first** task.
#### --onlyOnChange:
Only generate the string dumping if one doesn't already exist for the given game version.

## Intermediary 
```
* intermediary --onlyOnChange
```
Generates many of the intermediary assemblies required for modding.<br>
You should **only** have **one** of this in your list, as the **second** task.<br>
Note: *`If you update the mapping files you have to re-run this step. For this remove --onlyOnChange.`*
#### --onlyOnChange:
Only generate the assemblies if they don't already exist for the given game version.

## NewMod 
```
* newMod -name "FolderName"
```
Creates a new folder for a mod. If the folder already exists, clears the contents of the existing one.<br>
You should have this task **before** any **merge** or devMerge task.<br>
#### -name "FolderName":
The folder name of the mod to create. **Required**

> [!CAUTION]
> This will delete the existing folder, do not store your project there.

## Copy  
```
* copy -toMod "FolderName" -from "D:\Path\To\My\Mod\modMeta.jsonc"
```
Copies a file or a directory to a mod or a path.<br>
Used in conjunction with the newMod task to copy mods from the project directories to the mod folder.<br>
#### -to "Path":
The path to copy the file/directory to.
#### -toMod "FolderName":
The folder name of the mod to copy the file/directory to.
#### -from "Path":
The path to copy the file/directory from. **Required**
#### --strict:
Without this flag the task will copy any similarly named xml file with their dll counterpart.

## DevMerge 
```
* devMerge --onlyOnChange --mergeXML -id "my_modid" -nameOverride "DevLightning.dll"
```
Generates the dev assembly modded game from the mod assemblies that the mod with the provided ID depends on.<br>
You should have this task **after** the mods are setup with the **newMod** and copy tasks.<br>
Any mod listed under `DevMods:` will also be added. 
#### --onlyOnChange:
Only merge if the game or the mod assembies differ.
#### -id "ModId":
The name of the mod to create the dev assembly for. **Required**
#### --mergeXML:
Merge the documentation files too when merging the game. **Should be set.**
#### -nameOverride "DevLightning.dll":
Overrides the file name of the generated dev assembly. The default value is `DevLightning.dll`.

## Merge 
```
* merge --onlyOnChange --asNamed --mergeXML
```
Generates the modded game from the mod assemblies.<br>
You should have this task **after** the mods are setup with the **newMod** and copy tasks.<br>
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
You should have this in your list, as the **last** task.<br>
#### --readLogs:
Outputs the contents of the log file into the console.
#### --attachDebugger:
Currently does nothing. Shouldn't be used.
#### -args "A B C ...":
The arguments to run the game with.

## Export
```
* export -name "FolderName" -outputPath "D:\Path\To\My\Mod\TestEnvironment\_builds"
```
Exports the mod with the folder name to the provided path.<br>
You may have this before or after the **run** task.<br>
The export is asynchronous.
#### -name "FolderName":
The folder name of the mod to export. **Required**
#### -outputPath "Path":
The path to generate the output to. **Required**

## Ordering

In general the tasks should follow the order:
1. *strings*
1. *intermediary*
1. *newMod* & *copy*
1. *devMerge* & *merge*
1. *run* & *export*

# Example

The folloing `tasks.txt` is for the fictional mod Silver Stone.<br>
The mod is being developed in the `E:\ModDev\SilverStone` folder. ( This is the folder with the c# project, and the git repository. )<br>
In this there is the `TestEnvironment` folder having a copy of the modded.

`E:\ModDev\SilverStone\TestEnvironment\tasks.txt: `
```txt
Tasks:
##> The tasks should always start with these two.
* strings --onlyOnChange
* intermediary --onlyOnChange
##> Create, or clear the folder 'E:\ModDev\SilverStone\TestEnvironment\modded\Mods\SilverStone'
* newMod -name "SilverStone"
##> Copy the content of the mod into the new mod folder from the project folders.
* copy -toMod "SilverStone" -from "E:\ModDev\SilverStone\modMeta.jsonc"
* copy -toMod "SilverStone" -from "E:\ModDev\SilverStone\bin\Debug\net10.0\SilverStone.dll"
* copy -toMod "SilverStone" -from "E:\ModDev\SilverStone\Content"
##> Create a new exe for the mod project to depend on, and create the modded game.
* devMerge --onlyOnChange -id "unstable_elements" --mergeXML
* merge ---onlyOnChange --asNamed
##> Create the exported SilverStone_1.3.4.zip form the mod files:
* export -name "SilverStone" -outputPath "E:\ModDev\SilverStone\TestEnvironment\_builds"
##> Run the game.
* run -args "-devEnv -pseudoLang" --attachDebugger --readLogs

##> Don't keep the console of Mutatum open if no errors are found.
AutoExit:
  true

##> Copy this file to a folder in the git repository.
CopyTasksPath:
  D:\ModDev\SilverStone
```

> [!IMPORTANT]
> It's advised not to use the same game copy to develop multiple mods.<br>
> Among many things, this makes restart times longer, since unneeded mods<br>
> need to be merged into the game, and it makes the tasks.txt less readable.