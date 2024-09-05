# HTTP API endpoints

This description is based on reverse engineering Daikin BRP068B41 controller. Can be used for two purposes:
1. Linking S21 commands to values, presented by this API
2. Implementing this API in Faikin for compatibility with existing automation systems, relying on this API

List of these endpoints has been obtained by reverse engineering Daikin online controller android app. Responses listed are produced by a simulated FTXF20D5V1B. Simulator profile is based on a real unit.

### Query resut

Every query returns a ret= value, containing result code. From Daikin online controller app, the following codes are known:
* UNKNOWN
* OK - operation completed successfully
* NG
* IMPOSSIBLE
* ACCOUNT_NG
* PMODE_NG
* LOCK_NG
* SERIAL_NG
* NO_RECORD
* PART_OK
* ADV_NG
* THROUGH
* NOT_DEVICE_TOKEN
* LPW_NG - Lock Password Not Good ???
* PARAM_NG (Parameters not good) - invalid GET query arguments given
* INTERNAL_NG
* STATUS_NG

## "Get" queries

### /aircon/get_control_info
Response: ret=OK,pow=0,mode=3,adv=,stemp=22.5,shum=0,dt1=25.0,dt2=M,dt3=22.5,dt4=25.0,dt5=25.0,dt7=25.0,dh1=AUTO,dh2=50,dh3=0,dh4=0,dh5=0,dh7=AUTO,dhh=50,b_mode=3,b_stemp=22.5,b_shum=0,alert=255,f_rate=5,f_dir=0,b_f_rate=5,b_f_dir=0,dfr1=5,dfr2=5,dfr3=5,dfr4=5,dfr5=5,dfr6=5,dfr7=5,dfrh=5,dfd1=0,dfd2=0,dfd3=0,dfd4=0,dfd5=0,dfd6=0,dfd7=0,dfdh=0

* pow - Power on state: 0 = Off, 1 = On
* mode - Operation mode: 0 = Fan, 1 = Heat, 2 = Cool, 3 = Auto, 4 = Humidify, 7 = Dry
* shum - Humidity setting: 0 = Off, AUTO_L = Low, AUTO = Standard, AUTO_H = High, CONTINUE = Continuous

### /aircon/get_demand_control
Response:
ret=OK,type=0

### /aircon/get_price
Response:
ret=OK,price_int=27,price_dec=0

### /aircon/get_program
Response:
ret=PARAM NG,msg=404 Not Found

Not supported

### /aircon/get_target
Response:
ret=OK,target=0

### /aircon/get_day_power_ex
Response:
ret=OK,curr_day_heat=0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0,prev_1day_heat=0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0,curr_day_cool=0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0,prev_1day_cool=0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0/0

### /aircon/get_sensor_info
Response:
ret=OK,htemp=24.5,hhum=-,otemp=20.5,err=0,cmpfreq=42

Get sensor values (temperature, humidity, etc)

### /aircon/get_scdltimer_body?target=<integer>
Response:
ret=OK,format=v1,target=1,en_scdltimer=1,moc=0,tuc=0,wec=0,thc=0,frc=0,sac=0,suc=0

Parameters: target - timer ID from 1 to 3

### /aircon/get_scdltimer
Response:
ret=PARAM NG,msg=404 Not Found

Not supported

### /aircon/get_scdltimer_info
Response:
ret=OK,format=v1,f_detail=total#18;_en#1;_pow#1;_mode#1;_temp#4;_time#4;_vol#1;_dir#1;_humi#3;_spmd#2,scdl_num=3,scdl_per_day=6,en_scdltimer=0,active_no=1,scdl1_name=,scdl2_name=,scdl3_name=

### /aircon/get_week_power_ex
Response:
ret=OK,s_dayw=5,week_heat=0/0/0/0/0/0/0/0/0/0/0/0/0/0,week_cool=0/0/0/0/0/0/0/0/0/0/0/0/0/0

### /aircon/get_week_power
Response:
ret=OK,today_runtime=27,datas=0/0/0/0/0/0/0

### /aircon/get_year_power
Response:
ret=OK,previous_year=0/0/0/0/0/0/0/0/0/0/0/0,this_year=0/0/0/0/0/0/0/391

