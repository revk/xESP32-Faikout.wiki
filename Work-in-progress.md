There are no formal release versions, they are all just dated and git version. This shows at the bottom of the settings web page.

This page is intended to show what I am working on and explain recent charges. So an informal release note. Latest at the top.

New software is normally updated automatically. But there are there stages to release.

1. You can set `otahost` to `test.revk.uk` instead of `ota.revk.uk` to access *current dev build*. This may not be stable so only do this if working with me on a feature our bug, and put back to `ota.revk.uk` when done.
2. There is a setting on the web interface to switch to *beta* release.
3. Normally, when not set to *beta* and `otahost` set to `eta.revk.uk` you get the tested release.

You can leave on *beta* if you like. These should be stable, but are issued more often than the full release.

## 2024-01-31

- Option to switch to beta s/w release.
- Demand control not enabled when seeing 99% (some units seem to report this).
- Option to disable demand control when it is detected.

## 2024-01 library work

Not directly related to Faikin but I am working in the underlying RevK library. Hopefully not breaking anything in Failin. But this means other changes will be delayed a few days at least while I finish that and do lots of testing.

## 2024-01 CN_WIRED

This is an interface on some models and there are several people helping me with this (as I don’t have one). Hopefully I’ll have working support for this soon.

## 2024-01 Demand control

The main change I am working on at the moment is *demand control*. This is, apparently, a feature in the Daikin app, and has been requested. As such, devices which handle this, using `S21` show a demand control slider on the web interface now. I am not an expert on what it does, but seems to be to reduce the load on the external unit (and hence noise).

I am working on adding to HA at present - but not sure I have sensible config for this yet.