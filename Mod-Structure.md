A Quintessential mod is a folder or zip file, containing any number of textures and assets, possibly compiled code, and a `quintessential.yaml` file.

The `quintessential.yaml` file must be in the mod's root (i.e. directly inside the folder or zip file), and contains the mod's name and version, and optionally a list of dependencies, optional dependencies, and path to a DLL file. A simple example could be:

```yaml
Name: MyMod
Version: 1.0.0
```

The mod's name can be anything you like, but it's recommended to stick to alphanumeric characters. Spaces are stripped at runtime, and including those here may confuse you later on.
The mod's version should follow semantic versioning: `major.minor.patch`, where the patch number changes on bugfix releases, and the major version changes on releases that break existing saves, or break mods that depend on this.

A more complex file could look like this:

```yaml
Name: TestMod
Version: 1.2.0
DLL: "TestMod/bin/Debug/net451/TestMod.dll"
Dependencies:
- Name: Quintessential
  Version: 0.2.0
OptionalDependencies:
- Name: ZoomTool
  Version: 0.1.0
```

All dependencies must be present, at or above the specified version, for the mod to be loaded. The mod will always be loaded after dependencies.
If an optional dependency is present below the specified version, the mod won't be loaded. The mod will always be loaded after any present optional dependencies.
`DLL` is a relative path from the mod's root to a DLL file containing compiled code for the mod. Code modding is detailed later.

To include textures, create a `Content` folder in your mod's root. Any textures there will override vanilla's ones (if they have the same name and path). Other assets, like audio or text, can't be overridden yet.