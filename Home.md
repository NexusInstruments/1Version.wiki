# What is [OneVersion](http://www.curse.com/ws-addons/wildstar/231062-oneversion)?

This add-on provides in-game alerts when a group member (who is also running OneVersion) has a newer version of a supported add-on than you. An on-screen alert appears which indicates that one of your add-on is out-of-date. 

## Why would I use this when I have the Curse Client?
Three main reasons:
   1. Many players don't leave the Curse Client open or regularly check for updates, by running this add-on you are helping those users keep their add-ons up to date.  This is especially true because many players don't like to leave the Curse Client running.  
   2. It only works when more than one person in a group is using it and by running it you are gaining as much benefit from this add-on as other members of your group. It only works if we can get more people using it!
   3. It provides a clean way for players to keep track of their supported add-on versions and gives you the ability to quickly check which version of a supported add-on you are running. 
   4. It's passive and lightweight, meaning it shouldn't impact your overall loading or in-game performance.

## What Add-Ons are supported?
This list is continuously in flux, please [reach out to me through Curse](http://www.curse.com/private-messages/send?recipient=chronosis) if your add-on is missing from this list.

* [ForgeUI](http://www.curse.com/ws-addons/wildstar/227047-forgeui) 
* [Builder](http://www.curse.com/ws-addons/wildstar/229183-builder)
* [Raid Core](http://www.curse.com/ws-addons/wildstar/227908-raidcore) _(pending author update)_
* [Rune Master](http://www.curse.com/ws-addons/wildstar/222521-runemaster) _(pending author update)_
* [OptiPlates](http://www.curse.com/ws-addons/wildstar/222318-optiplates)  _(pending author update)_
* [Gear](http://www.curse.com/ws-addons/wildstar/227981-gear)
* [Kurona](http://www.curse.com/users/KuronaSilversky/projects)'s Add-ons _(pending author update)_
  * [KuronaBags](http://www.curse.com/ws-addons/wildstar/226216-kuronabags)
  * [KuronaFrames](http://www.curse.com/ws-addons/wildstar/224327-kuronaframes)
  * [KuronaLoot](http://www.curse.com/ws-addons/wildstar/230583-kuronaloot)
  * [KuronaPets](http://www.curse.com/ws-addons/wildstar/230882-kuronapets)
  * [BuffUptime](http://www.curse.com/ws-addons/wildstar/224170-buffuptime)
  * [OhmnaHelper](http://www.curse.com/ws-addons/wildstar/225101-ohmnahelper)
* [VimSh](http://www.curse.com/users/VimSh/projects)'s Add-ons _(pending author updates)_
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

If you find your favorite add-on isn't support, you can contact your favorite add-on author(s) through Curse and ask them to add support for OneVersion. Make sure to let'em know that adding support for OneVersion is easy!

## For Add-on Authors
You might be asking yourself, "Why add support for OneVersion?" Here are a few reasons:

First, adding support is simple and straight-forward.

Second, it removes you, the add-on author, from needing to add and maintain this sort of functionality in your add-on. 

Last, it encourages you users to keep your add-on up-to-date. 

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