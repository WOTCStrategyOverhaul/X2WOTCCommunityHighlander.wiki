# General

## Ini settings

### Mod compatibility

In `XComGame.ini` mods can specify an array of incompatible and/or required mods. This will be used to show an warning popup if they are present. (#524)

```
[ModSafeName CHModDependency]
+IncompatibleMods=OtherModSafeName
+IgnoreIncompatibleMods=OtherModSafeName
+RequiredMods=OtherModSafeName
+IgnoreRequiredMods=OtherModSafeName
DisplayName="Fancy Mod"
```

### DLC Run Order

In `XComGame.ini` mods can define an array of other mods which dlc hooks should run before and/or after the mods dlc hook.
LoadPriority can be RUN_STANDARD, RUN_FIRST or RUN_LAST. RunBefore and RunAfter only work within the defined LoadPriority group. Only change load priority if you really sure that its needed for you mod (#511)
```
[ModSafeName CHDLCRunOrder]
+RunBefore=OtherModSafeName
+RunAfter=OtherModSafeName
RunPriorityGroup=RUN_STANDARD
```

# Strategy

## OverrideNextRetaliationDisplay

```
Issue: #667
EventID: OverrideNextRetaliationDisplay
EventData: XComLWTuple {
  Data: [
    inout bool bShow,
    inout string strHeader,
    inout string strValue,
    inout string strFooter
  ]
}
EventSource: UIAdventOperations [self]
```

Allows mods to force show/hide the section (1st argument) and customize the text displayed (arguments 2-4) on the "Dark events" screen