# Skillnadstabell – vecka 8

Tidsreferens: UTC ur fångsten. Huvudfall: elev-09 (Gabriel).

De andra fångsterna används för att kontrollera huvudfallet. Tider jämförs inte mellan fångster – bara vilka steg som finns och i vilken ordning.

| Steg | elev-09 (huvudfall) | elev-24 | elev-38 | elev-46 | Skillnad |
|---|---|---|---|---|---|
| Felkonfiguration, 1514 | 11:06:57, paket 5– | 11:07:10, paket 5–624 | 11:15:31, paket 5–613 | 11:09:00, paket 3–770 | Finns i alla, samma ordning |
| Skanning (T1046) | 11:08:58, paket 95– | 11:09:08, paket 93–537 | 11:17:19, paket 89–533 | 11:10:52, paket 91–536 | Finns i alla, samma ordning |
| Brute force (T1110) | 11:09:04, 17 sessioner, paket 337– | **saknas** | **saknas** | 11:11:08, 15 sessioner, paket 539–690 | Saknas i elev-24 och elev-38. Möjlig förklaring: angriparen hade redan ett lösenord och skannade bara för att hitta porten (hypotes, inte belagt i fångsten). Påverkar inte huvudfallet, där steget finns |
| Lyckad inloggning (T1078) | 11:09:21, paket 695 | 11:09:29, paket 543–600 | 11:17:36, paket 539–596 | 11:11:15, paket 693–750 | Finns i alla, samma ordning |
| Lateral rörelse (T1021) | **saknas** | 11:09:34, paket 552 | 11:17:41, paket 548–557 | 11:11:20, paket 702–711 | Saknas bara i huvudfallet. I de tre andra ligger den mellan inloggningen och DNS-tunneln. Huvudfallets fångst täcker den tiden (11:09:21–11:09:30), så steget skedde troligen inte där (slutsats). Läggs därför inte in i huvudfallets tidslinje. Lateral SSH saknar loggpost i alla tre fångster – lucka till beslutsunderlaget |
| DNS-tunnel (T1048) | 11:09:30, paket 706–738 | 11:09:38, paket 564–596 | 11:17:44, paket 558–589 | 11:11:24, paket 716–738 | Finns i alla, samma ordning. TXT-frågor i elev-38 och elev-46 |

## Samma ordning?

Ja. De steg som finns kommer i samma ordning i alla fyra fångster. Två skillnader: brute force saknas i elev-24 och elev-38, och lateral rörelse saknas i huvudfallet.

## Vad skillnaderna betyder för huvudfallets tidslinje

Den laterala rörelsen ska inte läggas in i huvudfallet. Fångsten täcker tiden där steget ligger i de andra fångsterna, så den skedde troligen inte där. Men lateral SSH mellan interna servrar syns i tre av fyra fångster och lämnar ingen loggpost, så beslutsunderlaget bör föreslå en ändring i segmentering eller loggning som fångar den.
