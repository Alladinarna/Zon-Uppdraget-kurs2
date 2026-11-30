# Avvikelselista – elev-38 (U8.1)

Fångst: `U8.1-scenario.pcap`, 614 paket, 2026-11-18 11:15:26–11:18:11 UTC.
Alla tider i UTC, från fångsten (`tshark -t ud`). Loggens tid är från `full_log`.
Adresser är ersatta: **MIN-SERVER** (elev-38), **ANGRIPARE**, **LOG** (loggservern), **RESOLVER** (extern DNS), **VÄRD-3** (en annan intern server), **KLIENTER** (fem interna webbklienter).

## Avvikelselista

| Tid (UTC) | Flöde | Vad avviker | Paket | Säkerhet | Bedömning |
|---|---|---|---|---|---|
| 11:15:31–11:18:11 | MIN-SERVER → LOG:1514 | 33 SYN mot samma port, RST varje gång, var femte sekund under hela fångsten. log tar emot på 514 och 6514, inte 1514 | 5–613 | hög, jämn takt, ett mål och en port | felkonfiguration |
| 11:17:19–11:17:30 | ANGRIPARE → MIN-SERVER | 220 SYN från källport 44000 mot 220 olika portar på 11 sekunder, en gång var. Port 22 svarade SYN/ACK (paket 152) | 89–533 | hög, en källa mot många portar på kort tid | angrepp (T1046) |
| 11:17:36–11:17:53 | ANGRIPARE → MIN-SERVER:22 | En SSH-session från källport 40277, 17 sekunder. Bara en anslutning, inga upprepade korta försök | 539–596 | hög, bekräftad i loggen (Accepted password, samma källa och port) | angrepp (T1078) |
| 11:17:41 | MIN-SERVER → VÄRD-3:22 | Min server öppnar själv SSH till en annan intern server, mitt under angriparens session. 10 paket, 0,2 sekunder | 548–557 | medel, tiden ligger inne i angriparens session, men innehållet är krypterat | angrepp (T1021) |
| 11:17:44–11:17:48 | MIN-SERVER → RESOLVER:53 | 14 TXT-frågor till `*.sync.telemetri-app.net`. Namnen är 29–34 tecken, de vanliga frågorna 20–21. Fyra etiketter avkodas från base32 till ord | 558–589 | hög, avkodade till fyra ord (U8.1) | angrepp (T1048) |
| 11:15:44– | KLIENTER → MIN-SERVER:80 | Fem interna klienter gör var sin `GET /`, 10 paket var | t.ex. 11–14 | hög, lika stora och korta, vanlig webbtrafik | normalt |

## Berättelse

Alla tider i UTC, från fångsten.

Steg 1, 11:17:19: Angriparen skannar min server och provar 220 portar på 11 sekunder (paket 89–533, T1046). Port 22 svarar.

Steg 2, 11:17:36: Angriparen loggar in med SSH på första försöket, med kontot student (paket 539, T1078). Det finns ingen brute force före, så angriparen hade troligen redan lösenordet (hypotes, inte belagt i fångsten).

Steg 3, 11:17:41: Under sessionen öppnar min server själv SSH till en annan intern server (paket 548, T1021). Angriparen går vidare i nätet.

Steg 4, 11:17:44: Min server skickar 14 TXT-frågor med kodade namn till en extern domän. Data förs ut i DNS (paket 558–589, T1048).

Trafiken till LOG på port 1514 är en felkonfiguration och inte en del av angreppet. Den pågår under hela fångsten, även före angreppet.

## Tidslinje

Tidsreferens: UTC ur fångsten (`tshark -t ud`). Loggens tid från `full_log`.

