# Skillnadstabell – vecka 8

Tidsreferens: UTC ur fångsten. Huvudfall: elev-09 (Gabriel).

De andra fångsterna används för att kontrollera huvudfallet. Tider jämförs inte mellan fångster – bara vilka steg som finns och i vilken ordning.

| Steg | elev-09 (huvudfall) | elev-24 | elev-46 | Skillnad |
|---|---|---|---|---|
| Felkonfiguration, 1514 | 11:06:57, paket 5– | 11:07:10, #5–#624 | 11:09:00, paket 3–770 | Finns i alla, samma ordning |
| Skanning (T1046) | 11:08:58, paket 95– | 11:09:08, #93–#537 | 11:10:52, paket 91–536 | Finns i alla, samma ordning |
| Brute force (T1110) | 11:09:04, 17 sessioner, paket 337– | **saknas** | 11:11:08, 15 sessioner, paket 539–690 | Saknas i elev-24. Möjlig förklaring: angriparen hade redan ett lösenord och skannade bara för att hitta porten (hypotes, inte bekräftat i fångsten). Påverkar inte huvudfallet, där steget finns |
| Lyckad inloggning (T1078) | 11:09:21, paket 695 | 11:09:29, #543–#600 | 11:11:15, paket 693–750 | Finns i alla, samma ordning |
| Lateral rörelse (T1021) | **saknas** | 11:09:34, #552 | 11:11:20, paket 702–711 | Syns inte i huvudfallet, antingen skedde den inte eller så skedde den utanför fångstens tid. Läggs inte in i huvudfallets tidslinje, eftersom belägg saknas. Finns i två av tre fångster men saknar loggpost, och är därför en lucka till beslutsunderlaget |
| DNS-tunnel (T1048) | 11:09:30, paket 706–738 | 11:09:38, #564–#596 | 11:11:24, paket 716–738 | Finns i alla, samma ordning |

## Samma ordning?

Alla fall följer liknande ordning men med vissa skillnader, hos elev 24 saknas bruteforce-försöken och en möjlig förklaring till det skulle kunna vara att angriparen redan fått tag på ett lösenord till ett konto men saknade vilken port den kommer åt och därför börjar med en scanning (detta är en hypotes, inte bekräftat i fångsten). Skillnad 2 gäller elev 09 (huvudfallet), i detta fallet syntes aldrig någon lateral rörelse, detta skulle kunna bero på att den antingen inte skedde alls eller att den skedde utanför fångstens tid.

## Vad skillnaderna betyder för huvudfallets tidslinje

Den laterala rörelsen ska inte läggas in i huvudfallet eftersom vi inte har belägg för att det skedde utan enbart hypoteser om att den eventuellt kan ha skett utanför fångstens tid. Lateral SSH mellan interna servrar syns i elev-24 och elev-46 men saknar loggpost på det. Beslutsunderlaget bör ändå föreslå en ändring i loggarna som fångar denna lucka.
