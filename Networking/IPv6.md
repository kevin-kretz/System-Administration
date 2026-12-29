## Address length and format
IPv6 addresses are 128 bits (16 bytes) long and are written in 8 groups of 2 bytes in hexideximal, seperated by colons:

`FDDD:F00D:CAFE:0000:0000:0000:0000:0001`

Leading zeros of each block can be omitted. The above address could be written like this:

`FDDD:F00D:CAFE:0:0:0:0:1`

We can abbreviate whole blocks of zeros with `::` and write:

`FDDD:F00D:CAFE::1`

This can obly be done *once* per address to avoid ambiguity:

```
FF:0:0:0:1:0:0:1 (Correct)
FF::1:0:0:1 (Correct)
FF:0:0:0:1::1 (Correct)
FF::1::1 (Wrong)
```

## Protocols
|Number|Protocol|Purpose|
|:---|:---:|:---|
|1|ICMPv6| Information, error reporting, diagnostics|
|6|TCPv6| Cares if packets successfully arrive to destination|
|17| UDPv6| Does NOT care if packets arrive, sends as quickly as possible|

## Ways to assign IPv6 addressess
**Static** - fixed address entered manually \
**SLAAC** - Stateless Address Autoconfiguration (host generates itself) \
**DHCPv6** - Dynamic host configuration protocol (assigned by a central server

## Scopes and special addresses
**Global** - everything (e.g. the whole internet) \
**Unique Local** - everything in our LAN (behind our gateway) \
**Link Local** - will never be routed, must be on the same subnet

|Range|Purpose|
|:---|:---|
|::1/128|Loopback address (localhost)|
|::/128|unspecified address|
|2000::/3|GLOBAL unicast (internet)|
|FC00::/7|Unique-local (LAN)|
|FE80::/10|Link-Local Unicast (same switch)|

Always use the smallest possible scope for communication \
A host can have multiple addresses in different scopes
