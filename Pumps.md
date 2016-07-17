# Messages originated from the Pump(s)

This page lists the messages that are sent by the pump.  This application is built around systems that have a modern Pentair pool controller (EasyTouch, et al).  If you want to control the pumps directly, without the use of a pool controller, see this [CocoonTech thread](http://cocoontech.com/forums/topic/13548-intelliflow-pump-rs485-protocol) (registration required).

1.  Pump Status Message

Byte|   1  | 2|  3|   4|   5|  6 | 7 | 8|    9| 10|   11| 12| 13| 14| 15| 16| 17|  18 | 19| 20|   21
---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
Example  |16| 96| 7| 15| 10| 0| 0| 0| 170| 4| 226| 0 |0 |0| 0| 0| 1| 22| 14| 2| 234|

Byte | Known? | Definition | Details
---: | ------ | ------------- | -------------
1 | Y | Destination | Destination address for message
2 | Y | Source Address
3 | Y | Action
4 | Y | Length (number of bytes in the message after this byte)
5 | N | Mode
6 | N | Drivestate
7 | Y | Watts High Bit
8 | Y | Watts Low Bit
9 | Y | RPM High Bit
10 | Y | RPM Low Bit
11 | N | PPC?
12 | N | ?
13 | N | Error(?)
14 | N | Timer (?)
15 | N | ?
16 | N | ?
17 | Y | Hour
18 | Y | Minute
19 | N | ?
20 | Y | Checksum High Bit
21 | Y | Checksum Low Bit