| Tid (UTC) | Källa | Typ | Händelse | Bevis |
|---|---|---|---|---|
| 11:15:31 | pcap | observation | MIN-SERVER skickar SYN till LOG på port 1514 var femte sekund och får RST varje gång, 33 gånger fram till 11:18:11 | paket 5–613 |
| 11:15:31 | – | slutsats | Felkonfigurerad loggklient, inte en del av angreppet | jämn takt, ett mål, en port, pågår hela fångsten |
| 11:17:19 | pcap | observation | ANGRIPARE skickar SYN från källport 44000 mot 220 olika portar på MIN-SERVER. Port 22 svarar SYN/ACK | paket 89–533, 152 |
| 11:17:19 | – | slutsats | Skanning för att hitta öppna tjänster (T1046) | en källa, många portar, en gång var, 11 sekunder |
| 11:17:36 | pcap | observation | ANGRIPARE öppnar en SSH-session mot MIN-SERVER från källport 40277, 17 sekunder, med nyckelutbyte och data i båda riktningar | paket 539–596 |
| 11:17:37 | logg | observation | `sshd[24364]: Accepted password for student from ANGRIPARE port 40277 ssh2`, rule.id 5715, nivå 3 | `scenario.log` på log, nonce=35298b49 (U8.3) |
| 11:17:37 | – | slutsats | Angriparen loggade in med kontot student (T1078). Paket och logg är samma händelse | samma källa och port, 1,7 sekunder mellan SYN och Accepted |
| 11:17:41 | pcap | observation | MIN-SERVER öppnar SSH från källport 47807 till VÄRD-3 port 22. VÄRD-3 svarar med en SSH-banner | paket 548–557 |
| 11:17:41 | – | slutsats | Lateral rörelse från min server till en annan intern server (T1021) | sker inne i angriparens session, 5 sekunder efter inloggningen |
| 11:17:44 | pcap | observation | MIN-SERVER skickar 14 TXT-frågor till RESOLVER med långa namn under `sync.telemetri-app.net` | paket 558–589 |
| 11:17:44 | – | slutsats | Exfiltrering via DNS-tunnel (T1048) | fyra etiketter avkodas till ord, frågorna går ut från MIN-SERVER |

## AI-domar

Förslagen kom från en AI-assistent när jag analyserade fångsten den 25 och 30 november. Jag beskrev det jag såg och fick förslag på filter och tolkningar. Varje förslag är dömt mot fångsten.

| Förslag | Dom | Skäl | Paketnummer |
|---|---|---|---|
| "KLIENT (.117) som gör `GET /` mot port 80 är möjligen angriparen" | fel | Statistics → Endpoints: .117 har bara 10 paket, precis som fyra andra klienter med samma `GET /`. Angriparen är källan med 452 paket | 11–14 |
| Filter `ip.src == ANGRIPARE && tcp.flags.syn==1 && tcp.flags.ack==0` för att hitta skanningen | stämmer | 221 träffar: 220 SYN mot olika portar från källport 44000 plus SSH-anslutningen | 89–533, 539 |
| "Flödet mot LOG:1514 är troligen en felkonfiguration, inte en skanning" | stämmer | `tcp.dstport==1514`: 33 SYN, samma port, var femte sekund, RST varje gång. Bekräftat i U8.4 | 5–613 |
| "VÄRD-3 (10 paket, 4 kB) liknar bakgrundstrafiken" | fel | `tcp.port==22` visar att de 10 paketen är SSH från min server till VÄRD-3, alltså den laterala rörelsen, inte webbtrafik | 548–557 |
| "Det finns ingen brute force (T1110) i fångsten" | stämmer | Filtret för nya SSH-anslutningar ger bara två: en i skanningen och den lyckade sessionen | 151, 539 |
| "De 4 SSH-paketen i protokollstatistiken betyder inte att det bara finns 4 paket SSH" | stämmer | `tcp.port==22` ger 23 paket. Statistiken räknar bara paket med SSH-innehåll | 539–596, 548–557 |

## Luckor

| Lucka | Steg | Vad saknas | Varför |
|---|---|---|---|
| Skanningen syns inte i loggen | 1 | Ingen post om skanningen | Loggregeln `ZON-IN-DROP` har `limit rate 10/minute burst 5`, så 220 SYN på 11 sekunder skulle bli som mest ett tiotal rader, och ingen detektion räknar portar per källa. Trafik som släpps igenom loggas inte |
| Inloggningen larmade inte | 2 | Ett larm | Posten finns (5715), men nivå 3 och ingen monitor för lyckad inloggning. Teamets lucka L5 |
| Lateral SSH | 3 | Loggpost från min server eller VÄRD-3 | Utgående SSH från min server loggas inte, och jag har inte sökt på VÄRD-3. Teamets lucka L4 |
| DNS-tunneln | 4 | Logg över DNS-frågor | Servern loggar inte sina DNS-frågor. Teamets lucka L3 |
