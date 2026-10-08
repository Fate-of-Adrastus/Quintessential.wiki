# Patches

Patches are how the game's ( and other mods' ) code can be overwritten and edited.

All patches go into patch classes, and must not belong to a namespace.<br>
A patch class should have a name like: `patch_PatchedClass`.<br>
They must only be abstract if the targeted class is abstract, and they should be public.<br>
They can also target structs; the patch should be a struct in this case.

It's not necessary but recommended to follow this convention even when the patched class<br>
belongs to a namespace or is nested. In this case however one must use the `[MonoModPatch]` attribute like:
```c#
using MonoMod;

[MonoModPatch("Namespace.Class/NestedClass")]
public class patch_NestedClass { ...
```
During merging, patch classes will become equivalent with their targeted class.<br>
This means that if you ever find the need to convert one to the other you can simply
```c#
patch_Class patched = (patch_Class)(object)class;
Class class = (Class)(object)patched;
```


Simple patches can be used for numerous purposes.

## Accessing a private field/mehod

A private field or method can be accessed simply by:
```c#
public class patch_Class {
    [MonoModPublic]
    [MonoModIgnore]
    public extern void TargetMethod(params...);

    [MonoModPublic]
    [MonoModIgnore]
    public object TargetField;
}
```
Note the use of extern on the method; this makes it so it doesn't have to be implemented.<br>
The `[MonoModPublic]` attribute makes the field public,<br>
while `[MonoModIgnore]` is there so the field/method doesn't modify the original in other ways.

With this you will be able to access the target like:
```c#
((patch_Class)(object)class).TargetMethod(params ...);
```

## Running code on method call

A method can be wrapped like:
```c#
public class patch_Class {
    [MonoModIgnore]
    public extern void orig_TargetMethod(params...);

    public void TargetMethod(params...) {
        // Run code here.
        // Call original method by:
        orig_TargetMethod(params...);
    }
}
```
This also allows you to modify the methods parameters, or return value.

When multiple mods add such method wraps, their code gets applied in a sequential order.<br>
This means that `orig_TargetMethod` will contain all patches applied by your dependencies.

## Adding fields and methods

Fields and methods can be easily added to a class.

```c#
public class patch_Class {
    public void NewMethod(params...) { ... };
    public object NewField;
}
```
If there are no methods named `NewMethod`, a new method with the name will be added to the target.<br>
In order to avoid method name collisions between mods it's recommended that you prefix your names with the modId as in `my_modidNewMethod`