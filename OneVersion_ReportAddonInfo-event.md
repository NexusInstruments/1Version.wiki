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
Suffix    | No       | Number  | An enumerated value which corresponds to the [[Suffixes|OneVersion_ReportAddonInfo-event#suffix-list]]. Default value is 0
IsLibrary | No       | Boolean | Is this a library? (true/false)) Default value is false.

## Using Version Suffixes

## Reporting Library Versions

## Suffix List
Enum Value | Suffix | Enum
---------- | ------ | ----
-2         | α      | `OneVersion.CodeEnumAddonSuffixLevel.Alpha`
-1         | β      | `OneVersion.CodeEnumAddonSuffixLevel.Beta`
0          | (None) | `OneVersion.CodeEnumAddonSuffixLevel.None`
1          | a      | `OneVersion.CodeEnumAddonSuffixLevel.LetterA`
2          | b      | `OneVersion.CodeEnumAddonSuffixLevel.LetterB`
3          | c      | `OneVersion.CodeEnumAddonSuffixLevel.LetterC`
4          | d      | `OneVersion.CodeEnumAddonSuffixLevel.LetterD`
5          | e      | `OneVersion.CodeEnumAddonSuffixLevel.LetterE`
6          | f      | `OneVersion.CodeEnumAddonSuffixLevel.LetterF`
7          | g      | `OneVersion.CodeEnumAddonSuffixLevel.LetterG`
8          | h      | `OneVersion.CodeEnumAddonSuffixLevel.LetterH`
9          | i      | `OneVersion.CodeEnumAddonSuffixLevel.LetterI`
10         | j      | `OneVersion.CodeEnumAddonSuffixLevel.LetterJ`
11         | k      | `OneVersion.CodeEnumAddonSuffixLevel.LetterK`
12         | l      | `OneVersion.CodeEnumAddonSuffixLevel.LetterL`
13         | m      | `OneVersion.CodeEnumAddonSuffixLevel.LetterM`
14         | n      | `OneVersion.CodeEnumAddonSuffixLevel.LetterN`
15         | o      | `OneVersion.CodeEnumAddonSuffixLevel.LetterO`
16         | p      | `OneVersion.CodeEnumAddonSuffixLevel.LetterP`
17         | q      | `OneVersion.CodeEnumAddonSuffixLevel.LetterQ`
18         | r      | `OneVersion.CodeEnumAddonSuffixLevel.LetterR`
19         | s      | `OneVersion.CodeEnumAddonSuffixLevel.LetterS`
20         | t      | `OneVersion.CodeEnumAddonSuffixLevel.LetterT`
21         | u      | `OneVersion.CodeEnumAddonSuffixLevel.LetterU`
22         | v      | `OneVersion.CodeEnumAddonSuffixLevel.LetterV`
23         | w      | `OneVersion.CodeEnumAddonSuffixLevel.LetterW`
24         | x      | `OneVersion.CodeEnumAddonSuffixLevel.LetterX`
25         | y      | `OneVersion.CodeEnumAddonSuffixLevel.LetterY`
26         | z      | `OneVersion.CodeEnumAddonSuffixLevel.LetterZ`