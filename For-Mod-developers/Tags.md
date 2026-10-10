## Tags

Tags are a collection of likewise objects' identifiers.<br/>
Quintessential adds AtomTags, PartTags, and BondTags.

You can interact with these tags using code:
```c#
AtomTag.AtomTags; // Get all currently existing AtomTags
AtomTag.AtomTags["mod:tagid"]; // Get an AtomTag by it's Id
AtomTag.AtomTags["mod:tagid"].HasEntry("om:silver"); // Check if silver atoms are inside the tag


AtomTag.AtomTags["mod:tagid"].Add("om:silver"); // Add silver atoms to the tag
AtomTag.AtomTags["mod:tagid"].Remove("om:silver"); // And then remove them

// Specific tags have other methods for ease of use:
AtomTag.AtomTags["mod:tagid"].AddAtom(AtomTypes.silver);
PartTag.PartTags["mod:part_tagid"].AddPart(PartTypes.unbonder);
```

There are two kinds of tags. Normal & Table.<br/>
You can check what category is a tag in with the `IsTable` field.<br/>
Furthermore all Table tags have Identifiers with the `$` character, but normal tags don't.

Unlike normal tags Table tags also store a mapped value ( Identifier ) for each key.
```c#
AtomTag.AtomTags["mod:$table_tagid"].Add(AtomTypes.silver.Id, AtomTypes.lead.Id);
AtomTag.AtomTags["mod:$table_tagid"].GetMapped(AtomTypes.silver.Id); // returns 'om:lead'

AtomTag.AtomTags["mod:$table_tagid"].HasEntry(AtomTypes.silver.Id, out Identifier? mapped);
// Returns mappped as 'om:lead'.
```

## Tag Files

Tags can be loaded from files present in the content folders, and the can also be dumped.

> [!NOTE]
> Your mod class should implement the `IDataMod` interface to automatically load tags.

The tag files are located in at the `Content/tags/tagType.jsonc` path,<br/>
where *tagType* stands for the FileName of the specific tag type. i.e.: *atomTags*, *partTags*, ...

They are an easy and clean way of editing tags.
```jsonc
{
  "mod:tagid": [
    // Adding values:
    "om:air",
    "om:fire",
    "om:water",
    "om:earth",
    // Removing values:
    "-om:mors",
  ],
  "mod:$table_tagid": {
    // Adding values:
    "om:lead": "om:tin",
    // Removing values:
    "om:tin": null,
  }
}
```

## Opus Magnum Tags

There are a few tags added by Quintessential used for vanilla functionality.

AtomTags:
* om:calcifiable
* om:duplicatable
* om:proliferatable
* om:indisposable
* om:$successor_proj
* om:$predecessor
* om:$successor_purif
* om:$division_upper
* om:$division_lower

PartTags:
* om:inputoutput
* om:arm
* om:wheel
* om:programmable
* om:bonder
* om:glyph
