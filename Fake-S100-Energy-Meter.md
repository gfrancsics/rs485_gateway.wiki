# Introduction

## Problem description
* Sungrow SGxxRS inverter fammily can comminucate only with S100 (Sungrow type) energy meter.
* This is a special enegy meter which has special address range and slave ID.
* The inverter can not recognize the connected power meter because this is the only compatible device (so eventually it is not requiered).
* Other problem that the official configuration interface iSolarCloud or WinetS are not capable to setup the energy meter type.

## Solution
* We have to emulate the energy meter, we have to fake the answers and fill out the packages with information. Mostly with zeros and in one case we have to inject the consumed energy.

# Communication between Inverter and Gateway

## Communication sequences 003f

Request from Inverter
* Raw: fe03003f0001a009
* SlaveID: FE
* Function: 03
* Address: 003F
* Length: 0001
* CRC: 09A0

Response from GW
* Raw: fe03020000ac50
* SlaveID: FE
* Function: 03
* Length: 02
* Data: 00
* CRC: 50AC
* Data: 00
* CRC: 50AC

## Communication sequences 000a

Request from Inverter
* Raw: fe03000a000c71c2
* SlaveID: FE
* Function: 03
* Address: 000A
* Length: 000C
* CRC: C271

Response from GW
* Raw: FE03180000000000000000000000000000000000000000000000006F1F
* SlaveID: FE
* Function: 03
* Length: 18
* Data: 00000000000000000000000000000000000

## Communication sequences 00061

Request from Inverter
* Raw: fe0300610003401a
* SlaveID: FE
* Function: 03
* Address: 0061
* Length: 0003
* CRC: 1A40

Response from GW
* Raw: FE03060000000000006481
* SlaveID: FE
* Function: 03
* Length: 06
* Data: 000000000000


## Communication sequences 0077

Request from Inverter
* Raw: fe0300770001201f
* SlaveID: FE
* Function: 03
* Address: 0077
* Length: 0001
* CRC: 1F20

Response from GW
* Raw: FE03020000AC50
* SlaveID: FE
* Function: 03
* Length: 02
* Data: 0000

## Communication sequences 0164

Request from Inverter
* Raw: fe03016400081020
* SlaveID: FE
* Function: 03
* Address: 0164
* Length: 0008
* CRC: 2010

Response from GW
* Raw: fe0310xxxxxxxx0000000000000000xxxxxxxxCRC
* SlaveID: FE
* Function: 03
* Length: 10 (16 bytes)
* Data: xxxxxxxx0000000000000000xxxxxxxx

# Register map

![alt](https://github.com/gfrancsics/rs485_gateway/blob/main/docs/register_map.png)

# Timing diagram

![alt](https://github.com/gfrancsics/rs485_gateway/blob/main/docs/timing_diagram.png)




