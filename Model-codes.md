This page contains known information about model codes and static fields, reported by [FC](S21-Protocol#fc-command) command and others.

Protocol version should be written with the [known version numbers](https://github.com/revk/ESP32-Faikin/wiki/S21-Protocol#protocol-versions) (determined using commands F8 and FY00), unless the readings signal a yet unknown version. All other results except G2 should be written with their returned ASCII value in the same order they are received (even though output is commonly interpreted with the string reversed). G2 should be noted with its hexadecimal notation instead.

## Known Model IDs (collected by users)

| Indoor Model | Outdoor Model | Protocol version               | GC    | M     | V    | G2          | GK          | GY20 | Notes
|--------------|---------------|--------------------------------|-------|-------|------|-------------|-------------|------|-------
| ATX20K2V1B   |               | 2                              | 0000  |       | 
| FTXF20D5V1B  |               | 3.20                           | 135D  |       | 
| CTXA15A2V1BW | 4MXM68A2V1B9  | 3.30                           | 0FBE  | M48A5 | 33:37:83:30 | 3D:3B:00:80 | 71:7B:35:31 |      |
| CTXM25RVMA   |               | 2 (3.20 ?)                     | 0EB0  |       | 
| CTXM35RVMA   |               | 2 (3.20 ?)                     | 0EB1  |       | 
| CTXM60RVMA   |               | 2 (3.20 ?)                     | 0EB4  |       | 
| CVXM20A3V1B  | 3MXM40A2V1B9  | 3.40                           | 1573  | M8026 | 33:37:83:30 | 35:3A:00:80 | 71:73:35:31 |      | Floor standing
| S22ZTES-W    |               | 3.0                            | 1A01  | MFFFF | V00A0 | 34:3A:80:80
| FVXM25       |               | 3.20                           | 0EC3  |       | 
| FTHF35VAVMB  |               | 2                              | 1353  |       |
| ATXM25A5V1B  |               |3.20 (pv=2, cpv=3, cpv_minor=20)| 1770  |       |
| FTHF35VAVMB  |               | 2                              | 1353  |       | 
| FTXA20A2V1BW | 3MXM40A2V1B9  | 3.30                           | 0FBF  | ME136 | 33:37:83:30 | 3D:3B:80:80 | 71:7B:35:31 |      |
| FTXZ25N      |               | 1? ("F8" `30 31 00 00`)        | A2A0  | M10D3 | V00E0 | 3C:3B:00:92 | NAK   |      |
| FTXC24AXVJU  | RXC24AXVJU    | 2                              | C66B0 | M1344 | NAK   | 34:3A:00:80 | K0050 |      | [@sstanfield](https://github.com/asund/esphome-daikin-s21/pull/66#issuecomment-3263993957), RzB2 and RzC3 NAK'd
| ATXC25CV1B   | ARXC25CV1B    | 2 (F8 0200, FY00 G\0\0\0\0\0)  |       | M1344 | NAK   | 34:3A:80:80 | K0050 |      | [@mx5gr](https://github.com/asund/esphome-daikin-s21/issues/102#issue-3690866560)
| FTXB25C2V1B  | RXB35C2V1B    | 0                              | NAK   | M6082 | V0001 | 34:3A:00:00 | NAK   |      | [@Skdnn-read](https://github.com/asund/esphome-daikin-s21/discussions/61#discussioncomment-14535481), RzB2 is always 0 and RzC3 is a nonstandard format (0x4E toggles to 0x4F every ~10s)
| CTXS07LVJU<br> FTXS12LVJU<br> FTXS15LVJU | 4MXL36TVJU | 0     | NAK   | M3E53 | V00C0 | 3D:3B:00:80 | NAK   |      | [@asund](https://github.com/asund/esphome-daikin-s21)
| FTXS12LVJU  | 2MXS18NMVJUA   | 0                              | NAK   | M3E53 | V00C0 | 3D:3B:00:80 | NAK   |      | @sm-Fifteen, reference for a lot of documented v0 behavior
| FTXM28NVLT  | RXM28MVLT      | 0                              |       | M4E53 |       |             |       |      | [@tsunglung](https://github.com/asund/esphome-daikin-s21/issues/80#issuecomment-3408947097)
| CDK50HVE<br> CDK60HVE |      | ? (F8 and FY00 NAK'd)          | NAK   | NAK   | V400  | 34:32:00:00 |       |      | [@woeiwen](https://github.com/asund/esphome-daikin-s21/pull/74#issuecomment-3322229115), slim-duct units from ~2002
| FTXM20      | 4MXM68         | 3.20                           | 0000  |       |       | 3D:3B:00:80 | 71:7B:35:31 |      | [tsimo85](https://github.com/asund/esphome-daikin-s21/issues/100#issuecomment-3591353316)
| FTXM20R5V1B | RXM20R5V1B9    | 3.40                           | CF21  |       |       | 3C:3B:00:80 | 71:7B:35:31 |      | [amzaldua](https://github.com/asund/esphome-daikin-s21/issues/100#issuecomment-3656118394)
| FTXM20N2V1B | 2MXM50M3V1B9   | 3.20                           | 0000  |       |       | 3D:3B:00:80 | 71:7B:35:31 | 5C0D | [Smandurlo](https://github.com/asund/esphome-daikin-s21/issues/126#issuecomment-3735211248)

## The following information is reverse engineered from "Daikin online controller" app

Protocol v1 models, supporting "Humidity" operation mode:<br>
"097A", "097B", "097C", "097D", "097E", "0980", "0981", "0982", "0983", "0984", "0985", "0986", "0987", "0988", "09B5", "09BC", "09BD", "09BE", "09BF", "09C0", "09C1", "09C2", "09C3", "09C4", "0A12", "0A13"

The app uses a hardcoded list, supposedly due to missing optional features information, normally reported by [F2](S21-Protocol#f2-command) command.

## Daikin indoor unit model number nomenclature

Here is the model number nomenclature Daikin uses outside Japan for **residential single-zone and multi-zone indoor units**, for reference, in case any of the above fields correlate with information from the model numbers.

| Section                                          | Example | Known values                                                                                                                                                                                                                                                                                                       |
| ------------------------------------------------ | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Unit category + Product type                     | FT      | F: Air-cooled split indoor unit<br>FT: Wall-mounted<br>FD: Slim-duct<br>FV: Floor-standing<br>FF: Ceiling Cassette, 2'x2'<br>FC: Ceiling Cassette, 3'x3'<br><br>C: Multi-system<br>CT: Wall-mounted (multi-only)<br>CD: Slim-duct (multi-only)<br>CV: Floor-standing (multi-only)               |
| System type                                      | X       | K: Inverter, Cooling only<br>X: Inverter, Heatpump<br>V: Non-inverter, Cooling only<br><br>R: Ceiling Cassette, Cooling only<br>Q: Ceiling Cassette, Heatpump<br>C: Ceiling Cassette, Non-inverter, Cooling only                                                                                                                                                                                       |
| Classification/Efficiency level                  | S       | \_: R-410A, "Mid" (blank)<br>N: R-410A, Standard<br>S: R-410A, High<br>G: R-410A, Greatest<br><br>F: R-32, Standard/"Mid"<br>C: R-32, "Base"<br>M: R-32, High<br><br>A: "Stylish" R-32 (others models?)<br>B: "Designed Model" (FTXB-B, ENTRA)<br><br>Z: R-32, Ururu-Sarara? (FTXZ-N)<br>R: R-410, Ururu-Sarara? (FTXR-E, but EMURA is FTXR-W or FTXR-T) |
| Nominal capacity                                 | 09      | Cooling capacity in thousands of BTU/hr or hecto-watts, depending on region                                                                                                                                                                                                                                        |
| Series/Revision/Generation/Major design category | NM      |                                                                                                                                                                                                                                                                                                                    |
| Power supply                                     | VJ      | VJ: 208/230V, 1-phase, 60 Hz<br>V1: 240V, 1-phase, 50 Hz<br>VM: ???                                                                                                                                                                                                                                                |
| Standard compatibility                           | U       | U: United States (includes Canada)<br>A: Asia & Australia?<br>B: Europe (includes UK and Russia)                                                                                                                                                                                                                                                 |

Sources:
* [Daikin US general product catalog](https://backend.daikincomfort.com/docs/default-source/product-documents/general/ct-dgen.pdf), which has most of the nomenclature explained on page 13
* Engineering data sheets and technical manuals for some models, like the [FTXB-B](https://daikincomfort.com/docs/default-source/daikin-entra-wall-mount/em-ed5wm15r-na23v2---em-revise.pdf), [FTX-A](https://backend.daikincomfort.com/docs/default-source/product-documents/residential/manuals/engineeringmanual/em-ftk(x)_ax-rk(x)_ax-(ed5wm9s-na20v1).pdf) and [FFRN-C](https://www.manualslib.com/manual/1118559/Daikin-Ffrn25cxv1.html?page=4#manual), which break down their own model number.