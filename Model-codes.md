This page contains known information about model codes, reported by [FC](S21-Protocol#fc-command) command.

## Known v2+ Model IDs (collected by users)

| Market model | Code | Protocol version
|--------------|------| ----------------
| ATX20K2V1B   | 0000 | 2
| FTXF20D5V1B  | 135D | 3.20
| CTXM25RVMA   | 0EB0 | 2 (3.20 ?)
| CTXM35RVMA   | 0EB1 | 2 (3.20 ?)
| CTXM60RVMA   | 0EB4 | 2 (3.20 ?)
| S22ZTES-W    | 1A01 | 3.0
| FVXM25       | 0EC3 | 3.20
| FTHF35VAVMB  | 1353 | 2
| ATXM25A5V1B  | 1770 | 3.20 (pv=2, cpv=3, cpv_minor=20)
| FTHF35VAVMB  | 1353 | 2
| FTXZ25N      | A2A0 | 1? ("F8" `30 31 00 00`)

## Known v0 Model IDs (collected by users)

M and V fields are reversed from the readout order, per command documentation

| Outdoor Model | Indoor Models | M | V | F2 | Notes |
|---------------|---------------|---|---|----|-------|
| 4MXL36TVJU    | CTXS07LVJU<br> FTXS12LVJU<br> FTXS15LVJU | 35E3 | 0C00 | 3D:3B:00:80 |
| RXB35C2V1B    | FTXB25C2V1B   | 2806 | 1000 | 34:3A:00:00 | Unsupported format in unit/system state values

## The following information is reverse engineered from "Daikin online controller" app

Protocol v1 models, supporting "Humidity" operation mode:<br>
"097A", "097B", "097C", "097D", "097E", "0980", "0981", "0982", "0983", "0984", "0985", "0986", "0987", "0988", "09B5", "09BC", "09BD", "09BE", "09BF", "09C0", "09C1", "09C2", "09C3", "09C4", "0A12", "0A13"

The app uses a hardcoded list, supposedly due to missing optional features information, normally reported by [F2](S21-Protocol#f2-command) command.
