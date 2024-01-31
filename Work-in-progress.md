There are no formal release versions, they are all just dated and git version. This shows at the bottom of the settings web page.

This page is intended to show what I am working on and explain recent charges. So an informal release note. Latest at the top.

Normal releases use the `otahost` of `ota.revk.uk`. For testing you can access the latest test builds using an `otahost` of `test.revk.uk` - these may not be stable so only do so if needed to work with me on test builds.

## 2024-01 beta release

I am planning to make it easier to switch to the beta test release with a simple setting. Bear with me.

## 2024-01 library work

Not directly related to Faikin but I am working in the underlying RevK library. Hopefully not breaking anything in Failin. But this means other changes will be delayed a few days at least while I finish that and do lots of testing.

## 2024-01 CN_WIRED

This is an interface on some models and there are several people helping me with this (as I don’t have one). Hopefully I’ll have working support for this soon.

## 2024-01 Demand control

The main change I am working on at the moment is *demand control*. This is, apparently, a feature in the Daikin app, and has been requested. As such, devices which handle this, using `S21` show a demand control slider on the web interface now. I am not an expert on what it does, but seems to be to reduce the load on the external unit (and hence noise).

I am working on adding to HA at present.

However, some people have reported issues and some find it unnecessary or confusing so I am adding some options, including just turning off the feature.