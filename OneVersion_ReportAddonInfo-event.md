This event is how [[OneVersion|home]] gets your add-on's information about version and type.

```lua
   Event_FireGenericEvent("OneVersion_ReportAddonInfo", AddonName, Major, Minor, Patch, Suffix, IsLibrary)
```

Parameter | Required | Type    | Description
--------- | -------- | ------- | -----------
AddonName | Yes      | String  | The name of your add-on.
Major     | Yes      | Number  | The major version number of your add-on.
Minor     | Yes      | Number  | The minor version number of your add-on.
Patch     | Yes      | Number  | The patch version number of your add-on.
Suffix    | No       | Number  | An enumerated value which corresponds to the [[Suffixes|Suffix List]]. Default value is 0
IsLibrary | No       | Boolean | Is this a library? (true/false)) Default value is false.

# Using Version Suffixes
