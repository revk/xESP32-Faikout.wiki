Please update this if you use the Faikin and find it works with your model.

The code should work with a `BRP069B42`, `BRP069C41`, or similar Wi-Fi modules work connecting to `S21` or `X50` ports.

Mostly models will be `S21` unless otherwise specified. Please do add more detail if you can, or ask in a discussion.

Current [Amazon listing (UK)](https://www.amazon.co.uk/dp/B0C2ZYXNYQ) and [Faikin Australia](https://www.faikin.au/products/faikin-wifi-controller) are the models that support 5V working on Tx and Rx.

## **VRV and VRF systems**
VRV/VRF systems are commercial-grade “variable refrigerant flow” setups where one outdoor unit can run many indoor units. Not all multi-split or multi-head systems are VRV/VRF, so advice is to check. 

Faikin is not currently compatible with VRV/VRF systems.

VRV/VRF systems have been observed in apartments/condos also with shared outdoor equipment. They can often be identified by a blue “VRV” sticker on the outdoor unit. Some indoor units may look the same and have the same model numbers as standard split systems, but use a different communication system in a VRV/VRF setup.

## **OEM Wi-Fi adaptors BRP069C41 and similar** (BRP069xxx series)
Some split systems (common in Europe, but seen elsewhere) come from the factory with a `BRP069B41` style OEM Wi-Fi adaptor board already fitted, even if the actual Wi-Fi module is missing. If that adaptor board is present, you can connect Faikin using an `S21` Type A cable, or remove or bypass it and plug directly into the indoor unit’s `S403` socket using a Type D or Type E cable.

# Connector

See [Wiring](https://github.com/revk/ESP32-Faikin/wiki/Wiring).

# Known working models

|Model|Description|Notes|
|-----|-----------|-----|
| FTKM50UV | Wall Mount (India) | Outdoor unit: RKM50UV. S21, works with [Type-D Faikin cable](https://www.faikin.au/products/type-d-faikin-and-cable), all core features working (Power, Mode, Temp, Fan, Swing, Powerful, Econo). Tested with Home Assistant + MQTT + Apple Home (Siri). |
|FTXM20M2V1B<br> FTXM25M2V1B<br> FTXM35M2V1B<br> FTXM42M2V1B<br> ATXM20M2V1B<br> ATXM25M2V1B<br> ATXM35M2V1B <br> CTXM15M2V1B<br> FTXTM30M2V1B||S403 [Type D cable](https://www.faikin.au/collections/faikin-cable-1/products/type-d-faikin-and-cable)|
|CTXF20TVMA	<br>	CTXF25TVMA	<br>	CTXF35TVMA	|	Multi-Lite |	S403 [Type D cable](https://www.faikin.au/collections/faikin-cable-1/products/type-d-faikin-and-cable)|
|CTXF50TVMA |	Multi-Lite	| S403 [Type E cable](https://www.faikin.au/collections/faikin-cable-1/products/type-e-faikin-and-cable)|
|FFA25A2VEB9<br> FFA35A2VEB9<br> FFA50A2VEB9<br> FFA60A2VEB9<br> | Control board part number [4024680](https://gsdb.ds-navi.co.jp/partsimage/5022765.JPG) | X50A and X35A present [Type C cable](https://www.faikin.au/collections/faikin-cable-1/products/type-c-faikin-and-cable) |
|FJAP22BA<br>	FJAP28BA<br>	FJAP36BA<br>	FJAP45BA<br>	FJAP56BA<br>	FJAP63BA<br>	FJAP71BA<br>	FXAQ20AVLT<br>	FXAQ20AVM<br>	FXAQ20AVM2<br>	FXAQ20AVM4<br>	FXAQ20AVMS<br>	FXAQ25AVLT<br>	FXAQ25AVM<br>	FXAQ25AVM2<br>	FXAQ25AVM4<br>	FXAQ25AVMS<br>	FXAQ32AVLT<br>	FXAQ32AVM<br>	FXAQ32AVM2<br>	FXAQ32AVM4<br>	FXAQ32AVMS<br>	FXAQ40AVLT<br>	FXAQ40AVM<br>	FXAQ40AVM2<br>	FXAQ40AVM4<br>	FXAQ40AVMS<br>	FXAQ50AVLT<br>	FXAQ50AVM<br>	FXAQ50AVM2<br>	FXAQ50AVM4<br>	FXAQ50AVMS<br>	FXAQ63AVLT<br>	FXAQ63AVM<br>	FXAQ63AVM2<br>	FXAQ63AVM4<br>	FXAQ63AVMS<br> | Control board part number [4024680](https://gsdb.ds-navi.co.jp/partsimage/4024680.JPG) | X50A and X35A present [Type F cable](https://www.faikin.au/collections/faikin-cable-1/products/type-f-faikin-and-cable) (Molex micro-lock socket) |
|FTXZ25NV1B<br>FTXZ35NV1B<br>FTXZ50NV1B<br> | US7 Ururu Sarara 7 | S21 present [Type A cable](https://www.faikin.au/products/faikin-and-cable-1) <br> Control of features unique to the to the US7 (humiditiy control etc.) currently not supported. Currently everything that is shared with a regular Daikin split system works, as far as we know.|
|FTXF20WVMA<br>FTXF25WVMA<br>FTXF35WVMA<br>FTXF46WVMA<br>FTXF50WVMA | Daikin Lite series | S403 [Type D cable](https://www.faikin.au/collections/faikin-cable-1/products/type-d-faikin-and-cable)|
|FTXF50F5V1B | UK Model, 2025 | S403 [Type D cable](https://www.faikin.au/collections/faikin-cable-1/products/type-d-faikin-and-cable)  [Although I made my own](https://github.com/user-attachments/assets/945cf582-1e74-4ded-90f2-f08978beec4e) |
|FTXF60WVMA<br>FTXF71WVMA | Daikin Lite series | S403 [Type E cable](https://www.faikin.au/collections/faikin-cable-1/products/type-e-faikin-and-cable)|
|CTXS50HVLD<br>FTKS18FVMS<br>FTKS18GV2S<br>FTKS50FVM<br>FTKS50FVM4<br>FTKS50FVMA<br>FTKS50FVMV<br>FTKS50GVMA<br>FTKS50GVMG<br>FTKS50GVMG4<br>	FTKS50KVM<br>FTXS50FVMA<br>FTXS50FVMA8<br>FTXS50FVMV<br>FTXS50GVMA<br>FTXS50GVMV<br>FTXS50KVM | All use control board model [1731941](https://gsdb.ds-navi.co.jp/partsimage/1731941.JPG)| S21 present [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)|
|FTKS50KAVMA<br>FTKS50KVMA<br>FTXS50KAVMA<br>FTXS50KAVMN<br>FTXS50KVMA | All use control board model 4007240 | S21 present [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)|
|CTXS60HVLD<br>FTKS24FVMS<br>FTKS60FVM<br>FTKS60FVM4<br>FTKS60FVMA<br>FTKS60FVMV<br>FTKS60GVMA<br>FTKS60KVM<br>FTXS60FVMA<br>FTXS60FVMA8<br>FTXS60FVMV<br> FTXS60GVMA<br>FTXS60GVMV<br>FTXS60KVM | All use control board model 1731958 | Type A S21 present [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)|
|CTXS71HVLD<br>FTKS28GV2S<br>FTKS71FVMA<br>FTKS71FVMV<br>FTKS71GVMA<br>FTKS71KVM<br>FTXS71FVMA<br>FTXS71FVMA8<br>FTXS71FVMV<br>FTXS71GVMA<br>FTXS71GVMV<br>FTXS71KVM | All use control board model 1731965 | S21 present [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)|
|CTXS25HVLD<br>FTKS25EVMA<br>FTKS25GVMA<br>FTKS25KVM<br>FTXS25EVMA<br>FTXS25EVMA8<br>FTXS25GVMA<br>FTXS25KVM | All use control board model 16167J | S21 present [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)|
|FTKS25DVMA<br>FTKS25EVMA4<br>FTKS25EVMV<br>FTKS25GVM4<br>FTKS25GVMV<br>FTKS25JVMG<br>FTKS25JVMG9<br>FTXS25DVMA<br>FTXS25EVMV<br>FTXS25GVMV | All use control board model 1616679 | S21 present [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)|
|FTXS12WVJU9| Wall mount, Canada | S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)|
|FDMA71AV1A| Ducted, New Zealand | X50A port, uses [Type C cable](https://www.faikin.au/collections/faikin-cable-1/products/type-c-faikin-and-cable)|
|FTXV85LVMA <br> FTXV95LVMA|XL series|S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)|
|FTKF20TVMA	<br>	FTKF25TVMA <br> FTKF35TVMA <br>	FTKF46TVMA	<br> FTKF50TVMA	|	Lite series	|	S403 [Type D cable](https://www.faikin.au/collections/faikin-cable-1/products/type-d-faikin-and-cable)|
|FTKF60TVMA	<br>	FTKF71TVMA |	Lite series	|	S403 [Type E cable](https://www.faikin.au/collections/faikin-cable-1/products/type-e-faikin-and-cable)|
|FDYQ71LAV1<br>FDYQ100LAV1<br>FDYQ125LAV1<br>FDYQ140LAV1<br>FDYQ160LAV1<br>FDYQ180LAV1<br>FDYQ200LAV1<br>FDYQ250LAV1<br>FDYQ71LBV1<br>FDYQ100LBV1<br>FDYQ125LBV1<br>FDYQ140LBV1<br>FDYQ160LBV1<br>FDYQ180LBV1<br>FDYQ200LBV1<br>FDYQ140LCV1<br>FDYQ180LCV1<br>FDYQ200LCV1<br>FDYQ250LCV1<br>FDYQ71LV1<br>FDYQ100LV1<br>FDYQ125LV1<br>FDYQ140LV1<br>FDYQ160LV1<br>FDYQ180LV1<br>FDYQ200LV1<br>FDYQ250LV1<br>FDYQN71LAV1<br>FDYQN100LAV1<br>FDYQN125LAV1<br>FDYQN140LAV1<br>FDYQN160LAV1<br>FDYQN200LAV1<br>FDYQN250LAV1<br>FDYQN71LBV1<br>FDYQN100LBV1<br>FDYQN140LBV1<br>FDYQN180LBV1<br>FDYQN200LBV1<br>FDYQN250LBV1<br>FDYQN180LCV1<br>FDYQN200LCV1<br>FDYQN71LV1<br>FDYQN100LV1<br>FDYQN125LV1<br>FDYQN140LV1<br>FDYQN160LV1<br>FDYQN180LV1<br>FDYQN200LV1<br>FDYQN250LV1<br>FDYQT71LAV1<br>FDYQT100LAV1<br>FDYQT125LAV1<br>FDYQT160LAV1<br>FDYQT180LAV1<br>FDYQT200LAV1<br>FDYQT250LAV1<br>FDYQT140LBV1<br>FDYQT180LBV1<br>FDYQT200LBV1<br>FXMQ160PV1A<br>FXMQ180PV1A<br>FXMQ200PV1A<br>FXMQ250PV1A | FDYQ/FDMQ series ducted sysems <br> for: <br>FDYQ180LV1 <br>FDYQ200LV1 <br>FDYQ250LV1 <br>FDYQN180LV1 <br>FDYQN200LV1 <br>FDYQN250LV1, visual the control board to confirm white (not blue) X50A port present. Blue ports are inactive.| X50A and X35A present [Type C cable](https://www.faikin.au/collections/faikin-cable-1/products/type-c-faikin-and-cable)|
|FTX(N)xxNMVJU|Aurora (Canada)|S403 [Type E cable](https://www.faikin.au/collections/faikin-cable-1/products/type-e-faikin-and-cable)|
|FTXxxAXVJU|19 Series (Canada)|S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)|
|FCAxxxCVMA|Ceiling cassette type|X50A [Type F cable](https://www.faikin.au/collections/faikin-cable-1/products/type-f-faikin-and-cable) (Molex micro-lock socket)|
|FCAxxCAVMA|Ceiling cassette type|X50A [Type F cable](https://www.faikin.au/collections/faikin-cable-1/products/type-f-faikin-and-cable) (Molex micro-lock socket)|
|ATXM25A5V1B|Daikin 'Siesta' Wall-mount (2025)|S21 [Type B cable](https://www.faikin.au/products/type-b-faikin-and-cable) (smaller PAP S21 socket)|
|ATXN25NV1B9|Daikin 'Siesta' Wall-mount|CN_WIRED connector|
|ATXN35NV1B9|Daikin 'Siesta' Wall-mount|CN_WIRED connector|
|FTXJ25PVMAW <br> FTXJ35PVMAW <br> FTXJ50PVMAW <br> FTXJ25PVMAS <br> FTXJ35PVMAS <br> FTXJ50PVMAS | Zena | S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)|
|FTXJ25TVMAK	<br>	FTXJ25TVMAW	<br>	FTXJ35TVMAK	<br>	FTXJ35TVMAW	<br>	FTXJ50TVMAK	<br>	FTXJ50TVMAW	<br>	FTXJ60TVMAK	<br>	FTXJ60TVMAW | Zena | S21 [Type B cable](https://www.faikin.au/products/type-b-faikin-and-cable)|
|FDYA100AV1	FDYA100AV19	FDYA125AV1	FDYA125AV19	FDYA140AV1	FDYA140AV19	FDYA160AV1	FDYA160AV19	FDYA71AV1	FDYA71AV19	FDYA85AV1	FDYA85AV19|Inverter ducted (FDYAxxAV**1** models) <br> Premium inverter ducted (FDYAxxAV**19** models)|Uses X50A port, [Type C cable](https://www.faikin.au/collections/faikin-cable-1/products/type-c-faikin-and-cable) <br> <br> Mainboard (EC117029-24[A]) contained in FDYA160AV19 made in Australia from at least April 2025 uses X50A port, [Type F cable](https://www.faikin.au/collections/faikin-cable-1/products/type-f-faikin-and-cable)|
|FDYAN160AV1 FDYAN100AV1 FDYAN125AV1 FDYAN140AV1 FDYAN160AV1 FDYAN71AV1  FDYAN85AV1|inverter ducted (Australian)|Uses X50A port, [Type F cable](https://www.faikin.au/collections/faikin-cable-1/products/type-f-faikin-and-cable)|
|FTKSxxKVMA|L-series|S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)|
|FTKM20QVMA	<br>	FTKM25QVMA	<br>	FTKM35QVMA	<br>	FTKM46QVMA	|	Cora cooling only	|	S403 [Type D cable](https://www.faikin.au/collections/faikin-cable-1/products/type-d-faikin-and-cable)|
|FTKM50QVMA	<br>	FTKM60QVMA	<br>	FTKM71QVMA |	Cora cooling only	| S403 [Type E cable](https://www.faikin.au/collections/faikin-cable-1/products/type-e-faikin-and-cable)|
|FTXV20WVMA	<br>	FTXV20W1VMA <br> FTXV20W2VMA <br>	FTXV25WVMA	<br>	FTXV25W1VMA <br> FTXV25W2VMA <br>	FTXV35WVMA	<br>	FTXV35W1VMA <br> FTXV35W2VMA 	<br>	FTXV46WVMA	<br>	FTXV46W1VMA <br> FTXV46W2VMA |	Cora	|	S403 [Type D cable](https://www.faikin.au/collections/faikin-cable-1/products/type-d-faikin-and-cable)|
|FTXV50WVMA	<br>	FTXV50W1VMA <br> FTXV50W2VMA <br>	FTXV60WVMA	<br>	FTXV60W1VMA <br> FTXV60W2VMA 	<br>	FTXV71WVMA	<br>	FTXV71W1VMA <br> FTXV71W2VMA |	Cora	|	S403 [Type E cable](https://www.faikin.au/collections/faikin-cable-1/products/type-e-faikin-and-cable)|
|FTXV80WVMA	<br>	FTXV90WVMA|	XL series	|	S21 [Type B cable](https://www.faikin.au/products/type-b-faikin-and-cable) |
|FTXV20UVMA	<br>	FTXV25UVMA <br> FTXV35UVMA <br>	FTXV46UVMA	<br>	|	Cora	|	S403 [Type D cable](https://www.faikin.au/collections/faikin-cable-1/products/type-d-faikin-and-cable)|
|FTXV50UVMA	<br>	FTXV60UVMA <br> FTXV71UVMA <br>	|	Cora	|	S403 [Type E cable](https://www.faikin.au/collections/faikin-cable-1/products/type-e-faikin-and-cable)|
|FTXM20QVMA	<br>	FTXM25QVMA <br> FTXM35QVMA <br>	FTXM46QVMA |	Cora	|	S403 [Type D cable](https://www.faikin.au/collections/faikin-cable-1/products/type-d-faikin-and-cable)|
|FTXM50QVMA	<br>	FTXM60QVMA <br> FTXM71QVMA |	Cora	|	S403 [Type E cable](https://www.faikin.au/collections/faikin-cable-1/products/type-e-faikin-and-cable)|
|FTXMxxUVMA|Alira|S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1), may also use [Type D](https://www.faikin.au/collections/faikin-cable-1/products/type-d-faikin-and-cable)| 
|FTXM20UVMA<br>FTXM20UVMZ<br>FTXV20W1VMA<br>FTXV20WVMA<br>FTXV35W2VMA | Control board part number 4025223 | S403 - [Type D](https://www.faikin.au/collections/faikin-cable-1/products/type-d-faikin-and-cable)|
|FTXM25UVMA<br>FTXM25UVMZ<br>FTXV20W2VMA<br>FTXV25W1VMA<br>FTXV25WVMA | Control board part number 4025224 | S403 - [Type D](https://www.faikin.au/collections/faikin-cable-1/products/type-d-faikin-and-cable)|
|FTXM35UVMA<br>FTXM35UVMZ<br>FTXV25W2VMA<br>FTXV35W1VMA<br>FTXV35WVMA | Control board part number 4025225 | S403 - [Type D](https://www.faikin.au/collections/faikin-cable-1/products/type-d-faikin-and-cable)|
|FTXM35M2V1B | Wall mounted | S21 present [Type A cable](https://www.faikin.au/products/faikin-and-cable-1), fits inside the case. |
|FTXM46UVMA<br>FTXM46UVMZ<br>FTXV46W1VMA<br>FTXV46W2VMA<br>FTXV46WVMA | Control board part number 4025226 | S403 - [Type D](https://www.faikin.au/collections/faikin-cable-1/products/type-d-faikin-and-cable)|
|FTXM50UVMA<br>FTXM50UVMZ<br>FTXV50WVMA | Control board part number 4025227 | S403 - [Type E](https://www.faikin.au/collections/faikin-cable-1/products/type-e-faikin-and-cable)|
|FTXM60UVMA<br>FTXM60UVMZ<br>FTXV60WVMA | Control board part number 4025228 | S403 - [Type E](https://www.faikin.au/collections/faikin-cable-1/products/type-e-faikin-and-cable)|
|FTXM71UVMA<br>FTXM71UVMZ<br>FTXV71WVMA | Control board part number 4025229 | S403 - [Type E](https://www.faikin.au/collections/faikin-cable-1/products/type-e-faikin-and-cable)|
|FTXMxxWVMA|Alira X split system|S21 [Type B cable](https://www.faikin.au/products/type-b-faikin-and-cable) (smaller PAP S21 socket)|
|FTXMxxW2VMA|Alira X split system|S21 [Type B cable](https://www.faikin.au/products/type-b-faikin-and-cable) (smaller PAP S21 socket) [guide here](https://github.com/revk/ESP32-Faikin/wiki/FTXMxxW2VMA-Wiring)|
|FTXM20YVMA<br>FTXM25YVMA<br>FTXM35YVMA|Alira X split system|S403 [Type D cable](https://www.faikin.au/collections/faikin-cable-1/products/type-d-faikin-and-cable). Advice: check control board for pre-installed [BRP067A42](https://www.google.com/search?q=BRP067A42&sca_esv=dc14eecb5d35f592&sxsrf=AE3TifPQ2YCJt8oFn70j3geDfIrUp6OhPw:1752485665421&source=hp&biw=1920&bih=911&ei=Ic90aJS4F_O9vr0PzIfMyQc&iflsig=AOw8s4IAAAAAaHTdMXraE4C0-yVFIdEnOueLNxvKTxWh&ved=0ahUKEwjUzLzshbyOAxXznq8BHcwDM3kQ4dUDCBc&oq=BRP067A42&gs_lp=EgNpbWciCUJSUDA2N0E0MjIHECMYJxjJAkiIHlDQClj3FHABeACQAQCYAZoBoAGxAqoBAzAuMrgBDMgBAPgBAvgBAYoCC2d3cy13aXotaW1nmAIDoAK2AqgCCsICChAjGCcYyQIY6gLCAgUQABiABJgDA5IHAzEuMqAHywKyBwMwLjK4B7MCwgcFMi4wLjHIBwQ&sclient=img&udm=2) (Daikin OEM MOBILE CONTROLLER) which will instead require [Type B cable](https://www.faikin.au/products/type-b-faikin-and-cable) |
|FTXB12BXVJU|Entra wall mount|S21, lead not pre-installed, fits inside the case|
|FTXJ25MV1BS|Wall mount|S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1) [Control board model 5016741](https://gsdb.ds-navi.co.jp/partsimage/5016741.JPG)|
|FTXM20A2V1B|Wall mount|Fits inside the case. S21 [Type B cable](https://www.faikin.au/products/type-b-faikin-and-cable)|
|FTXM25A2V1B|Wall mount|Fits inside the case. S21 [Type B cable](https://www.faikin.au/products/type-b-faikin-and-cable)|
|FDXM25F3V1B9|Ducted|X50A [Type C cable](https://www.faikin.au/collections/faikin-cable-1/products/type-c-faikin-and-cable)|
|ATKSxxE2V1B<br>ATXSxxE2V1B<br>FTKSxxD3VML<br>FTKSxxD3VMW<br>FTXSxxD3VML<br>FTXSxxD3VMW<br>FTKSxxDVMW9<br>FTXSxxDVMW9|Wall-Mount| S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1) |
|FTXS09LVJU <br> FTXS18LVJU <br> FTXS12LVJU <br> FTXS15LVJU <br> FTXS24LVJU <br> FTXS30LVJU <br> FTXS36LVJU|Wall-Mount| S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1) |
|FTXS24LVJU|Wall-Mount| S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1) |
|FTXS25BVMA|Wall-Mount| S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1), powerful not working|
|FTXSxxDAVMW|Wall-Mount|S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1), powerful not working [#329](https://github.com/revk/ESP32-Faikin/issues/329)|
|FTXSxxD2VMW<br>FTXSxxD2VMW |Wall-Mount|S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1), powerful not working [#329](https://github.com/revk/ESP32-Faikin/issues/329)|
|FTXS35DAVMW|Wall-Mount|S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1), powerful not working [#329](https://github.com/revk/ESP32-Faikin/issues/329)|
|FTXSxxKVMA|Wall-Mount|Standard S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1), fits inside the case|
|FTXS35K2V1B|Wall-Mount|S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1), fits inside the case|
|FTXS60BVMB|Wall-Mount|S21, [Type A cable](https://www.faikin.au/products/faikin-and-cable-1) fits inside the case with 20cm patch cable. Uses JST EH 2.5mm Pitch 5P connector ([Aliexpress](https://www.aliexpress.com/item/1005004888361892.html?spm=a2g0o.order_list.order_list_main.35.20e31802S2C4Ye) > Same direction - 20cm - 5P). Use a multimeter to figure out where pins 4 (14.4V) and 5 (GND) are and make sure all wires are 1:1, as even when choosing "Same direction" some wires can still come in reverse order. The best way to ensure you're connecting the plug correctly is to ensure pin 4 (14.4V) is connected to pin 4 on the Faikin board which has a "12V" mark on back. You will need to use an X-acto to carefully lift the lever on the connector to passthrough the cables via the shielded electronics box in order to install the Faikin board outside it - you can also use this opportunity to swap the red and black wires to match pins 4 and 5, respectively. This way the red wire will carry 14.4V and the black wire will be GND, instead of being the green and yellow ones.|
|FLKS60BVMB|Wall-Mount|S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1), same as FTXS60BVMB, had to cross the 1:1 cable.|
|FTXS71JVMA|Wall-Mount|S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1), fits inside the case|
|FTXS35G2V1B|Wall-Mount|S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1), powerful not working [#329](https://github.com/revk/ESP32-Faikin/issues/329)|
|FTX24UVJU|Wall-Mount|S21, fits inside the case|
|FTXS15WVJU9|Wall-Mount|S21, fits inside the case|
|FTXS09WVJU9|Wall-Mount|S21, fits inside the case|
|CTXS07LVJU|Wall-Mount|S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)|
|CTXS07WVJU9|Wall-Mount|S21, fits inside the case|
|CTXS09HVJU|Wall mount|S21 connector present, lead not pre-installed|
|ADEA100A2VEB 	<br>	ADEA125A2VEB 	<br>	ADEA35A2VEB	<br>	ADEA50A2VEB	<br>	ADEA60A2VEB	<br>	ADEA71A2VEB					|	Sky Air |	X50A and X35A [Type C cable](https://www.faikin.au/collections/faikin-cable-1/products/type-c-faikin-and-cable)|
|FTXM20R2V1B|[Perfera wall-mounted](https://www.daikin.co.uk/en_gb/residential/products-and-advice/product-categories/air-conditioners/perfera-wall-mounted.html)|Working with S21 socket - see [#49](https://github.com/revk/ESP32-Faikin/discussions/49)|
|FTXF20D5V1B| Sensira wall-mounted | Working with [ESP8266 port](https://github.com/Sonic-Amiga/ESP8266-Faikin) S403 [Type D cable](https://www.faikin.au/collections/faikin-cable-1/products/type-d-faikin-and-cable)|
|FTXF35D5V1B| Sensira wall-mounted | S403 [Type D cable](https://www.faikin.au/collections/faikin-cable-1/products/type-d-faikin-and-cable) |
|FTXF42D5V1B| Sensira wall-mounted | S403 [Type D cable](https://www.faikin.au/collections/faikin-cable-1/products/type-d-faikin-and-cable) |
|FVXG25K2V1B <br> FVXG35K2V1B <br> FVXG50K2V1B| Nexura Series Floor Standing Unit | No radiant heating control (as with official controller) S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1) |
|FVXS25KV1A <br> FVXS35KV1A <br> FVXS50KV1A <br> FVXS35LV1A <br> FVXS45LV1A <br> FVXS50LVMA <br> FVXS60LVMA <br> FVXS71LVMA <br> FVXS71HVMA | Floor standing L-series | S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)|
|FVQ100CVEB <br> FVQ100CVEB4 <br> FVQ125CVEB <br> FVQ125CVEB4 <br> FVQ140CVEB <br> FVQ140CVEB4 <br> FVQ50CVE <br> FVQ50CVE4 <br> FVQ60CVE <br> FVQ60CVE4 <br> FVQ71CVEB <br> FVQ71CVEB4|SkyAir floor standing| X50A [Type C cable](https://www.faikin.au/collections/faikin-cable-1/products/type-c-faikin-and-cable)|
|FDXS25EAVMB <br/> FDXS12LVJU| Concealed ceiling unit | S21, Older unit (2006) |
|FDXS50CVMA| Slim Concealed Ceiling Unit | S21 |
|FDXS50CVMB| Slim Concealed Ceiling Unit | S21, Older unit (2008) |
|FTXJ20A2V1BW | Daikin Emura 3 | [Photos](https://github.com/revk/ESP32-Faikin/issues/54) - bought an EKRS21 cable, had to join s21 male-to-male - [More photos to open the device](https://github.com/revk/ESP32-Faikin/discussions/525) |
|FTXJ35A2V1BB<br>FTXJ25A2V1BB | Daikin Emura 3 | See this [Topic](https://github.com/revk/ESP32-Faikin/issues/434#issuecomment-2317745441) Take care with PIN assignment |
|FTXSxxG2V1B| Daikin Perfera | S21 socket with no 5V power (only 14.5). TTL 3.3V compatible. Does not allow: Powerful and Eco modes control and reporting, Power consumption, FAN quiet mode, presence sensor. Fan, Mode, Power, H and V swing, Ext-Int-Coil temp, compressor idle state working|
|FTXPxxMxxxxx| Daikin Comfora| S21 (no lead installed), does not work with 3.3V signals. Works with 5V signal or open drain signal. See [#62](https://github.com/revk/ESP32-Faikin/issues/62)|
|FTXS50JVMA| 2010 wall-mount | S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)|
|FTX25K2V1B||Needs newest model, with 5V Tx working|
|CTXMxxRxV1B| Perfera 2022 | new (smaller) S21 port (PAP-05V-S), original Daikin adaptor cable to old S21 P/N: EKRS21, all 5 cables need to be connected, usable place for original Wi-Fi module 45mm X 36mm (cut PCB to size) below metal shield ([pictures](https://mega.nz/folder/aBlETAwZ#UwIzLawwljJ0Xh9-jTLTZw)) |
|FTXMxxRxV1B| Perfera 2022 | new (smaller) S21 port (PAP-05V-S), original Daikin adaptor cable to old S21 P/N: EKRS21, all 5 cables need to be connected, usable place for original Wi-Fi module 45mm X 36mm (cut PCB to size) below metal shield ([pictures](https://mega.nz/folder/aBlETAwZ#UwIzLawwljJ0Xh9-jTLTZw)) |
|FTXS35CVMB8| Old 2006 wall mount model | connection via S21 port, all seems to be working except for "Powerful" mode. Home Leave, Silent and Sensor are not available options |
|FTXS35GVMA| 2010 Wall-Mount | S21 port. Fits perfectly inside the case.|
|FNA25A2VEB9| FAN-A9 Concealed floor standing unit | Type C cable on faikin.au (X50A and x35A)|
|FNA35A2VEB9| FAN-A9 Concealed floor standing unit | S21 port, ducted outside of unit. Note that on the version commercialized in France (Europe ?), there is no S21 port outside the unit. Wiring has to be done with X50A (Type F) and X35A connectors. Everything works perfectly.|
|FBA71BVLT| Ceiling(TW) | X50A with X35 |
|CDXS35EAVMA <br/> CDXS18LVJU | Ceiling casette | S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1) |
|CDXS50DVMT| Ceiling(TW) | Original S21 adaptor (JST EKR-5) |
|FTXS25DVMT| Wall-Mount(TW) | Original S21 adaptor (JST EKR-5) |
|FTXV**SVLT| Wall-Mount(TW) | Original S21 adaptor (JST EKR-5) |
|FTXM**RVLT| Wall-Mount(TW) | Original S21 adaptor (JST EKR-5) |
|FDXV**RVLT| Wall-Mount(TW) | Original S21 adaptor (JST EKR-5) |
|FTXM**VVLT| Wall-Mount(TW) | Mini S21 port (JST PAP-05V-S) |
|FTHF40VVLT| Wall-Mount(TW) | S403 Connector (JST PAP-10V-S) |
|FTHF20RVLT| Wall-Mount(TW) | S403 Connector (JST PAP-10V-S) |
|FTKS35DVMT| Wall-Mount | Old Model(2005)|
|FBQ50C7VEB| Concealed Ceiling Unit | Uses X50 port |
|FBQ100C7VEB| Concealed Ceiling Unit | Uses X50A port & X35A (type F cable on faikin.au) |
|FTXS71LVMA| |S21 Connector present, I used 4 F-F jumper leads between main board and faikin. |
|FTXA20C2V1BW <br> FTXA25C2V1BW <br> FTXA35C2V1BW <br> FTXA42C2V1BW <br> FTXA50C2V1BW <br> FTXTA30C2V1BW <br/> FTXA20A2V1BW| Stylish |New S21 PA Connector, needs [Type B cable](https://www.faikin.au/products/type-b-faikin-and-cable). Using I2C temperature and humidity sensor.|
|CTXM15R| Perfera 2021 | S21 Connector present, used 1x 5016537, 1x EKRS21. fits perfectly in place of the original Wi-Fi module |
|FTXM20R| Perfera 2021 | S21 Connector present, used 1x 5016537, 1x EKRS21. fits perfectly in place of the original Wi-Fi module |
|FTXR42EV| Wall-Mount | S21 Connector. Everything working correctly except specific humidity modes and outside air renewal of Ururu Sarara models. |
|FTXR12WVJUW9<br>FTXR09WVJUS9<br>FTXR12WVJUS9|Wall-Mount Emura Series| S21 connector, [Type A cable](https://www.faikin.au/products/faikin-and-cable-1). Cable was factory provided. Module easily fits in mounting location for OEM module. |
|FTXS20LVMA<br>FTXS25LVMA<br>FTXS35LVMA<br>FTXS46LVMA<br>FTXS50LVMA<br>FTXS60LVMA<br>FTXS71LVMA<br>FTXS85LVMA<br>FTXS95LVMA| L-series reverse cycle | S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)|
|FTKS20LVMA<br>FTKS25LVMA<br>FTKS35LVMA<br>FTKS46LVMA<br>FTKS50LVMA<br>FTKS60LVMA<br>FTKS71LVMA| L-series cooling only | S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)|
|FTXA42C2V1BW| Wall Mount |S21 - [Type B cable](https://www.faikin.au/products/type-b-faikin-and-cable). Took original Wi-Fi board out and put faikin in its little hole. Fits very nicely.  All features work. | 
|FTXNG09AXVJU| | S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1) or join two s21 (EH) male-to-male cables |
|FVXM25A2V1B<br>FVXM35A2V1B<br>FVXM50A2V1B| Perfera Floor Standing Unit | New S21 PA Connector with pitch 2.0mm. Needs JST-EH5 to PA (JST-PAP-05V-S) cable. Fits in place of the original Wi-Fi module, but also works in parallel of it. |
|FVXMxxA3V1B| Perfera Floor Standing Unit | S21 - [Type B cable](https://www.faikin.au/products/type-b-faikin-and-cable). Fits in place of the original Wi-Fi module. Most things working. Not working: Heat+, Floor Warming mode. The Led/Eye brightness can be changed setting noled to false. |
|FVXM25B2V1B<br>FVXM35B2V1B<br>FVXM50B2V1B| Perfera Wall-Mount | S21 - [Type B cable](https://www.faikin.au/products/type-b-faikin-and-cable) New S21 PA Connector, needs JST EH to PA (PAP-05V-S) cable. I used a JST EH 2 JST EH cable and took the housing off one end and hooked the pins up straight (isolate with tape to prevent shorts!) Pin 4 on the airco had 14v to ground, but seemed to be lacking current and Faikin wouldnt boot. Hooked up pin 1 (5V) on the airco to pin 4 on the Faikin and then it worked. Fits in place of the original Wi-Fi module. |
|FTKS35CVMB8| Wall-Mount | Old Model(2004) S21 Connector 5 pin, reversed connector orientation. |
|FTXS40JVLT| Wall-Mount | S21 - [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)|
|FTXM20PVMA<br>FTXM25PVMA<br>FTXM35PVMA<br>FTXM46PVMA<br>FTXM50PVMA<br>FTXM60PVMA<br>FTXM71PVMA<br>FTXM85PVMA<br>FTXM95PVMA<br>| Cora | S21, [Type A cable](https://www.faikin.au/products/faikin-and-cable-1) |
|CTXM15A2V1B <br> FTXM20A2V1B <br> FTXM25A2V1B <br> FTXM35A2V1B <br> FTXM42A2V1B <br> FTXM50A2V1B <br> FTXM60A2V1B <br> FTXM71A2V1B <br> | Perfera 2024 | S21 port, use [Type B cable](https://www.faikin.au/products/type-b-faikin-and-cable). Faikin fits in original Wi-Fi module location (PCB must be cut to size). Can also be mounted below mainboard box if you want to preserve the original Wi-Fi module, below the box on the bottom right there is a black plastic tab/wedge pointing to the rear of the unit on which the Faikin can be mounted with double sided tape. All options are available including demand-control (multi-split with 4MXM80A2V1B9). |
|FTXM46RVMZ| Wall-Mount | S403 Connector present, requires 5V signals, used 5x F-F dupont jumper cables then connected to header |
|CTXA15AW <br/> CTXA15A2V1BW| Stylish Wall-Mount | New S21 PA Connector, needs JST EH to PA (PAP-05V-S) cable. Using I2C temperature and humidity sensor. |
|FTXAxxC2V1Bx| Stylish Wall-Mount | S21 (new style JST PAP-05V-S connector so requires a cable with that or the EKRS21 to convert it back to JST EH-5; pinout is the same either way). Built-in Wi-Fi has its own connector, not S21, so I left that alone. I used EHR-5, BEH-001T-P0.6, PAP-05V-S, SPHD-001T-P0.5 and 22 AUD multicore to make a cable (crimp tool required). Ideal cable length is 35-37cm. There's space underneath the end wiring panel to tape the Faikin to. Can alternatively use cable that comes with original Wi-Fi BRP069C4x|
|FTXMxxA2V1B| Perfera 2024 | S21 Connector present |
|FTXMxxA5V1B| Perfera 2024 | S21 with 2.0mm JST-PA Connector present, space on the right side near the thermistor. [Type B cable](https://www.faikin.au/products/type-b-faikin-and-cable) |
|ATX35JV1B| Daikin 'Siesta' Wall-mount | No native S21, used a KRP980B1 wired remote interface board. |
|FTXS35K3V1B| Wall-mount | Native S21, used an ESP C3 supermini with a transformer from 14Vcc to 5Vcc and a logic TTL converter for Rx and Tx. |
|FTKU35BV1MF| Daikin Deluxe (Wall-Mount) | S21 Connector present, used 30cm 5pin JST EHR 2.5mm to Dupont cable. Powerful, Eco+ mode not support |
|ATXD25A| Siesta Wall-Mount | Used S403 Connector [with a pin-to-pin custom cable](https://github.com/revk/ESP32-Faikin/issues/208#issuecomment-2173356231)|
|ATXF25E| Siesta Wall-Mount | Used S403 Connector [with a pin-to-pin custom cable](https://github.com/revk/ESP32-Faikin/issues/208#issuecomment-2173356231)|
|FTXMxxR2V1B| Perfera Wall-Mount | S21 Connector on upper PCB at the upper side - isolated from mains - PAP connector - 5V supply voltage available and working fine with a ESP32 WROOM |
|FTXM35R| Perfera Wall-Mount | Used the new S21 JST-PA Connector with 2.0mm pitch, [see pictures for details](https://imgur.com/a/8W8kXKi).|
|ATXC25CV1B| Wall-mount | Native S21, used an ESP C6 with a bump converter from 14Vcc to 5Vcc and a logic TTL converter for Rx and Tx. Not all queries working - getting NAK from S21 for RH/RI/Ra/RL queries |
|FTXF35C5V1B| Wall-mount 2021/06 | Native S21, the supplied connector did not work. But a set of female to female dupont cables did the job. 
|FTXG26EV1BW| Wall-Mount | Native S21, the supplied connector did work but a female to female cables required.|
|FTXG35LV1BW| Wall-Mount | Native S21, cable included and fits inside dedicated compartment| 
|FTXF35E5V1B| Sensira Wall-Mounted | S403 connector [Outback digital type D cable](https://www.faikin.au/collections/faikin-cable-1/products/type-d-faikin-and-cable)|
|CTXM20RVMA<br>CTXM25RVMA<br>CTXM35RVMA<br>CTXM46RVMA |Australian indoor wall mounted 2.5/3.5kW Cora unit for R32 multi split system| [Type D cable](https://www.faikin.au/collections/faikin-cable-1/products/type-d-faikin-and-cable)|,  S403 connector with XAP-10V-1 connector. [Very likely will work on CT(X/K)M(20/25/35/42)RVMA](https://github.com/revk/ESP32-Faikin/issues/208#issuecomment-2277969191) |
|CTXM50RVMA<br>CTXM60RVMA<br>CTXM71RVMA S403 |Cora|[S403 Type E cable](https://www.faikin.au/collections/faikin-cable-1/products/type-e-faikin-and-cable)|
|CTXM85RVMA<br>CTXM95RVMA |Cora|S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)|
|CTXM20RVMA<br>CTXM60RVMA<br>CTXM50RVMA| Australian indoor wall mounted 6kW Cora unit for R32 multi split system|S403 connector with [slightly misfitting](https://github.com/revk/ESP32-Faikin/issues/208#issuecomment-2277969191) JST PAP-10V-S connector. Very likely will work also on CT(X/K)M(60/71)RVMA. CTXM50RVMA basic controls only work not econo, powerful, quiet etc.. CTXM50RVMA uses [Type E cable](https://www.faikin.au/collections/faikin-cable-1/products/type-e-faikin-and-cable)|
|FTXS42JV1B| Wall-Mounted | S21 connector - Tested with ESP8266 fork|
|FTXC35BV1B| Wall-Mount | Model 2019, S21, used original Daikin-Cables from BRP069B41 (4 leads)|
|ATXF35D5V1B| Wall-Mount | Model 2022, S21, used original Daikin-Cables from BRP069B41 (4 leads)|
|FX60GV1B| Wall-Mounted | S21 connector - Tested with ESP8266 fork|
|FTXB12AXVJU|Wall-Mount (US)|CN_WIRED connector|
|FTXB18AXVJU|Wall-Mount (US)|CN_WIRED connector|
|FTX12AXVJU|Wall-Mount|S21 (Type A - Fits Jumper Cables)|
|FTX12NMVJU|Wall-mount, US, digital interface|S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)|
|ATXS25G| Wall-Mounted | S21 connector|
|FTC35NV14| Wall-Mounted | S403 socket present, used [THIS](https://www.faikin.au/collections/faikin-cable-1/products/type-e-faikin-and-cable) cable (Type E), all modes working.|
|FTM35JV14<br>FTM50JV14 | Wall-Mounted | S21 socket present, used [THIS](https://www.faikin.au/products/faikin-and-cable-1) cable (Type A), Powerful mode not working, all other modes ok.|
|FTV15AXV14<br>FTV20AXV14 | Wall-Mounted | CN_WIRED socket present, used [THIS](https://www.faikin.au/collections/faikin-cable-1/products/type-g-faikin-and-cable) cable (Type G), all modes working.|
|3WM05J-AILFA-R56<br>3WM07J-AILFA-R56 | Wall-Mounted, Control board model 4017046 | CN_WIRED socket present, used [THIS](https://www.faikin.au/collections/faikin-cable-1/products/type-g-faikin-and-cable) cable (Type G), all modes working.|
|FBQ71C7VEB |Ducted|Has X50 port, but port is disabled - Tried with ESP8266 port - DOES NOT WORK|
|FTXV35UVMA| Wall-Mount | Native S21. Econo, Powerful, Stream/filter, Sensor mode, Comfort mode, Quiet outdoor all toggle off.|
|FTXS20D3VMW| Wall-Mount 2008 model | Native S21 (cable not provided), Powerful mode does not work, all other modes ok.|
|FTXG35EV1BW| Wall-Mount 2007 model | Native S21 (cable not provided), Powerful mode does not work, all other modes ok.|
|FDXM60F9/FDXM50F3| Slim Ducted | Uses X50 port, requires a cable. Used the one from the previous offical Wi-Fi Unit.|
|GTHT50UV16VZ| Wall-Mounted (Kenya) | S403 connector |
|FVXMxxFV1B9| Perfera Wall-Mount | (old) S21 Connector - note that it's a slightly bigger connector |
|FTXS25K3V1B| Wall Mounted | Used S403 Connector [with a pin-to-pin custom cable](https://github.com/revk/ESP32-Faikin/issues/208#issuecomment-2173356231) |
|FTXS60GV1B| Wall Mounted | S21, powerful not working [#329](https://github.com/revk/ESP32-Faikin/issues/329)|
|FTXS20G2V1B| Wall Mounted | S21, powerful not working [#329](https://github.com/revk/ESP32-Faikin/issues/329)|
|FDXM25F9/FDXM35F9|Ducted|Needs cable, uses X50A port + X35A for powering the Faikin|
|FTKG60TV| Wall-Mount (India) | S403 connector. Used a [JST-XH (10-pin) to Dupont](https://sharvielectronics.com/product/10pin-jst-xh-female-to-jumper-female-wire-2-54mm-pitch-with-20cm-length/) cable. Cable alterations - (1) Removed Pin 2,3,7,8,9,10 (2) Cut off protruding clips  |
|FTYN60GV1A| Wall-Mount | S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1) 2.5mm JST-EH |
|FTYN25DV1A FTYN25GV1A | Wall mount, Australia Control board model 1710564 | Type A S21 present [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)|
|FTYN35DV1A FTYN35GV1A | Wall mount, Australia Control board model 1710610 | Type A S21 present [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)|
|FTY25CVMA<br>FTY25CVMA8 | use control board model 1527351 | S21 present [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)|
|FTY35CVMA<br>FTY35CVMA8 | use control board model 1527368 | S21 present [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)|
|FWT04GATNMV1|Daikin Fan Coil|CN_WIRED connector|
|FWT03CATNMV1<br>FWT04CATNMV1|Fan Coil (wall mounted)|CN_WIRED connector, see [this comment](https://github.com/revk/ESP32-Faikin/issues/240#issuecomment-2854850882) for pinout (the connector on the board is a `JST 2.0 PH 5-pin male` connector)|
|FWT02GT| Daikin Fan Coil | CN_WIR connector interface (slightly different to CN_WIRED)|
|ADEQ100C2VEB|Ducted|[X50A + X35A](https://github.com/revk/ESP32-Faikin/wiki/Wiring#x50a-connector)|
|FFA60A2VEB9|Cassette|[X50A + X35A](https://github.com/revk/ESP32-Faikin/wiki/Wiring#x50a-connector) no swing controls|
|FTXD50JVEA<br>FTKD50/60/71J Series<br>FTXD50/60/71J Series| All use control board model 2P058884 (EX468) | S21 present [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)||
|FTXG25JV1BW<br>FTXG35JV1BW| Wall Mount | S21 [Type A cable](https://www.faikin.au/products/faikin-and-cable-1)|
|FTXF20E5V1B <br> FTXF25E5V1B <br> FTXF35E5V1B <br> FTXF42E5V1B|| [Type-D Faikin cable](https://www.faikin.au/products/type-d-faikin-and-cable)|
|FTKS18AXV1W <br> FTKS18AXVLW <br> FTKS18FVMS <br> FTKS18GV2S <br> FTKS18HV2S <br> FTKS18JV2S <br> FTKS20CAVMB <br> FTKS20CVMB <br> FTKS20CVMB9 <br> FTKS20D2VML <br> FTKS20D2VMW <br> FTKS20D3VML <br> FTKS20D3VMW <br> FTKS20DAVML <br> FTKS20DAVMW <br> FTKS20DVMA <br> FTKS20DVML <br> FTKS20DVMT <br> FTKS20DVMW <br> FTKS09AXV1W <br> FTKS09AXVLW <br> FTKS09DVMS <br> FTKS09GV2S <br> FTKS09HV2S <br> FTKS09JEVJU <br> FTKS09JV2S <br> FTKS12AXV1W <br> FTKS12AXVLW <br> FTKS12DVMS <br> FTKS12GV2S <br> FTKS12HV2S <br> FTKS12JEVJU <br> FTKS12JV2S <br> FTKS15JV2S <br> FTKS20DVMW9 <br> FTKS20GVLT <br> FTKS20GVLT8 <br> FTKS20JVLT <br> FTKS20KVLT <br> FTKS20KVMA <br> FTKS20LVMA <br> FTKS22MVLT <br> FTKS24AXV1W <br> FTKS24AXVLW <br> FTKS24FVMS <br> FTKS24GV2S <br> FTKS24HV2S <br> FTKS24JV2S <br> FTKS25AXV1H <br> FTKS25BVMB <br> FTKS25CAVMB <br> FTKS25CVMB <br> FTKS25CVMB8 <br> FTKS25CVMB9 <br> FTKS25D2VML <br> FTKS25D2VMW <br> FTKS25D3VML <br> FTKS25D3VMW <br> FTKS25DAVML <br> FTKS25DAVMW <br> FTKS25DVM<br>FTKS25DVM4 <br> FTKS25DVMA <br> FTKS25DVML <br> FTKS25DVMT <br> FTKS25DVMW <br> FTKS25DVMW9 <br> FTKS25EVMA <br> FTKS25EVMA4 <br> FTKS25EVMV <br> FTKS25GVLT <br> FTKS25GVLT8 <br> FTKS25GVM4 <br> FTKS25GVMA <br> FTKS25GVMV <br> FTKS25JVLT <br> FTKS25JVMG <br> FTKS25JVMG9 <br> FTKS25KVLT <br> FTKS25KVM <br> FTKS25KVMA <br> FTKS25LVMA <br> FTKS25LVMG <br> FTKS28FVMS <br> FTKS28GV2S <br> FTKS28HV2S <br> FTKS28JV2S <br> FTKS28MVLT <br> FTKS30GVLT8 <br> FTKS30JVLT <br> FTKS30KVLT <br> FTKS33HV2S <br> FTKS33JV2S <br> FTKS35AXV1H <br> FTKS35BVMB <br> FTKS35CAVMB <br> FTKS35CVMB <br> FTKS35CVMB8 <br> FTKS35CVMB9 <br> FTKS35D2VML <br> FTKS35D2VMW <br> FTKS35D3VML <br> FTKS35D3VMW <br> FTKS35DAVML <br> FTKS35DAVMW <br> FTKS35DVM <br> FTKS35DVM4 <br> FTKS35DVMA <br> FTKS35DVML <br> FTKS35DVMT <br> FTKS35DVMW <br> FTKS35DVMW9 <br> FTKS35EVMA <br> FTKS35EVMA4 <br> FTKS35EVMV <br> FTKS35GVLT <br> FTKS35GVM4 <br> FTKS35GVMA <br> FTKS35GVMV <br> FTKS35JVMG <br> FTKS35JVMG9 <br> FTKS35KVM <br> FTKS35KVMA <br> FTKS35LVMA <br> FTKS35LVMG <br> FTKS36MVLT <br> FTKS40JVLT <br> FTKS40MVLT <br> FTKS42GVLT <br> FTKS42JVMG <br> FTKS42JVMG9 <br> FTKS46LVMA <br> FTKS50AXV1H <br> FTKS50BVMA <br> FTKS50BVMA8 <br> FTKS50BVMA9 <br> FTKS50BVMB <br> FTKS50D2V1L <br> FTKS50D2V1W <br> FTKS50DVMT <br> FTKS50EV1B <br> FTKS50FV1B <br> FTKS50FVLT <br> FTKS50FVM <br> FTKS50FVM4 <br> FTKS50FVMA <br> FTKS50FVMV <br> FTKS50GVM4 <br> FTKS50GVMA <br> FTKS50GVMG <br> FTKS50GVMG4 <br> FTKS50GVMV <br> FTKS50HVM <br> FTKS50JAVLT <br> FTKS50JVLT <br> FTKS50JVMA <br> FTKS50JVMG <br> FTKS50JVMG9 <br> FTKS50KAVMA <br> FTKS50KVM <br> FTKS50KVMA <br> FTKS50LVMA <br> FTKS50LVMG <br> FTKS50MVLT <br> FTKS60AXV1H <br> FTKS60BVMA <br> FTKS60BVMA8 <br> FTKS60BVMA9 <br> FTKS60BVMB <br> FTKS60DVMT <br> FTKS60EV1B <br> FTKS60FV1B <br> FTKS60FVLT <br> FTKS60FVM <br> FTKS60FVM4 <br> FTKS60FVMA <br> FTKS60FVMV <br> FTKS60GVM4 <br> FTKS60GVMA <br> FTKS60GVMG <br> FTKS60GVMG4 <br> FTKS60GVMV <br> FTKS60HVM <br> FTKS60JAVLT <br> FTKS60JVLT <br> FTKS60JVMA <br> FTKS60JVMG <br> FTKS60JVMG9 <br> FTKS60KAVMA <br> FTKS60KVM <br> FTKS60KVMA <br> FTKS60LVMA <br> FTKS60LVMG <br> FTKS60MVLT <br> FTKS70JVLT <br> FTKS70MVLT <br> FTKS71BAVMB <br> FTKS71BVMA <br> FTKS71BVMA8 <br> FTKS71BVMA9 <br> FTKS71BVMB <br> FTKS71DVMT <br> FTKS71EV1B <br> FTKS71FV1B <br> FTKS71FVLT <br> FTKS71FVM <br> FTKS71FVM4 <br> FTKS71FVMA <br> FTKS71FVMV <br> FTKS71GVM4 <br> FTKS71GVMA <br> FTKS71GVMV <br> FTKS71HVM <br> FTKS71HVMG <br> FTKS71HVMG4 <br> FTKS71JVMA <br> FTKS71JVMG <br> FTKS71JVMG9 <br> FTKS71KAVMA <br> FTKS71KVM <br> FTKS71KVMA <br> FTKS71LVMA <br> FTKS71LVMG <br> FTKS80MVLT <br> FTKS85HVM <br> FTKS85JVMG <br> FTKS85JVMG9 <br> FTKS90MVLT <br> FTKS09AXV1W <br> FTKS09AXV1W <br> FTKS09AXVLW <br> FTKS09AXVLW <br> FTKS09DVMS <br> FTKS09GV2S <br> FTKS09HV2S <br> FTKS09JEVJU <br> FTKS09JV2S <br> FTKS12AXV1W <br> FTKS12AXV1W <br> FTKS12AXVLW <br> FTKS12AXVLW <br> FTKS12DVMS <br> FTKS12GV2S <br> FTKS12HV2S <br> FTKS12JEVJU <br> FTKS12JV2S <br> FTKS15JV2S || S21, [Type A cable](https://www.faikin.au/products/faikin-and-cable-1), fits inside the case. <br> Only confirmed on FTXD50JVEA, but based on [service manual](https://www.nodevice.com/service-manuals/conditioners/daikin/ftkd50jve/874292) the other listed series use the same board so should also work.|
|CVXM20A3V1B| Perfera (Floor-standing) | New S21 PA Connector, needs JST EH to PA (PAP-05V-S) cable. Using I2C temperature and humidity sensor. |
|FTXB35C2V1B| Wall mounted | S403 [Type D cable](https://www.faikin.au/collections/faikin-cable-1/products/type-d-faikin-and-cable)|
|FVXS25FV1B| Floor standing / low wall mount | S21 - Type A cable, Outdoor unit 5MXS90E3V3B.|

# Known incompatible models

|Model|Notes|
|-----|-----|
|FBQ125KMV2C|Blue X50A is inactive|
|FBQ42AVL|Blue X50A is inactive|
|FBQ48AVL|Blue X50A is inactive|
|FBQH05AA|Blue X50A is inactive|
|FBY125BMV2C|Blue X50A is inactive|
|FBY125DQV2C|Blue X50A is inactive|
|FDYQ100KAV1|Blue X50A is inactive|
|FDYQ100KV1|Blue X50A is inactive|
|FDYQ125KAV1|Blue X50A is inactive|
|FDYQ125KV1|Blue X50A is inactive|
|FDYQ160KAV1|Blue X50A is inactive|
|FDYQ160KV1|Blue X50A is inactive|
|FDYQ71FAV1|Blue X50A is inactive|
|FDYQ71FV1|Blue X50A is inactive|
|FDYQN100KAV1|Blue X50A is inactive|
|FDYQN100KBV1|Blue X50A is inactive|
|FDYQN100KV1|Blue X50A is inactive|
|FDYQN125KAV1|Blue X50A is inactive|
|FDYQN125KBV1|Blue X50A is inactive|
|FDYQN125KV1|Blue X50A is inactive|
|FDYQN160KAV1|Blue X50A is inactive|
|FDYQN160KBV1|Blue X50A is inactive|
|FDYQN160KV1|Blue X50A is inactive|
|FDYQN71FAV1|Blue X50A is inactive|
|FNBD05AA|Blue X50A is inactive|
|FNBQD05AA|Blue X50A is inactive|
|FNBQF05AA|Blue X50A is inactive|
|FNDQF05AA|Blue X50A is inactive|
|FBY125EQCV2C|Blue X50A is inactive|
|FHYB125FQA|Blue X50A is inactive|
|FBQ205BA|Blue X50A is inactive|
|FNBQ205AAD|Blue X50A is inactive|
|FNBQ205BA|Blue X50A is inactive|
|FDMG100BV1S|No compatible ports|
|FDMG125BV1S|No compatible ports|
|FDMG140BV1S|No compatible ports|
|FDY100FV1A (till 0110299)|No compatible ports|
|FDY125FV1B (till 1020203)|No compatible ports|
|FDY140FV1 (till 1020543)|No compatible ports|
|FDY45FV1 (till 0050242)|No compatible ports|
|FDY60FV1A (till 0110640)|No compatible ports|
|FDY71FV1A (till 1010677)|No compatible ports|
|FDY90FV1 (till 0110640)|No compatible ports|
|FDYM04FAV1|No compatible ports|
|FDYM04FAVAL|No compatible ports|
|FDYM05FAV1|No compatible ports|
|FDYM05FAVAL|No compatible ports|
|FDYM06FAV1|No compatible ports|
|FDYM06FAV1S|No compatible ports|
|FDYM06FAVAL|No compatible ports|
|FDY100FV1A (from 0110300)|No compatible ports|
|FDY100KFV1|No compatible ports|
|FDY100LV1|No compatible ports|
|FDY125FV1B (from 1020204)|No compatible ports|
|FDY125KFV1|No compatible ports|
|FDY125LV1|No compatible ports|
|FDY140FV1 (from 1020544)|No compatible ports|
|FDY160KFV1|No compatible ports|
|FDY160LV1|No compatible ports|
|FDY200LV1|No compatible ports|
|FDY250LV1|No compatible ports|
|FDY45FV1 (from 0050243)|No compatible ports|
|FDY60FV1A (from 0110641)|No compatible ports|
|FDY71FV1A (from 1010678)|No compatible ports|
|FDY71KFV1|No compatible ports|
|FDY71LV1|No compatible ports|
|FDY90FV1 (from 0110641)|No compatible ports|