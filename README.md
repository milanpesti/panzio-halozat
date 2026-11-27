# Hegyvidek panzio halozata
A **panzio** halozatat *Cisco Packet Tracerben* keszitettuk el

## Eszkozok
- R0: panzio
- R1: szolgaltato
- R2: kavezo

[Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer)

## Cisco

| Halozat | Cim | Atjaro |
|---|---|---|
|Recepcio (VLAN 10)|`192.168.10.0/24`|`192.168.10.1`|
|Vendeg (VLAN 20)|`192.168.20.0/24`|`192.168.20.1`|
|Szerver (VLAN 30)|`192.168.30.0/24`|`192.168.30.1`|
|Kavezo|`192.168.40.0/24`|`192.168.40.1`|

## Nat beallitasok

```
access-list 1 permit 192.168.10.0 0.0.0.255
ip nat inside sourve list 1 interface g0/2 overload
```

## Teendok
- [X] PAT a belso halozatnak
- [X] Statikus NAT
- [ ] Vendeg wifi jelszo csere 
