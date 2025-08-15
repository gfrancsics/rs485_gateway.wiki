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

# Communication between GW and Power Meter

## Reading service 03

Request from GW
* Raw:020320040004CRC
* SlaveID: 02
* ServiceID: 03
* Address:
* 2004H:high byte P(kW)
* 2005H:low byte P(kW)
* 2006H:high byte Q(kW)
* 2007H:low byte Q(kW)

Response from Meter
* Raw:020308xxxxxxxxyyyyyyyyCRC
* SlaveID: 02
* ServiceID: 03
* P->x
* Q->y

# Rs485 function codes
* 03h: read one or more registers
* 10h: write multiple registers continuously

## Structure of 03h read function request
1. byte: Address 
2. byte: Function code
3. byte: Start address high
4. byte: Start address low
5. byte: Nr of registers high
6. byte: Nr of registers low
7. byte: CRC high
8. byte: CRC low

## Structure of 03h read function response
1. byte: Address
2. byte: Function code
3. byte: Data length high
4. byte: Data length low
5. byte: Register data high
6. byte: Register data low
7. byte: CRC high
8. byte: CRC low

# Register map of DDSU666

![alt](https://github.com/gfrancsics/rs485_gateway/blob/main/docs/register_map.png)

# Timing diagram

![alt](https://github.com/gfrancsics/rs485_gateway/blob/main/docs/timing_diagram.png)




