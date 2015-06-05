Below is a list of quality of life features planned for the future of OneVersion to improve both user and add-on author support.

* [OneVersionLib](https://github.com/NexusInstruments/1Version/issues/5) -- A separate loaded library that authors can use to provide easier OneVersion support and version behavior
* [Sorted add-on list](https://github.com/NexusInstruments/1Version/issues/1) -- The add-on list will be sorted by add-ons requiring updated and then alphabetically.  Currently it's first in-first out, there is no real logic to which add-ons show.
* [Out-of-date Indicator](https://github.com/NexusInstruments/1Version/issues/2) -- Number of out of data add-ons indicator on the OneVersion button pinned to the quickbar
* [Load event handler](https://github.com/NexusInstruments/1Version/issues/3) -- Create a Generic event to announce OneVersion has loaded because there is a rare, but known, race-condition that can occur when another add-on loads before OneVersion does, where the add-on will not show up in OneVersion (this will only occur if the folder that the add-on uses starts alphabetically before "1V")



