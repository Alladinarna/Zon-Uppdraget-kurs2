# Baslinje-luckor – elev-38 (U8.1)

Tre saker teamets trafikbaslinje från vecka 1 (`docs/vecka_01/trafikbaslinje.md`) inte säger något om, jämfört med min scenariofångst U8.1.

1. **Min server.** Baslinjen bygger på fångster från elev-09 i början av oktober. Min server finns inte med. Den säger därför inget om vad som är normalt för just elev-38, till exempel de fem interna klienterna som gör `GET /` mot port 80 i min fångst. Är det normal trafik eller inte? Det kan baslinjen inte avgöra. Kategorin blir "kan inte avgöras".

2. **Loggtrafiken.** Centralloggningen byggdes först i vecka 5, så baslinjen innehåller ingen trafik till loggservern. Den kan inte säga om SYN till loggservern på port 1514 var femte sekund är normalt. Det avgjordes i stället med loggserverns riktiga portar (514 och 6514) och med U8.4.

3. **Innehållet i DNS och SSH.** Baslinjen anger vem som pratar med vem och hur mycket, men inte vilka DNS-namn, frågetyper eller namnlängder som är normala. Den har inte heller någon SSH från en server till en annan server. TXT-frågorna till `*.sync.telemetri-app.net` och SSH från min server till en annan intern server kan alltså inte bedömas mot baslinjen.
