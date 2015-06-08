> **Update 6 June 2015**: All in-game group based comm channel functionality is currently disabled by Carbine.  This affects all add-ons which rely on comm channels to communicate between players. Unfortunately, this is impacting the add-on version sharing between group members and causes a large portion of this functionality to not work.  Waiting on Carbine to re-enable comm channels

# What is [OneVersion](http://www.curse.com/ws-addons/wildstar/231062-oneversion)?

OneVersion provides in-game alerts when a group member (who is also running OneVersion) has a newer version of a supported add-on that you are both running. When this occurs an on-screen alert appears to indicate that one of your add-ons is out-of-date.

## Why would I use this when I have the Curse Client?
   1. Many players don't leave the Curse Client open or regularly check for updates, by running this add-on you are helping those users keep their add-ons up to date.  This is especially true because many players don't like to leave the Curse Client running or don't install add-ons using Curse.  
   2. It's passive and lightweight, meaning it shouldn't impact your overall loading or in-game performance.
   3. It provides a quick and clean way for you to keep track of which version of a supported add-on you are running.
   4. It works best when more than one person in a group is using it and the more people who use it, the more everyone benefits.

## What Add-Ons are supported?
This list is continuously in flux. Please [reach out to me through Curse](http://www.curse.com/private-messages/send?recipient=chronosis) if your add-on is missing from this list.

### Currently Supported
* [ForgeUI](http://www.curse.com/ws-addons/wildstar/227047-forgeui) 
* [OptiPlates](http://www.curse.com/ws-addons/wildstar/222318-optiplates)
* [Builder](http://www.curse.com/ws-addons/wildstar/229183-builder)
* [Gear](http://www.curse.com/ws-addons/wildstar/227981-gear)
* [Kurona](http://www.curse.com/users/KuronaSilversky/projects)'s Add-ons 
  * [KuronaBags](http://www.curse.com/ws-addons/wildstar/226216-kuronabags)
  * [KuronaFrames](http://www.curse.com/ws-addons/wildstar/224327-kuronaframes)
  * [KuronaLoot](http://www.curse.com/ws-addons/wildstar/230583-kuronaloot)
  * [KuronaPets](http://www.curse.com/ws-addons/wildstar/230882-kuronapets)
  * [BuffUptime](http://www.curse.com/ws-addons/wildstar/224170-buffuptime)
  * [OhmnaHelper](http://www.curse.com/ws-addons/wildstar/225101-ohmnahelper)
* [VimSh](http://www.curse.com/users/VimSh/projects)'s Add-ons
  * [Vortex Meter](http://www.curse.com/ws-addons/wildstar/228503-vortex-meter)
  * [reStrat](https://github.com/Narthorn/reStrat)
  * [Contractor](http://www.curse.com/ws-addons/wildstar/231025-contractor)
  * [Item Finder](http://www.curse.com/ws-addons/wildstar/228438-itemfinder)
  * [Speed](http://www.curse.com/ws-addons/wildstar/228657-speed)
* [Drutol](http://www.curse.com/users/Drutol/projects)'s Add-ons 
  * [RaidOps] (http://www.curse.com/ws-addons/wildstar/224405-raidops-epgp-loot-distribution-network-bidding)
  * [RaidOps MasterLoot] (http://www.curse.com/ws-addons/wildstar/226320-raidops-masterloot-improved-masterloot-addon)
  * [RaidOps MemberModule] (http://www.curse.com/ws-addons/wildstar/227076-raidops-member-module)
* [Porten](http://www.curse.com/users/porten/projects)'s Add-ons
  * [BuffFilter](http://www.curse.com/ws-addons/wildstar/221865-bufffilter)
  * [PurchaseConfirmation](http://www.curse.com/ws-addons/wildstar/220154-purchaseconfirmation)
  * [CostumeNames](http://www.curse.com/ws-addons/wildstar/222723-costumenames)
  * [MailAutoText](http://www.curse.com/ws-addons/wildstar/221379-mailautotext)
  * [GuildBankTools](http://www.curse.com/ws-addons/wildstar/229979-guildbanktools)
* My Addons
  * [OneVersion](http://www.curse.com/ws-addons/wildstar/231062-oneversion) -- Yes, it tracks itself!
  * [FSLootTracker](http://www.curse.com/ws-addons/wildstar/222396-fsloottracker)
  * [Magic Markers](http://www.curse.com/ws-addons/wildstar/230724-magicmarkers)
  * [FasterLootPlus](https://github.com/chronosis/FasterLootPlus)
  * [GuildAutoGreeter](http://www.curse.com/ws-addons/wildstar/223419-guildautogreeter)
* And more...

### Committed Support 
These are add-ons where the author has committed to supporting OneVersion in a future update of their add-ons
* [Raid Core](http://www.curse.com/ws-addons/wildstar/227908-raidcore)
* [Rune Master](http://www.curse.com/ws-addons/wildstar/222521-runemaster)


If you find your favorite add-on isn't support, you can contact your favorite add-on author(s) through Curse and ask them to add support for OneVersion. Make sure to let'em know that adding support for OneVersion is easy!

## For Add-on Authors
You might be asking yourself, "Why add support for OneVersion?" Here are a few reasons:

1. Adding support is simple and straight-forward. The process of adding support has been designed to be as painless as possible for add-on authors.
2. It removes you, the add-on author, from needing to add and maintain this sort of functionality in your add-on.  Even if you already have similar functionality in your add-on, the notifications that OneVersion provides to the user are unobtrusive, useful, and unique among Add-ons.
3. It helps to encourage your users to keep your add-ons up-to-date. 
4. It's been rigorously tested by some of the best add-on developers to ensure that the product is mature. It is continuously developed on to ensure that any issues are found and corrected quickly.

## Adding Support to your Add-on
Adding OneVersion support to your [[add-on|Sample Addon]] is very simple.  Just follow these simple steps:

1. Add code to you add-on which tracks a major, minor, and patch level version numbers.

    ```lua
      local Major, Minor, Patch, Suffix = 1, 0, 0, 0
      local YOURADDON_CURRENT_VERSION = string.format("%d.%d.%d", Major, Minor, Patch)
    ```

2. In the code that loads your add-on, fire the generic _[[OneVersion_ReportAddonInfo event]]_, like so:

    ```lua
      Event_FireGenericEvent("OneVersion_ReportAddonInfo", "YourAddonName", Major, Minor, Patch)
    ```

Typically this event is fired at the end of the _`OnDocLoaded`_  or _`OnInterfaceMenuListHasLoaded`_ events.

OneVersion also supports reporting with version suffixes (i.e. 1.0.0a) and libraries.  Check out [[Using Version Suffixes|OneVersion_ReportAddonInfo-event#using-version-suffixes]] for more information reporting version suffixes and [[Reporting Library Versions|OneVersion_ReportAddonInfo-event#reporting-library-versions]] for advanced information.

That's it! Your add-on now supports OneVersion.  If you do decide to add support for OneVersion, please send me a PM so I can add you to the growing list of supported add-ons.  A link back to OneVersion from your own add-on would be appreciated too!

## Special Thanks!
A big shout out to [VimSh](http://www.curse.com/users/VimSh), [KuronaSilversky](http://www.curse.com/users/KuronaSilversky), 
[Immemor321](http://www.curse.com/users/Immemor321), [KamiNuvini](http://www.curse.com/users/KamiNuvini), [WintyBadass](http://www.curse.com/users/WintyBadass), [YellowKiwi](http://www.curse.com/users/YellowKiwi), [perterter](http://www.curse.com/users/perterter), [Baerdurid](http://www.curse.com/users/Baerdurid) and other add-on authors for taking the time to support and help me work through they myriad of bugs with OneVersion. Thank you so much for your assistance and support, since this add-on was made possible by you!  Thanks also to my guildmates at [&lt;ForScience&gt;](http://forscienceguild.org) for allowing me to use them as my unsuspecting guinea pigs.