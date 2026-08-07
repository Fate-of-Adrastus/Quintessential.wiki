# Windows
1. Change to the previous build
    1. If you’re using Steam, right-click on Opus Magnum
    2. Select `Properties`
    3. Select `Betas`, select `previous - Public default branch` from the dropdown menu

![](https://imgur.com/AEw9urd.png)

![](https://imgur.com/arYUrG6.png)

2. Download [QuintessentialFirstSetupV1.zip](https://drive.google.com/file/d/1oT8y-gVtzEMDGDo5vktolJewCWsOgxjj/view?usp=drivesdk)

3. Unzip and copy all contents to Opus Magnum folder 

    If you’re using Steam, right-click on Opus Magnum, then select `Manage > Browse Local Files` to open local Opus Magnum folder

![](https://imgur.com/AR8k70o.png)

4. Download the latest version of [OpusMutatum.exe](https://github.com/QuintessentialOM/OpusMutatum/releases/latest) from github

5. Download the latest version of [Quintessential.dll](https://github.com/QuintessentialOM/Quintessential/releases/latest) from github

6. Replace both `Quintessential.dll` and `OpusMutatum.exe` in your Opus Magnum folder with the downloaded files

7. Run `OpusMutatum.exe` in Opus Magnum folder

8. If everything went well, there should be a file named `ModdedLightning.exe`. That is the modded instance of the game. Run it. 

    The lower left corner of the start screen should say:
>     Quintessential v0.5.1 (or later!)
>     1 mods loaded
![A modded instance of Opus Magnum with a few mods added in. ](https://i.imgur.com/yLUsBT8.png)

9. Now that you have a modded game, [add some mods](https://github.com/QuintessentialOM/Quintessential/wiki/Mod-List). 
    1. Download a zip file from the link. You should download the release, not the source code. 
![You should download the release, not the source code.](https://github.com/QuintessentialOM/Quintessential/assets/13237198/3f6c7e64-f7d8-4395-8319-d7ca9d72717c)
    2. Place it into `Opus Magnum\Mods` folder that has been generated
    3. Run the modded instance
10. The custom puzzles and solutions will be saved in: 
    * Puzzles: `C:\Users\[YOU]\Documents\My Games\Opus Magnum\NonSteamUser\custom\`
    * Solutions: `C:\Users\[YOU]\Documents\My Games\Opus Magnum\NonSteamUser\`

# Linux

1. Your dependencies are `mono` and `dotnet`. You can follow this guide to get `dotnet` on Linux : [https://docs.microsoft.com/en-us/dotnet/core/install/linux](https://docs.microsoft.com/en-us/dotnet/core/install/linux). Note that you require both the sdk to build.

2. Change to the previous build
    1. If you’re using Steam, right-click on Opus Magnum
    2. Select `Properties`
    3. Select `Betas`, select `previous - Public default branch` from the dropdown menu

![](https://imgur.com/AEw9urd.png)

![](https://imgur.com/arYUrG6.png)

3. While you are in the `Properties` menu, go to `Compatibility` and make sure `Force the use of a specific Steam Play compatibility tool` is unchecked.

4. Download [QuintessentialFirstSetupV1.zip](https://drive.google.com/file/d/1oT8y-gVtzEMDGDo5vktolJewCWsOgxjj/view?usp=drivesdk)

5. Unzip and copy all contents to Opus Magnum folder 
    1. If you’re using Steam, right-click on Opus Magnum, then select `Manage > Browse Local Files` to open local Opus Magnum folder

![](https://imgur.com/AR8k70o.png)

6. In a directory that preferably isn't Opus Magnum, run  
    `git clone https://github.com/QuintessentialOM/OpusMutatum/` 
and 
    `git clone https://github.com/QuintessentialOM/Quintessential`. 

7. `cd OpusMutatum` and run `dotnet build`. Copy the outputs from `bin/Debug/net40` into your Opus Magnum folder.

8. Run `mono OpusMutatum.exe strings`, then `mono OpusMutatum.exe intermediary` in the Opus Magnum folder.

9. Return to the directory in Step 6 and `cd Quintessential`. Then, open  `Quintessential.csproj` in a text editor. 

10. Identify the lines that look like the following,

>      <ItemGroup>
>        <Reference Include="Ionic.Zip.Reduced">
>          <HintPath>Ionic.Zip.Reduced.dll</HintPath>
>          <CopyLocal>False</CopyLocal>
>        </Reference>
>        <Reference Include="Lightning">
>          <HintPath>IntermediaryLightning.exe</HintPath>
>          <Private>false</Private>
>          <CopyLocal>False</CopyLocal>
>        </Reference>
>        <Reference Include="Mono.Cecil">
>          <HintPath>Mono.Cecil.dll</HintPath>
>          <CopyLocal>False</CopyLocal>
>        </Reference>
>        <Reference Include="MonoMod">
>          <HintPath>MonoMod.exe</HintPath>
>          <CopyLocal>False</CopyLocal>
>        </Reference>
>        <Reference Include="MonoMod.Common">
>          <HintPath>MonoMod.Common.dll</HintPath>
>          <CopyLocal>False</CopyLocal>
>        </Reference>
>        <Reference Include="MonoMod.Utils">
>          <HintPath>MonoMod.Utils.dll</HintPath>
>          <CopyLocal>False</CopyLocal>
>        </Reference>
>      </ItemGroup>

Changing the paths in `<HintPath>` as above. Open your Opus Magnum folder and copy the six files `Ionic.Zip.Reduced.dll`, `IntermediaryLightning.exe`, `Mono.Cecil.dll`, `MonoMod.exe`, `MonoMod.Common.dll` and `MonoMod.Utils.dll` back into your Quintessential folder. 

11. Open the Quintessential directory in a terminal and run `dotnet build`. Copy the outputs from `bin/Debug/net452` into your Opus Magnum folder.

12. In your Opus Magnum folder, run `mono OpusMutatum.exe`.

13. If that went well, you should see several new files. The files named `ModdedLightning.bin.x86` and `ModdedLightning.bin.x86_64` are the files you will run, depending on your computer's architecture.

14. The lower left corner of the start screen should say 
>     Quintessential v0.4.0
>     1 mods loaded

![A modded instance of Opus Magnum with a few mods added in. ](https://imgur.com/Z54at61.png)

15. Solutions are in the directory `~/.local/share/Opus Magnum/NonSteamUser`, custom puzzles in the `custom` subdirectory.

# Mac
Similar to Linux, see specific instructions here: [Instructions for Mac](https://docs.google.com/document/d/18V8UPv3-vZikv3cJir5w6uJ3PQZFJ2O43jOpfEwDp7Q/edit?tab=t.0)