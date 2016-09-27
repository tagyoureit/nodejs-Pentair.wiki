#### This page is for the Pentair (aka AquaRite, NatureSoft, MineralSprings, SmartPure, etc) Salt Chlorinator


# Packets

These packets are a little different than all of the others in this wiki.  They all start with 16,2 and end with 16,3.  There is no high bit checksum (only a low bit).

## Wiring

If you are wiring this yourself, the pinouts are also slightly different than the other pool peripherals.

```
Aquarite pins:
1=Red=Power
2=Blk = data +
3=Ylw= data -
4=Grn=Ground
```

## 1. Status Request 

Byte|1|2|3|4| 5| 6 | 7 | 8| 9|  
---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
Request |16|2|80|0|0|98|16|3|
Response |16|2|0|1|0|0|19|16|3|
  

#### Request

Byte | Known? | Definition | Details
---: | ------ | ------------- | -------------
1 | Y | 16 | Preamble 1 
2 | Y | 2 | Preamble 2
3 | Y | 80 | Destination = Chlorinator
4 | N | 0 | Not sure
5 | N | 0 | Not sure 
6 | Y | Checksum Low Bit | This bit is checksum of 1-5 bits (MOD 256, if necessary)
7 | 16 | Post-amble 1
8 | 3 | Post-amble 2

#### Response

Byte | Known? | Definition | Details
---: | ------ | ------------- | -------------
1 | Y | 16 | Preamble 1 
2 | Y | 2 | Preamble 2
3 | Y | 0 | Destination = Controller
4 | ? | 1 | Status = Ok?
5 | N | 0 | Not sure 
6 | N | 0 | Not sure
7 | Y | Checksum Low Bit | This bit is checksum of 1-5 bits (MOD 256, if necessary)
8 | 16 | Post-amble 1
9 | 3 | Post-amble 2
