This page contains known information about model codes and static fields, reported by [FC](S21-Protocol#fc-command) command and others.

Protocol version should be written with the [known version numbers](https://github.com/revk/ESP32-Faikin/wiki/S21-Protocol#protocol-versions) (determined using commands F8 and FY00), unless the readings signal a yet unknown version. All other results except G2 should be written with their returned ASCII value in the same order they are received (even though output is commonly interpreted with the string reversed). G2 should be noted with its hexadecimal notation instead.

## Known Model IDs (collected by users)

| Indoor Model | Outdoor Model | Protocol version               | GC    | M     | V    | G2          | GK          | GT  | Notes
|--------------|---------------|--------------------------------|-------|-------|------|-------------|-------------|-----|-------
| ATX20K2V1B   |               |2                               | 0000  |       | 
| FTXF20D5V1B  |               |3.20                            | 135D  |       | 
| CTXM25RVMA   |               |2 (3.20 ?)                      | 0EB0  |       | 
| CTXM35RVMA   |               |2 (3.20 ?)                      | 0EB1  |       | 
| CTXM60RVMA   |               |2 (3.20 ?)                      | 0EB4  |       | 
| S22ZTES-W    |               |3.0                             | 1A01  | MFFFF | V00A0 | 34:3A:80:80
| FVXM25       |               |3.20                            | 0EC3  |       | 
| FTHF35VAVMB  |               |2                               | 1353  |       |
| ATXM25A5V1B  |               |3.20 (pv=2, cpv=3, cpv_minor=20)| 1770  |       |
| FTHF35VAVMB  |               |2                               | 1353  |       | 
| FTXZ25N      |               |1? ("F8" `30 31 00 00`)         | A2A0  | M10D3 | V00E0 | 3C:3B:00:92 | NAK   | NAK   |
| FTXC24AXVJU  | RXC24AXVJU    | 2                              | C66B0 | M1344 | NAK   | 34:3A:00:80 | K0050 | T1000 | @sstanfield, RzB2 and RzC3 NAK'd
| FTXB25C2V1B  | RXB35C2V1B    | 0                              | NAK   | M6082 | V0001 | 34:3A:00:00 | NAK   | NAK   | @Skdnn-read, RzB2 is always 0 and RzC3 is a nonstandard format (0x4E toggles to 0x4F every ~10s)
| CTXS07LVJU<br> FTXS12LVJU<br> FTXS15LVJU | 4MXL36TVJU | 0     | NAK   | M3E53 | V00C0 | 3D:3B:00:80 | NAK   | NAK   | @asund
| FTXS12LVJU  | 2MXS18NMVJUA   | 0                              | NAK   | M3E53 | V00C0 | 3D:3B:00:80 | NAK   | NAK   | @sm-Fifteen, reference for a lot of documented v0 behavior
| CDK50HVE<br> CDK60HVE |      | ? (F8 and FY00 NAK'd)          | NAK   | NAK   | V400  | 34:32:00:00 |       |       | [@woeiwen](https://github.com/asund/esphome-daikin-s21/pull/74#issuecomment-3322229115), slim-duct units from ~2002

## The following information is reverse engineered from "Daikin online controller" app

Protocol v1 models, supporting "Humidity" operation mode:<br>
"097A", "097B", "097C", "097D", "097E", "0980", "0981", "0982", "0983", "0984", "0985", "0986", "0987", "0988", "09B5", "09BC", "09BD", "09BE", "09BF", "09C0", "09C1", "09C2", "09C3", "09C4", "0A12", "0A13"

The app uses a hardcoded list, supposedly due to missing optional features information, normally reported by [F2](S21-Protocol#f2-command) command.
