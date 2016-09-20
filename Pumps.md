# Messages originated from the Pump(s)

This page lists the messages that are sent by the pump.  This application is built around systems that have a modern Pentair pool controller (EasyTouch, et al).  If you want to control the pumps directly, without the use of a pool controller, see this [CocoonTech thread](http://cocoontech.com/forums/topic/13548-intelliflow-pump-rs485-protocol) (registration required).

##  Pump Status Message

Byte|   1  | 2|  3|   4|   5|  6 | 7 | 8|    9| 10|   11| 12| 13| 14| 15| 16| 17|  18 | 19| 20|   21
---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
Example  |16| 96| 7| 15| 10| 0| 0| 0| 170| 4| 226| 0 |0 |0| 0| 0| 1| 22| 14| 2| 234|

Byte | Known? | Definition | Details
---: | ------ | ------------- | -------------
1 | Y | Destination | Destination [Address](./Addresses) of message 
2 | Y | Source Address | Sender [Addresses](./Addresses) of message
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


<Need to work on this formatting...>
The <01> and <04> seem to be for for the IntelliComII.  
<05> works with my IntelliTouch and VS Pump.  

cmd      data               data explanation
====  ========   ====================================================================
<01>  <03><33> = Run the following Speed Program <00><00>=Off, <00><08>=1, <00><10>=2, <00><18>=3, <00><20>=4
<01>  <03><39> = Set Speed Setting Program 1 to speed <xx><xx> in rpm
<01>  <03><40> = Set Speed Setting Program 2 to speed <xx><xx> in rpm
<01>  <03><41> = Set Speed Setting Program 3 to speed <xx><xx> in rpm
<01>  <03><42> = Set Speed Setting Program 4 to speed <xx><xx> in rpm
<01>  <03><43> = set pump timer to <xx><xx> minutes (or might be <hr><mn>??)
<04>  <00>         = set pump control panel to local (local panel on)
<04>  <255>        = set pump to remote control (local panel off)
<05>  <00>         = set pump to filter
<05>  <01>         = set pump to manual
<05>  <02>         = set pump to speed 1
<05>  <03>         = set pump to speed 2
<05>  <04>         = set pump to speed 3
<05>  <05>         = set pump to speed 4
<05>  <06>         = set pump to feature 1
<06>  <04>         = Turn pump off
<06>  <10>         = Turn pump on
<07>               = Request/Return Status (see above)