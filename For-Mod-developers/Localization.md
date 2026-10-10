## Localization

The `LocString` class represents a string value that is different based on the currently selected language.

Quintessential allows creating localization files for ease of use. These are stored in `Content/lang/code.jsonc` path,<br/>
where *code* stands for the two letter country code associated with the language. i.e.: *en*, *fr*, ...

The structure of these files stands as such:
```jsonc
{
  "modid": {
    "": "Mod Name",
    "section": {
        "": "Section Name",
        "sub": "Sub Name",
        "sub_section": {
            "sub_sub": "Sub-Sub Name"
        }
    }
  }
}
```
From these keys you would get the translated strings as:
```c#
Translations.Translate("modid");                             // => Mod Name
Translations.Translate("modid.section");                     // => Section Name
Translations.Translate("modid.section.sub");                 // => Sub Name
Translations.Translate("modid.section.sub_section.sub_sub"); // => Sub-Sub Name
```

### Defaults

Some Localized Strings have default keys automatically assigned by Quintessential: 

```jsonc
{
  "modid": {
    "": "Mod Name",
    "description": "Example description...",
    "atoms": { // For 'modid:supremium' ( AtomType )
      "supremium": "Supremium"
    },
    "parts": {
      "unequilibrium": { // For 'modid:unequilibrium' ( PartType )
        "": "Glyph of Unequilibrium",
        "description": "An alternative to the glyph of equilibrium, does nothing."
    },
    "permission_sections": "Supremium Mod Permissions", // The default section for the mod
    "permissions": { // For 'modid:supremium_glyphs' ( PuzzlePermission )
      "supremium_glyphs": "Glyphs of Supremium"
    }
  }
}
```