### /aircon/get_year_power_ex
Response:
ret=OK,curr_year_heat=0/0/0/0/0/0/0/0/0/0/0/0,prev_year_heat=0/0/0/0/0/0/0/0/0/0/0/0,curr_year_cool=0/0/0/0/0/0/0/0/0/0/0/0,prev_year_cool=0/0/0/0/0/0/0/0/0/0/0/0

### /aircon/get_model_info
Response:
ret=OK,model=135D,type=N,pv=2,cpv=2,cpv_minor=00,mid=NA,humd=0,s_humd=0,acled=0,land=0,elec=1,temp=1,temp_rng=0,m_dtct=0,ac_dst=--,disp_dry=0,dmnd=0,en_scdltmr=1,en_frate=1,en_fdir=1,s_fdir=1,en_rtemp_a=0,en_spmode=0,en_ipw_sep=0,en_mompow=0,en_onofftmr=1

A/C model info and optional features:

* model=[string]<BR>
[model code](Model-codes), as reported by [FC](S21-Protocol#fc-command) command. Four ASCII characters, reported by the A/C, are passed with no changes. The code reads as a hexadecimal number, which supposedly can be looked up in Daikin's internal model database.
* type=[character]<BR>
Can be C or N, depending on [F2](S21-Protocol#f2-command) byte 1 bit 3. Unknown.
* pv=[integer]<BR>
Conditioner protocol version, as reported by [F8](S21-Protocol#f8-command) command.
* cpv=2<BR>
Controller Protocol Version, or Current Protocol Version. "Daikin online controller" app checks this instead of pv. Meaning of this is a guess, based on experiments and app's usage. My BRP069B41 sets cpv=0 in response to any other version than 2, reported by F8. Perhaps the controller should actually know pv version number, and 0 is a fallback with minimum functionality.
* cpv_minor=[string]<BR>
Controller/Current Protocol Version minor number. "Daikin online controller" app checks for cpv=3,cpv_minor="00" (yes, string comparison) in couple of places, related to password and "demand" mode.
* mid=[string]<BR>
My controller reports mid=NA for v2 protocol. The app checks for mid=W for protocol versions 0 and 1, something to do with temperature ranges. Not understood (yet) due to extremely obfuscated code. Perhaps only valid for protocols v0 and v1, with 'NA' being 'not applicable'
* humd=[boolean]<BR>
"Humidify" operation mode is available
* s_humd=[integer]<BR>
Humidity target setting availability
From "Daikin online controller" app disassembly, the integer value is actually bit flags:
  * bit 0 Humidity setting is available in "Auto" mode
  * bit 1 Humidity setting is available in "Cool" mode
  * bit 2 Humidity setting is available in "Heat" mode
  * bit 3 Humidity setting is available in "Fan" mode
  * bit 4 Humidity setting is available in "Dry" mode
  * bit 5 Humidity setting is available in "Humidify" mode
  * bit 7 Humidity setting is available in principle. If disabled, the app doesn't present target humidity selection.
* acled=[boolean]<BR>
Depends on [FK](#S21-Protocol#fk-command) byte 0 bit 2. Perhaps provides LED control availability. No references found in "Daikin online controller" app.
* land=[boolean]<BR>
"Laundry" operation mode is available. The app doesn't really handle this mode; only decoded name was found.
* elec=[boolean]<BR>
Depends on [FK](#S21-Protocol#fk-command) byte 1 bit 0. Not used by the app.
* temp=[boolean ?]<BR>
Unknown, no S21 command found, no use in the app
* temp_rng=[boolean]<BR>
Depends on [FK](#S21-Protocol#fk-command) byte 1 bit 2. Specifies available temperature ranges for certain operation modes, but only for protocol v2 and only if reg=jp parameter is present (japanese controller version required ?). Due to extremely obfuscated app code it's difficult to establish which modes would use which ranges.
* m_dtct=[boolean]<BR>
Depends on [FK](#S21-Protocol#fk-command) byte 1 bit 3. Perhaps stands for "motion detector present" AKA "Intelligent eye", but unconfirmed. The app doesn't use this parameter.
* ac_dst=[string]<BR>
Depends on [FK](#S21-Protocol#fk-command) byte 2 bit 0. Value of 0 is reported as "jp", value of 1 is "--". Clearly relates to region (jp or EU ?), but the app ignores this particular setting; and experiments show no connection with reg= in /common/get_basic_info.
* disp_dry=[boolean ?]<BR>
Totally unknown.
* dmnd=[boolean ?]<BR>
Demand mode available ? Related S21 functionality isn't known.
* en_scdltmr=[integer]<BR>
Supposedly a weekly schedule timer availability flag.<Br> The app knows two values: 1 and 2. Probably the number specifies timer API version (see [/aircon/get_scdltimer_info](Daikin-online-controller-reverse-engineering#airconget_scdltimer_info).
Since this feature is quite complex, it's most likely implemented by controller itself, and does not map to any S21 functionality.
* en_frate=[boolean]<BR>
Fan speed control is available<BR>
* en_fdir=[boolean]<BR>
Fan direction (swing) control is available<BR>
* s_fdir=[integer]<BR>
Available swing directions (bitmask). Bit 0 = vertical, bit 1 = horizontal<BR>
These three bits are encoded in response to [FK](S21-Protocol/fk-command) command. Daikin apps present fan controls depending on these values.
* en_rtemp_a=[boolean]
Unknown, no usage found.
* en_spmode=[integer ?]<BR>
Most likely stands for "enable special modes". Should somehow specify which modes are available (Powerful, Eco, Comfort, Streamer, etc). Perhaps bit mask. But i failed to get any other value than zero on my BRP069B41 with simulator, even with profiles of conditioners, which clearly have full support.
* en_ipw_sep=[boolean]<BR>
Something to do with password lock. Controller's feature, not related to S21.
* en_mompow=[boolean]<BR>
Unknown. Not used by app.
* en_onofftmr=[boolean]<BR>
On/off timer presence ? But not confirmed.

The following parameters are not reported by my controller, but i found them in app disassembly:

* en_frate_auto=[boolean]<BR>
Specifies whether the A/C has "Auto" fan speed option. For protocol v2 defaults to 1 if not present.
* en_frate_silent=[boolean]<BR>
Specifies whether the A/C has "Silent" fan speed option. For protocol v2 defaults to 1 if not present.
* frate_steps=[integer]<BR>
Specifies how many fixed fan speeds (1 to 5, i. e. low to high) are available:

| frate_steps | Speeds |
| ----------- | ------ |
| empty value   | None
| 2             | 1, 5
| 3             | 1, 3, 5
| anything else | 5

If not present, all speeds 1-5 are available
* cmlmt_h=[float]<BR>
  Maximum allowed temperature for Cool mode (non-japanese version). Defaults to 32.
* cmlmt_l=[float]<BR>
  Minimum allowed temperature for Cool mode (non-japanese version). Defaults to 18.
* hmlmt_h=[float]<BR>
  Maximum allowed temperature for Heat mode (non-japanese version). Defaults to 30.
* hmlmt_l=[float]<BR>
  Minimum allowed temperature for Heat mode (non-japanese version). Defaults to 10.
* subtype=[string]<BR>
  If the value is "qa", temperature range of {cmlmt_h, hmlmt_l} will be used for Auto mode. Otherwise defaults to {30, 18}.
* reg=[string]
  The app checks for reg=jp in multiple places; certain capabilities depend on it a lot. Looks like denotes a japanese version, but needs japanese controller. It's unclear whether reg= has any relationship with dst= parameter.

### /aircon/get_timer
Response:
ret=PARAM NG,msg=404 Not Found

Not supported

## "Set" queries

### /aircon/set_control_info

Description: TBD

### /aircon/set_demand_control

### /aircon/set_price
Parameters: price_int=[integer],price_dec=[integer]

Provided values are stored in controller's NVRAM and provided back in /aircon/get_price. No S21 commands are issued

### /aircon/set_program

### /aircon/set_target

### /aircon/set_scdltimer_body

### /aircon/set_scdltimer

### /aircon/set_scdltimer_info

### /aircon/set_special_mode

### /aircon/set_timer
