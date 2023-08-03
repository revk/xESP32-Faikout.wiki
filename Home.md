Welcome to the ESP32-Faikin wiki!

Current [Amazon listing (UK)](https://www.amazon.co.uk/dp/B0C2ZYXNYQ) - this is the older boards with 3.3V Tx which works with most, but not all, S21 interfaces. More boards expected early Aug 2023, with 5V Tx working.

I have left the Wiki open for edits, please be sensible and polite.

If you want to query something or start a discussion, well, use discussions.

If you think there is a bug, do raise an issue.

[List of working models](List-of-confirmed-working-air-con-units)

## Debugging - adding features

The protocols are reverse engineered, so it is all a bit of guesswork. Sometimes people find features they want, but as I don't have their air-con unit, I cannot see what they need. So there are tools to help debug. You need MQTT. Most of you will be working with `S21` protocol.

1. Sending `setting/nameofac/debug 1` will turn on debug. (send `0` to turn off). This will log the various status messages sent to the air-con, and the responses.
2. If you can change the setting you want via remote, get before and after debug logs. The clue may be in there as to which field covers what you want.
3. Note, a lot of numbers are backwards, a value of "512+" is typically 21.5℃
4. You can poke commands at the air-con by sending `command/nameofac/send` and the command code, e.g. `D62000`. This allows you to try different command to try and provoke the mode or request the status you want.

If you work out what is needed to control the setting or report the status you want, I can then add to the code.