# Filter – elev-38 (U8.1)

Mina fem visningsfilter. Resultaten är körda med tshark från Wireshark på min Mac mot min fångst `U8.1-scenario.pcap` (614 paket, 2026-11-18 11:15:26–11:18:11 UTC). Adresser ersatta som i [avvikelselista.md](avvikelselista.md).

1. `ip.src == ANGRIPARE && tcp.flags.syn == 1 && tcp.flags.ack == 0`
Hittar: nya anslutningsförsök från angriparen.
I min fångst: 221 träffar. 220 från källport 44000 mot 220 olika portar (#89–#533), alltså skanningen, plus den riktiga SSH-anslutningen (#539, källport 40277).
Hjälper med: U8.1 och U8.2.

2. `tcp.port == 22`
Hittar: all SSH-trafik, åt båda hållen.
I min fångst: 23 paket i tre konversationer:
- ANGRIPARE:44000 → MIN-SERVER:22 (#151–#153): skannern hittar öppen port 22 och avbryter med RST
- ANGRIPARE:40277 → MIN-SERVER:22 (#539–#596, 17 s): den lyckade inloggningen
- MIN-SERVER:47807 → VÄRD-3:22 (#548–#557, 0,2 s): lateral rörelse
Hjälper med: U8.2 och U8.3. Bara en riktig SSH-anslutning från angriparen, alltså ingen brute force.

3. `tcp.dstport == 1514 && tcp.flags.syn == 1`
Hittar: anslutningsförsök till port 1514.
I min fångst: 33 SYN från MIN-SERVER till LOG (#5–#613), var femte sekund, RST tillbaka varje gång.
Hjälper med: U8.4, skilja den trasiga loggklienten (ett mål, en port, jämn takt) från skanningen.

4. `dns.flags.response == 0 && dns.qry.name.len > 25`
Hittar: DNS-frågor med långa namn.
Jag kollade först vilka längder som finns: 3 frågor är 20 tecken, 1 är 21, 1 är 29, 12 är 32 och 1 är 34. Tröskeln 25 skiljer de vanliga frågorna (`log`, `ctf`, `jump`) från de långa.
I min fångst: 14 frågor (#558–#589), alla TXT mot `*.sync.telemetri-app.net`.
Hjälper med: U8.1, hitta DNS-tunneln.

5. `dns.qry.name contains "telemetri"`
Hittar: frågor och svar till tunnelns domän.
I min fångst: första frågan #558 (11:17:44), sista #589 (11:17:48). Den kom efter den laterala SSH-anslutningen (#548), vilket gav ordningen i U8.2.
Hjälper med: U8.1 och U8.2.
