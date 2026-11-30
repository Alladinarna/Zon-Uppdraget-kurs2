# Korrelationsrapport – Milstolpe 8

**Tidsreferens:** UTC (ur fångsten). **Huvudfall:** elev-09 (Gabriel).
Fångstens tid från `tshark -t ud`, loggens tid från `full_log`.

## Korrelationstabell

| Steg | Nätverksbevis (paketnr + tid) | Loggbevis (tid, källa, relevant text) | Larmade en detektion? (vilken, när) | Lucka (ja/nej – vad saknas och varför) |
|---|---|---|---|---|
| 1 – Skanning (T1046) | Paket 95–, 11:08:58. ANGRIPARE → MIN-SERVER, SYN mot många portar | Ingen | Nej. Zonöverträdelse borde ha larmat, men inga drop-rader kom | Ja – se L1 |
| 2 – Brute force (T1110) | Paket 337–, 11:09:04. 17 korta SSH-sessioner mot port 22 | Ingen | Nej. Brute force-monitorn larmade inte, inga Failed-rader kom | Ja – se L2 |
| 3 – Lyckad inloggning (T1078) | Paket 695, 11:09:21. Källport 55984, 5 382 byte, 17 s | 11:09:23, sshd på MIN-SERVER, "Accepted password for student … port 55984" | Nej. Ingen detektion finns för lyckad inloggning | Nej (loggposten finns). Detektionslucka – se L5 |
| 4 – DNS-tunnel (T1048) | Paket 706–738, 11:09:30. 14 DNS-frågor med långa base32-namn till samma domän | Ingen | Nej. Ingen detektion finns för DNS | Ja – se L3 |

Felkonfigurationen (MIN-SERVER → LOG:1514, var femte sekund från 11:06:57, paket 5–) är inte en del av angreppet och ingår därför inte i stegen.

## Skillnader mot huvudfallet

Se [skillnadstabell.md](skillnadstabell.md).

## Luckor

| # | Steg | Källa som hade behövts | Varför den saknades |
|---|---|---|---|
| L1 | 1 – Skanning | Paketfiltrets logg (ZON-IN-DROP) | Loggregeln har `limit rate 10/minute burst 5`. Den bekräftar att något händer, men visar inte en skanning mot många portar på kort tid |
| L2 | 2 – Brute force | sshd (authpriv) via rsyslog | Konfigurationen skickar `*.info`, men inga Failed password-rader kom fram för scenariot |
| L3 | 4 – DNS-tunnel | Logg över DNS-frågor, i resolvern eller brandväggen | D3 tillåter DNS till resolvern utan loggning, och servern loggar inte sina DNS-frågor |
| L4 | Lateral rörelse (T1021) – finns inte i huvudfallet, men i elev-24 och elev-46 | sshd-logg från målservern, och en logg för SSH mellan interna servrar | Den utgående SSH-anslutningen från servern loggas inte, och målserverns post syns inte. Se skillnadstabellen |
| L5 | 3 – Lyckad inloggning | En detektion på lyckad inloggning | Posten finns (regel 5715, nivå 3), men ingen regel larmar när inloggningen inte kommer från jump |

## Ändringsförslag

| Lucka | Förslag | Typ | Rad i tidslinjen |
|---|---|---|---|
| L1 | Ny nftables-regel med `meter` som loggar källor med fler än 20 nya anslutningsförsök per sekund, med prefixet ZON-SKANNING. Detektion i Wazuh på prefixet | regel och detektion | Steg 1, 11:08:58 |
| L2 | sshd med `LogLevel VERBOSE` för fler detaljer per försök. Brute force-monitorn räknar authentication_failed per `data.srcip`, till exempel fler än 5 på 1 minut från samma källa | loggnivå och regel | Steg 2, 11:09:04 |
| L3 | Lokal resolver (unbound) på servern som loggar varje DNS-fråga med namnet. Raderna skickas till log via rsyslog. Detektion i Wazuh på långa namn (över 25 tecken) eller många frågor till samma domän på kort tid | ny källa och detektion | Steg 4, 11:09:30 |
| L4 | **Segmentering:** SSH (tcp/22) in till servrarna tillåts bara från jump, övrigt droppas och loggas. **Logg:** `authpriv` vidarebefordras från alla servrar, med en detektion på SSH mellan interna servrar som inte kommer från jump | segmentering och logg | Inte i huvudfallets tidslinje – se skillnadstabellen |
| L5 | Egen Wazuh-regel som bygger på 5715 och höjer nivån när `data.srcip` inte är jump. En lyckad SSH-inloggning som inte kommer via jump ska alltid larma | detektion | Steg 3, 11:09:21 |
