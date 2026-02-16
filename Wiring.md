> [!Warning]
> Messing about in your air-con unit can be dangerous with live power, and could damage the unit. Take all precautions necessary and you mess with your air-con unit at your own risk! Note, `X403` is a non isolated version of `S21` so if you wire to that your Faikin will be live, so needs to be inside the case somewhere, and don't wire anything while the power is on... See [`X403`](https://github.com/revk/ESP32-Faikin/issues/208).

This is somewhere to collect comments and advice on wiring, leads, plugs/sockets, etc.

There are some pre-made cables available through [Faikin Australia](https://faikin.au).

There are currently seven known connector combinations. For convenience, these have been labelled Type A through Type G (the lettering is arbitrary and not meaningful).

If you’d like to make your own cables, here are the technical drawings (by Andrew, Faikin Australia):

[Type A](https://drive.google.com/file/d/1LUryJVU2y0JoXZiptCUOuBOrWEKshucM/view?usp=sharing) <br>
[Type B](https://drive.google.com/file/d/1-oiA2pGbe1bD7iaTmuvDjmh3kIMH3cB6/view?usp=sharing) <br>
[Type C](https://drive.google.com/file/d/1gwgos7vhbKp-dVMleIILjRz3ga8MXsMT/view?usp=sharing) <br>
[Type D](https://drive.google.com/file/d/1jaqPB3MfL3h5n_Ec0-rhEbT_sRJEDx5D/view?usp=sharing) <br>
[Type E](https://drive.google.com/file/d/1L7hQev3HLfo-cQ2voWMAdhgBqaZ_iY_Q/view?usp=sharing) <br>
[Type F](https://drive.google.com/file/d/1ZkDOrq_2vA9A-TSNRkrLmCmE-DZ57tvK/view?usp=sharing) <br>
[Type G](https://drive.google.com/file/d/1gFStc_YPgbvBbJal_Qi4_m0wkA-yg0Tt/view?usp=sharing) <br>

# Connecting 

There are multiple ways to connect to the Faikin module to your Air-Con.

* `S21` is the primary method of connecting to the Faikin. 
* `X403` is similar to 'S21' but is not electrically isolated.
* `X50A` requires another connector `XS3A` for power.
* `CN_WIRED` is the latest supported connector.

# `S21` Connector

The main connection to the Faikin module is `S21`, which will usually have 4 or 5 wires, wired 1:1 from `S21` to Faikin.
<img src='https://github.com/user-attachments/assets/d3473db9-9a7c-442c-88fd-ace6da606d9c' align=right width=25%>

The official Daikin S21 cable has one set of colours. There is also a generic cable sold with the Faikin on Tindie which has a different set of colours (I think more logical to have power as black/red). The cables from Australia are different yet again.

|Pin|Daikin Colour|Generic cable colour|Meaning|
|---|------|-----|-------|
|1|Brown|Orange|5V - not always connected|
|2|Red|Blue|Tx from aircon - 5V logic|
|3|Orange|Yellow|Rx to aircon - 5V logic but most models accept 3.3V|
|4|Yellow|Red|12V, or 14V, or some such - used to power Faikin|
|5|Blue|Black|GND|

## Cabling

The issue with cabling is that different Daikin models have difference connectors. The Faikin is the S21 JST EH male connector. A generic cable is available on Tindie - JST EH female to 5 pin header sockets. This can work with a variety of Daikin models. There are also some pre-made cables available through [Faikin Australia](https://faikin.au).

<img src="https://github.com/user-attachments/assets/cd300a72-bc44-444b-a3bd-a09fccbfe1ba" align=right width=25%>

If you have the existing Daikin wifi unit on a cable with 5 pin `S21` plug, it is simply a matter of changing it to the `Faikin` module. However, in other cases you may need to make/obtain a cable and connect to your air-con unit, and it is possible to use both the `Faikin` and the Daikin wifi unit at the same time.

The `S21` cable is *one to one* wired, i.e. Pin 1 to Pin 1. Note that Pin 5 is ⏚.

On older models, the `S21` plug that is therefore needed is a JST EH Female Connector, 2.5mm Pitch, 5 Way, 1 Row.

On newer models, the `S21` plug is a smaller JST PAP Male Connector with 2mm Pitch.

It is also possible, in most cases, to use *jumper wire*, which is a quick and easy way to connect.

<img src='https://github.com/user-attachments/assets/7353363a-e435-4ccf-a333-1b3652969e84' align=right width=25%>

If using an X10A connector, it seems pin 4 (12V) is not present, but pin 1 (5V) has enough power to run the Faikin. In that case run pin 1 (5V) from the X10A to pin 4 on the Faikin (12V). The Faikin can power from 4V to 36V on pin 4;

Some experience can be found across discussions and issues in this repo, and also on the [list of confirmed working air con units](https://github.com/revk/ESP32-Faikin/wiki/List-of-confirmed-working-air-con-units) page so check before ordering parts.

While adapter cables can be sourced (from PAP to EH, such as the [EKRS21](https://aircon-online.co.uk/product/wire-harness-for-new-s21-port/)), it is still possible to build your own.

It is also possible to buy pre crimped cables (with PAP or EH pins on either end) in various lengths. These can be trivially inserted into the plugs.

JST crimping tools are generally expensive, other alternatives, such as the ENGINEER PA-09 or iCrimp IWS-3220M should be suitable for the purpose.

| Part | Manuf. P/N | RS | DigiKey | Comment |
| ---- | ------ | -- | ------- | ------- |
| Female Connector (EH) | EHR-5 | [311-6237](https://uk.rs-online.com/web/p/wire-housings-plugs/3116237) | [455-1003-ND](https://www.digikey.co.uk/en/products/detail/jst-sales-america-inc/EHR-5/527227) | Used on the Faikin and older S21 connectors; probably the part you will want some of |
| Female Crimp Terminal (EH) | SEH-001T-P0.6 or BEH-001T-P0.6 | [123-5946](https://uk.rs-online.com/web/p/crimp-contacts/1235946) (min qty 250) [311-6439](https://uk.rs-online.com/web/p/crimp-contacts/3116439) (min qty 100) | [455-1042-1-ND](https://www.digikey.co.uk/en/products/detail/jst-sales-america-inc/SEH-001T-P0-6/527267) | |
| 12" EH Lead | ASEHSEH22K305 | | [455-3104-ND](https://www.digikey.co.uk/en/products/detail/jst-sales-america-inc/ASEHSEH22K305/6009480) | |
| 6" EH Lead | ASEHSEH22K152 | | [455-3103-ND](https://www.digikey.co.uk/en/products/detail/jst-sales-america-inc/ASEHSEH22K152/6009479) | |
| Female Connector (PH) | PAP-05V-S | | [455-1489-ND](https://www.digikey.co.uk/en/products/detail/jst-sales-america-inc/PAP-05V-S/759977) | Used on some newer `S21` connectors |
| Female Crimp Terminal (PH) | SPHD-001T-P0.5 | | [455-1325-1-ND](https://www.digikey.co.uk/en/products/detail/jst-sales-america-inc/SPHD-001T-P0-5/608766) | |
| 12" PH Lead | APAPA22K305 | | [455-3086-ND](https://www.digikey.co.uk/en/products/detail/jst-sales-america-inc/APAPA22K305/6009462) | |
| 6" PH Lead | APAPA22K152 | | [455-3085-ND](https://www.digikey.co.uk/en/products/detail/jst-sales-america-inc/APAPA22K152/6009461) | |
| Jumper wire | | | | [Amazon](https://www.amazon.co.uk/dp/B01EV70C78) and many others |

There have been various discussions on this - Daikin appear to have a *standard* connector that is `S21`. They seem to have this in models that even have build in WiFi modules (see image). You need a JST-EH 5 way connector for `S21`. However the module can also be wired to units that have an `X50A` connector, with slightly different cabling. The discussions have various comments on this, but please do ask.

Another approach is "jumper wires" using header pins or sockets, e.g

<img src=https://github.com/revk/ESP32-Faikin/assets/996983/45a4cb59-da3f-47ab-9d0b-f99bdbcca763 width=50%><img src=https://github.com/revk/ESP32-Faikin/assets/996983/6e062178-7fac-4f75-885e-fb7f1060f89e width=50%>

# `X403` Connector

> [!Warning]
> This connector is known to have high voltages present. Use at your own risk!

The proper way interface this connector to your Faikin is with a Daikin `S21` adapter board, as the `S403` is not isolated. This [link](https://community.openenergymonitor.org/t/hack-my-heat-pump-and-publish-data-onto-emoncms/2551/99) has some more details of the `S403` connector.

Some have found [success](https://github.com/revk/ESP32-Faikin/issues/208) and others have had [issues](https://github.com/revk/ESP32-Faikin/issues/134) using `S403`.

**Note that there are two types of S403 sockets out in the wild**

One type uses a JST XAP connector (these have been seen in multi-head/multi-split type systems) - these are being called [Type D](https://www.faikin.au/products/type-d-faikin-and-cable)

![Type D socket](https://github.com/user-attachments/assets/ee9b67d2-0e11-4eb7-906a-eff683c513bd)

The other one uses an unknown connector, however a modified JST PAP connector fits (these have been seen in more modern multi-head/multi-split type systems) - these are being called [Type E](https://www.faikin.au/products/type-e-faikin-and-cable)

![IMG_3903](https://github.com/user-attachments/assets/d786cfa5-bf39-4bcf-966d-4f1cc5f921e2)


# `X50A` Connector

For `X50A` you need power from `X35A` as well. More information can be found [here](https://github.com/revk/ESP32-Faikin/discussions/283).

<img src=https://github.com/revk/ESP32-Faikin/assets/996983/ab18e1a4-45ad-4b61-9ce7-5dfeefffdfa1 width=55%>

<img src=https://github.com/revk/ESP32-Faikin/assets/996983/992e6057-9ac9-4c6b-abab-93d5e45aa2b0 width=31% align=right>

**Note that there are two types of X50A sockets out in the wild**

One type uses a Molex micro-lock connector (these have been seen in ceiling cassette type systems) - these are being called [Type F](https://www.faikin.au/products/type-f-faikin-and-cable)

![IMG_3923](https://github.com/user-attachments/assets/3de9b489-1122-4e19-9d28-059184620aed)

The other uses a JST EH connector (mostly in ducted systems) - these are being called [Type C](https://www.faikin.au/products/type-c-faikin-and-cable)
![Type C X50A socket](https://github.com/user-attachments/assets/0c6b4ead-5811-4c27-9abf-91460b291b18)

The X35A sockets are the same on both variations. Both cables are available from [Faikin Australia](https://faikin.au)


# `CN_WIRED` Connector

This is the newest supported protocol and there may be issues or unsupported features. This protocol may need a pull-up on the `Data - To Faikin` pin (Faikin pin-2) which is present on newer Faikins. There is an [issue](https://github.com/revk/ESP32-Faikin/issues/240) that has information about and the current state of Faikin's CN_WIRED protocol.

<img src='https://github.com/user-attachments/assets/bd861772-f73b-4abd-b0ba-bf6e1127018e' width=49%>

## Cabling

<img src='https://github.com/user-attachments/assets/c595f0b7-2784-4ef2-92dd-6cf86397cc97' width=40% align=right>

From a single sample the following is true... `CN_WIRED` is a [JST PH Series](https://www.mattmillman.com/info/crimpconnectors/common-jst-connector-types/#ph) connector and is wired to a Faikin as shown below. Don't worry that the `CN_WIRED` voltage is greater than 12V, Faikin supports 4-36V on it's 12V pin.

|Faikin Pin|Meaning|CN_WIRED Pin|
|----------|-------|------------|
|1|5V - Used translate logic levels|1|
|2|Data - To Faikin|4|
|3|Data - From Faikin|2|
|4|12V - Used to power Faikin|5|
|5|GND|3|

Once you have connected your Faikin be sure to disable **_Do not try CN_WIRED protocol (nocnwired)_** setting. This is required for the Faikin to detect your `CN_WIRED` connected Aircon.

**_Note:_** The Pin-1 location differences.