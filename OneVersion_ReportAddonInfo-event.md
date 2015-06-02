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
Suffix    | No       | Number  | An enumerated value which corresponds to the [[Suffixes|OneVersion_ReportAddonInfo-event#suffix-List]]. Default value is 0
IsLibrary | No       | Boolean | Is this a library? (true/false)) Default value is false.

## Using Version Suffixes

## Reporting Library Versions

## Suffix List
Enum Value | Suffix
---------- | ------
-2         | α
-1         | β
0          | (None)
1          | a
2          | b
3          | c
4          | d
5          | e
6          | f
7          | g
8          | h
9          | i
10         | j
11         | k
12         | l
13         | m
14         | n
15         | o
16         | p
17         | q
18         | r
19         | s
20         | t
21         | u
22         | v
23         | w
24         | x
25         | y
26         | z