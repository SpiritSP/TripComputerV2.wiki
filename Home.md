# WEB CLI

## Send raw command
Вы можете отправить UDS запрос в CAN в виде: 

**RAW**`adr`,`cmd`

`adr` - десятичное значение адреса получателя `cmd` - HEX команда

Например: `RAW18,1101`  Отправит команду 0x1101 (hard reset) на адрес 18=0x12 (DME)

> команд может быть несколько, указывать через запятую, между командами может быть указана значение паузы в мсек

**RAW**`adr`,`cmd`,p`delay`,`cmd`,`cmd`...

Например: `RAW18,1001,p500,1003,p100,1101` Отправит команду 0x1001, пауза 500мс, команда 0x1003, пауза 100мс, команда 0x1101

## Команды отправляемые на дисплей

## PS* - команды начинаются на PS


### PSREBOOT

	перезагрузить экран
	Возвращает: PS:OK через 1сек перезагружается

### PSMSG`typ`,`color`,`timeout`,`confirm`:`Text`
	
	PSMSG	- команда (если пустая то уведомление закрываем)
	typ	- тип уведомления (число uint8_t), если 0 то уведомление закрываем
	color	- цвет фона уведомления (uint16_t HEX=FFFFFF), если 0 то цвет по умолчанию серый
	timeout	- таймаут после которого окно с уведомлением автоматически закроется (число uint8_t), секунды. 0 - не закроется
	confirm - 1/0 ожидать ли подтверждение пользователя
	Text	- текст для отображения
	Пример: PSMSG1,007C10,0,0:Hello
	Возвращает: PS:OK или PS:ERR0 если команда не полная, PS:ERR1 если устройство не готово принимать пуши
	

### PSB`value`

	установить яркость экрана
	PSB	- команда (если пустая то вернет значение яркости)
	value	- значение яркости от 0 до 16 (значения больше игнорируются)
		если значение 0 то дисплей отключится до касания
	Возвращает: PS:Bval val-значение яркости (Пример: PS:B10)


# BLE-Terminal

Внимание! Команды case sensitive!

## Запрос значений параметров

### Запрос одного параметра
Чтобы запросить 1 параметр, просто отправляем его номер. Например 1
Возвращает P1,00.1 где 00.1 - значение согласно math и precision конфига

### Запрос нескольких параметров
Чтобы запросить от 1 до 40 параметров, отправляем номера через запятую. 
Например 1,2,10,5,32
Возвращает P5,00.100,1,2,3,4  где P5 - кол-во параметров, и их 00.100 - значение согласно math и precision конфига

### Запрос мультиэкрана:
Mn
например M0 вернет P7,35,-29,-29,20,98.0,0,0


### Запросить минимумы:
mnM0 - мультиэкрана, вернет mnP5,0,0,-29,130,35
mn1,2,3,4,5 - выбранных параметров, вернет mnP5,0,0,-29,130,35

### Запросить максимумы:
mxM0 - мультиэкрана, вернет mxP5,0,0,-29,130,35
mx1,2,3,4,5 - выбранных параметров, вернет mxP5,0,0,-29,130,35

### Запросить значение + мин + макс
xxM0 - мультиэкран, вернет P5,_35,_-29,_-29,20,98.0,mnP5,35,-29,-29,20,98.0,mxP5,35,-29,-29,20,98.0
xx1 - 1 параметра возвращает >P1,0,mnP1,0,mxP1,0


### Предупредения о порогах Warn

Если параметр выше первого порога добавляется '^'	Например P7,^35,!_-29,-29,20,98.0,0,0
Если параметр выше второго порога добавляется '!^'
Если параметр ниже первого порога добавляется '_'
Если параметр ниже второго порога добавляется '!_'


## Служебные команды

DS* - команды начинаются на DS

DSD12	Read DTC (DSD & ECU addr in INTEGER, not in HEX!) 
	Возвращает список ошибок через запятую (DTC Found: 20,1F051A,20F217,135808,109001,113027,20F21A,1F0515,CD8488,20F20E,136805,1F4A10,1F400A,108004,100A04,101711,100225,10021D,123701,121001,102613)

DSDC12	Clear DTC in DME (DSDC & ECU addr in INTEGER, not in HEX!) 


DSE	Get Ecu selected
	Return: E1 (E & ECU #)

DSES1	Set ECU: (DSES & ECU #)	
	Return: S1 (S & ECU #) then restart 

DSB	Get Brightness value (0=100%)
	Return: B100,1 (B & Value, Габариты 1=вкл/0=выкл)

DSEL	Get Avaible ECU List
	Return: Названия блоков через запятую

DSJ	Get full json settings for selected ECU
	Return plain JSON serialized config

DSJ1	Get json settings (only config.json)
	Return plain JSON serialized config

DSJ2	Get short json settings for selected ECU
	Return plain JSON serialized config

DSR12	Reset ECU (DSR and address) DSR12 for DME, DSRDF for all car (ECU addr in INTEGER, not in HEX!) 

DSIGN1	Put ignition on (DSIGN1) or off (DSIGN0)

DSLOG1	Turn ON/OFF (DSLOG1/DSLOG0) logging on host

DSX	Get Experimental fn list
	Use DSXnr to run (DSX1)
	Return plain text of result

DSA*

DSALn		(n = 0 get list rep, 1 get list once)
		Get list of names
		Return plain text, saparated by ,
		Or "EMPTY" if no values

DSAGn		(n = num of rep param list)
		Get on/off value of selected param
		Return Gn,val (n = number, val = value on/off = 0/1)

DSASn,val	(n = num of rep param list, val = on/off = 0/1)
		Set on/off value of selected param
		Return Sn,val (n = number, val = value on/off = 0/1)

DSAXn		(n = num of once param list) Return plain answer text



DSSEC*

DSSEC		Get secure status
		Return SEC0 or SEC1

DSSEC0		Turn off secure connection
		Return SEC0

DSSEC1,mac	Turn on secure connection
		mac = plain mac string (Example: DSSEC1,34:85:18:8B:76:DD)
		Return SEC1,mac string (SEC1,34:85:18:8B:76:DD)

DSWRN*

DSWRN		Get Alarm status
		Return WRN0 or WRN1 or WRNF(not scanned)

DSWRN0		Turn off Alarm
		Return WRN0

DSWRN1		Turn on Alarm
		Return WRN1

DSVER		Return version string


DSSEAT		Get comfort seat status
		Return SEAT0 or SEAT1 or SEATF if function is not avaible

DSSEAT0		Turn off comfort seat status
		Return SEAT0

DSSEAT1		Turn on comfort seat status
		Return SEAT1

DSSTAT
		Get overall system stat
		Return OK
		If any errors detected return ERR:int

DSMXRST
		Reset Min/Max values
		Return OK



В случае ошибки возвращает ERR:код(dec):расшифровка Например: ERR:1:CAN_ERR_NO_RESPONSE
По окончанию любого запроса отдается LF и затем '>'

