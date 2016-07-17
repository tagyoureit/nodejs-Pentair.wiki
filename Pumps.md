# Messages originated from the Pump(s)

This page lists the messages that are sent by the pump.  This application is built around systems that have a modern Pentair pool controller (EasyTouch, et al).  If you want to control the pumps directly, without the use of a pool controller, see this [CocoonTech thread](http://cocoontech.com/forums/topic/13548-intelliflow-pump-rs485-protocol) (registration required).

1.  Pump Status Message

Byte|   1  | 2|  3|   4|   5|  6 | 7 | 8|    9| 10|   11| 12| 13| 14| 15| 16| 17|  18 | 19| 20|   21
---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
Example  |16| 96| 7| 15| 10| 0| 0| 0| 170| 4| 226| 0 |0 |0| 0| 0| 1| 22| 14| 2| 234|

Byte | Known? | Definition | Details
---: | ------ | ------------- | -------------
1 | Y | Destination | Destination [Address](../Addresses) of message 
2 | Y | Source Address | Sender [Addresses](../Addresses) of message
3 | Y | Action | 1 = Write command to pump; 4 = Pump Control Panel Off; 5 = Set Pump Mode, 6 = Set Run Mode; 7 = Status(?)
4 | Y | Length | Number of bytes in the message after this byte
5 | N | Mode/Command | 0 = Set Pump Control Panel On, 1 = Request pump status, 255 = Set Pump Control Panel Off
6 | N | Drivestate | Not sure
7 | Y | Watts High Bit | This bit * 256 + low bit = total watts
8 | Y | Watts Low Bit | 
9 | Y | RPM High Bit  | This bit * 256 + low bit = total RPM
10 | Y | RPM Low Bit
11 | N | PPC?  | Some control bit?
12 | N | ?
13 | N | Error(?) | Error message bit?
14 | N | Timer (?) | Some kind of timer, maybe?
15 | N | ?
16 | N | ?
17 | Y | Hour | Self explanatory
18 | Y | Minute |
19 | N | ?
20 | Y | Checksum High Bit | This bit * 256 + low bit = checksum
21 | Y | Checksum Low Bit

Many of the Action and Mode/Command combinations are related.

Action | Mode\Command | Description
---|---|---
1|?|Write/send a command to the pump
4|0|Turn on the pump's control panel (pump can be run manually/locally)
4|255|Turn off the pump's control panel (system controller is controlling the pump)
5|?|Set Pump Mode
7|1|Request Pump Status
