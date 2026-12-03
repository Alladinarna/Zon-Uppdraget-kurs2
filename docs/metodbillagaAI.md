# AI-användning

| Datum | Dokument | Vad AI användes till | Vem |
|---|---|---|---|
| 2026-10-12 | lagerkarta.md | Stöd vid sammanställning av TCP/IP-lagren och kontroll av protokoll och belägg från trafikanalysen | Gabriel |
| 2026-10-12 | checklista.md | Stöd vid strukturering av kontrollpunkter och förberedelser inför checkpointen | Gabriel |
| 2026-10-13 | Tillgangar.md | hjälp med struktur för tillgangar.md samt förslag på observationer utifrån vad jag själv sätt | Hugo|
| 2026-10-14 | adressplan.md | Stöd vid sammanställning och kontroll av uträkningar | Hugo |
| 2026-10-15 | zonforslag.png | Skapa zonskiss bilden utifrån teamets flöden och överskommelse | Hugo |
| 2026-10-21 | checklista-zero-trust.md | Stöd vid formulering av kontrollfrågor per Zero Trust-princip | Hugo |
| 2026-10-21 | reviderad-zonskiss.png | Skapa reviderad zonskiss utifrån ändringarna i markeringstabellen | Hugo |
| 2026-10-22 | flodestabell.md | Stöd vid jämförelse av trafikbaslinjen från vecka 1 och flödestabellen i vecka 3 | Hugo |
| 2026-10-22 | zoner-i-labbet.md | utkast tabell till hur teamets servrar ska representera zonerna i vecka 4 baserat på information från repot och gruppen | Hugo |
| 2026-10-26 | adressplan.md | Stöd vid omräkningen till 10.40.1.0/24. Teamet valde dimensionering och subnät och kontrollerade mot moln status | Gabriel, Hugo |
| 2026-10-26 | flodestabell.md | Stöd vid struktur (F-id, lager, D1–D7) och granskning. Portar, beslut och NTP-verifiering gjordes av teamet | Gabriel, Hugo |
| 2026-10-26 | reviderad-zonskiss2.0.png | Stöd vid uppdatering av skissen enligt teamets beslut | Hugo |
| 2026-10-26 | markeringstabell.md, zoner-i-labbet.md | Stöd vid uppdatering av prefix och hänvisningar till flödestabellen | Hugo |
| 2026-10-26 | Hela repot | Kontroll av att dokumenten och länkarna stämmer med varandra | Gabriel, Hugo |
| 2026-10-29 | testfall.csv | Tog fram testfallslistan för elev-46 utifrån flödestabellen. | Hugo |
| 2026-10-29 | test.sh | AI som stöd för att bygga vidare på förövningens test.sh ut efter min egna testfalls lista | Hugo |
| 2026-10-29 | zon.nft (elev-09) | AI som stöd vid uppbyggnad av mitt regelverk (loggregel, policy drop, F22 ping från jump); jag byggde och verifierade reglerna själv och kontrollerade med nft -c | Gabriel |
| 2026-10-29 | testprotokoll (elev-09) | Körde test.sh och tcpdump på min server och sparade bevisen i Bevis/; AI som stöd vid tolkning av utfallen (tyst / avvisad / nekad) | Gabriel |
| 2026-11-02 | zon.nft (elev-46)/flodestabell.md | Granskning mot flödestabellen. AI hittade att F22 (ping från jump) saknades. Jag lade till regeln och verifierade den med ping | Hugo |
| 2026-11-02 | testfall.csv, bevis-manuella.txt (D1-nek) | AI påstod att TCP som stoppas i egen kedja ut ger "avvisad". Omkörning med returkod (rc=124) visade "tyst". Rättat efter vår egen kontroll | Hugo, Stef |
| 2026-11-04 | loggstrategi.md | Stöd vid tolkning av kommandoutskrifter (rotation, tidsformat). All data hämtad av mig från elev-46 | Hugo |
| 2026-11-04 | loggstrategi.md | Gjorde om google docs tabell till md format för att fungera i github repot. | Hugo |
| 2026-11-04 | rsyslog/nftables-konfig | AI som stöd för konfig och uträkningar; jag kontrollerar mot man-sidorna och rsyslogd -N1 / nft -c, och har förenklat eller sagt emot när förslaget varit fel eller för krångligt | Gabriel |
| 2026-11-05 | 90-logg.conf | AI skrev utkastet utifrån Peters referens i föreläsning 6 och förklarade varje parameter. Jag gick igenom och anpassade filen, installerade den, felsökte SELinux-felet på CA-filen med AI och verifierade med rsyslogd -N1 och testhändelser via loggsök | Hugo |
| 2026-11-05 | skyddsbeskrivning.md | Jag tog fram underlaget och beläggen (rättigheter, sudo-gruppen, SSH-försöket mot loggservern) och lät AI strukturera texten efter studieguidens fyra rubriker. Jag rättade påståenden som saknade belägg och jämförde mot teamets version | Hugo |
| 2026-11-05 | verifieringsanteckning.md | AI sammanställde tabellen utifrån mina utskrifter från loggsök. Jag körde testerna och kontrollerade raderna | Hugo |
| 2026-11-11 | detektioner.md | Stöd vid förklaring av DQL-sökningar, ai gjorde om min textfil till md format. | Hugo |
| 2026-11-11 | testfall.csv, bevis-manuella.txt | AI föreslog ändringar efter Peters återkoppling. AI hade fel om D1-nek (TCP i egen ut-kedja ger "tyst", inte "avvisad") och om elev-24s adress, upptäckt i mina egna resultat. Testerna körde jag själv | Hugo |
| 2026-11-12 | README.md | Förbättrade readme med stöd och förslag från AI. | Hugo |
| 2026-11-11 | detektioner.md (elev-09) | AI stöd med DQL-sökningar och gränsfall. Jag valde händelserna och hämtade värdena själv | Gabriel |
| 2026-11-12 | triagelogg.md (elev-09) | Jag tog fram innehållet och triagebesluten; AI hjälpte med formuleringen. Jag framkallade larmen och hämtade fälten från Wazuh själv | Gabriel |
| 2026-11-12 | playbooks/brute-force.md | AI stöd med struktur (NIST-faser) och kommandon. Jag verifierade nftables själv och korstestade med Hugo | Gabriel |
| 2026-11-12 | testlogg | AI sammanställde mina testrader och räknade om tider till UTC. Jag körde testerna | Gabriel |
| 2026-11-12 | detektioner.md | Stöd med DQL och brusmätning. AI påstod att zonöverträdelsens 33 träffar var egna tester,fel, data.srcip visade CTF-kontroller. Regelpåståenden kontrollerade mot Wazuhs regelverk | Hugo |
| 2026-11-12 | playbooks/nytt-konto.md | AI skrev utkastet. Jag granskade och testade alla steg på ett riktigt larm, AI:s usermod -L stoppade inte SSH-nycklar, -L -e 1 verifierades. Korstestad av Gabriel | Hugo |
| 2026-11-12 | triagelogg.md, testlogg.md | AI hjälpte med format och tidslinje. Observationer från mina sökningar, falskt negativt (5760/5763) hittade jag genom att testa gränsfallet. | Hugo |
| 2026-11-17 | vecka_07/elev-46/Härdningslista.md | Stöd vid formulering av motivering och verifiering per rad. Åtgärderna valdes utifrån min egen inventering på servern (sshd -T, curl -I, ss -tlnp) | Hugo |
| 2026-11-17 | vecka_07/elev-46/zonvakt.te | Stöd vid granskning av audit2allow-förslag och felsökning när zonvakt kraschade (dontaudit dolde read/write på socketen). Varje regel testades på servern. Obs: AI rådde att behålla corecmd_exec_bin i stället för corecmd_mmap_bin_files, vilket lösningsförslaget till Ö9 visade var fel – rättat nu | Hugo |
| 2026-11-17 | vecka_07/elev-46/verifiera-hardning | Ramen från föreläsning 11. AI gav två av kontrollraderna och hjälpte hitta två fel (kontroller efter exit, saknat citattecken). Skriptet testat efter omstart och godkänt i U7.5 | Hugo |
| 2026-11-17 | vecka_07/elev-09/zonvakt.te, .fc, .if | AI stöd vid granskning av audit2allow. zonvakt kraschade, jag hittade i journalctl att read write saknades (dontaudit dolde AVC:n) | Gabriel |
| 2026-11-18 | vecka_07/elev-09/hardningsrapport.md | AI gav råsvar, jag dömde 26 påståenden mot servern, 5 var fel | Gabriel |
| 2026-11-18 | vecka_07/elev-09/verifiera-hardning.sh | AI förklarade hur && och \|\| ger GÄLLER / GÄLLER INTE på varje rad. Jag skrev kontrollerna och testade efter omstart, godkänt i U7.5 | Gabriel |
| 2026-11-23 | vecka_04/elev-09/testfall.csv | Ändrade D5 till 6514 efter Peters återkoppling. AI hjälpte med Windows-radslut (\r) i test.sh. Jag körde testet, 12 av 13 OK | Gabriel |
| 2026-11-26 | vecka_08/elev-46/avvikelselista.md | AI föreslog 5 filter och gav 5 hypoteser baserat på en berättelse ur en paket fångst (Kännsligt innehåll var maskerat), den hade fel om att uppladdning över HTTP skedde och att angriparen exfiltrerade data från /etc/shadow(datan är avkodad och innehöll inget från den filen/mappen), att port 1514 var en bakdörr men var enbart en felkonfiguration. Påståenden som var ogrundade- att scanningen gjordes med nmap (går inte att bevisa), och att den laterala inloggningen var lyckad(finns ingen logg från den servern). Alla filter kontrollerades, 5/5 stämmde men 3/5 hypoteser var helt fel eller delvis fel och 2 ogrundade. | Hugo |
| 2026-11-30 | vecka_04/elev-24 (zon.nft, sparbarhetslista, Bevis), vecka_09/elev-24, README, playbooks/brute-force.md, vecka_01/tillgangar.md | Claude Code lade in U9.1-regeln på min server (backup, `nft -c` och sedan laddning), körde om test.sh och kontrollerna U9.1–U9.3, och skrev utkast till beslutsposter och innehållsförteckning. Den hittade fyra motsägelser mellan dokumenten (README-adresserna mot adressplanen, 5710 som saknades i playbooken, TCP 514 för log och lagringstiden) när den jämförde dem med servern. AI:n antog först att ett nekat sudo-lösenord berodde på överföringen. Ett test med en ofarlig sträng visade att det var fel lösenord. Jag granskar allt i pull requesten | Stef |
| 2026-11-30 | vecka_08/skillnadstabell.md | Data hämtad från teamets avvikelselistor (elev-09, elev-24, elev-46). AI omformaterade tabellen enligt Peters mall och rättade stavfel. Slutsatserna skrev jag själv. AI påpekade att "lateral rörelse skedde aldrig" påstod för mycket, ändrat till "syntes inte i fångsten" | Hugo |
| 2026-11-30 | vecka_08/korrelationsrapport.md | AI sammanställde rapporten ur teamets befintliga filer (Gabriels korrelationstabell och förslag, Stefs lucka om lyckad inloggning, mitt Ö10-förslag om lateral rörelse), Inget nytt innehåll. Jag kontrollerade källorna och utkastet och Gabriel och Stef granskar sina delar i pull requesten till main grenen | Hugo |
| 2026-12-01 | bevis-manuella.txt | AI föreslog att skriva om gamla poster i testprotokollet. Jag ifrågasatte: posterna stämde vid sitt datum. Lösning: nya daterade poster, gamla lämnas orörda | Hugo |
| 2026-12-01 | zon.nft, flodestabell.md | AI stöd vid bedömning av D7 (fast spegel eller patchfönster). Beslutet att stänga D7 och öppna vid patchfönster togs av mig | Hugo |
| 2026-12-01 | zon.nft, testfall.csv | AI påstod att D7 satt i molnbrandväggen. Jag kontrollerade zon.nft och D7 är värdregeln oifname "eth0" tcp dport 443. AI hade fel, rättat innan något ändrades | Hugo |
| 2026-11-25 | vecka_08/elev-09/avvikelselista.md | AI föreslog filter och hypoteser utifrån min berättelse ur fångsten (inte hela fångsten). Jag dömde 11 förslag mot paketen: 5 filter stämde, nmap ogrundat (verktyget syns inte), lyckad inloggning ogrundad i fångsten men bekräftad i loggen, godkänt penetrationstest ogrundat, och "vanlig telemetri" fel eftersom DNS-namnen avkodades till ord | Gabriel |
| 2026-12-01 | zon.nft (elev-09), flodestabell.md (D10) | AI föreslog först D10 för hela labbnätet 172.20.1.0/24. Teamet valde den smalare regeln för bara 172.20.1.203 efter Stefs ADR-S4. Jag laddade regeln själv med nft -c och kontrollerade med kontrollera U9.1 | Gabriel |
| 2026-12-02 | zon.nft, flodestabell.md (F6, D7) | ct state invalid drop i ut-kedjan efter Peters återkoppling, AI gav syntax och placering. AI skrev utkastet till F6 som kvarstående risk. Jag laddade reglerna själv och kontrollerade med nft list ruleset | Gabriel |
| 2026-12-01 | testfall.csv, bevis-manuella.txt (D7-stangd) | AI hjälpte formulera testfallet för stängd D7. Första körningen gav rc=0 eftersom den gjordes innan regeln laddats med nft -f. Jag körde om efter laddningen och fick rc=124 och en ZON-UT-DROP-rad med DPT=443 | Hugo |
| 2026-12-02 | zon.nft, testfall.csv (D10) | AI skrev regelkommentaren som "ctf". Det var fel, eftersom källan är kursens kontroll från .203 och inte ctf-servern. Jag rättade kommentaren, lade till D10-nek från jump och kontrollerade D10-till med kontrollera U9.1 | Hugo |
| 2026-12-02 | vecka_06/triagelogg.md | AI hjälpte strukturera triageposten med observation och slutsats i olika fält. Larmtid och loggrader hämtade jag själv i Wazuh. Raden i testloggen markerades "(i efterhand)" eftersom den skrevs efter testet | Hugo |
| 2026-12-02 | Leveransmöte-presentation (pptx/pdf) | AI byggde presentationen av teamets underlag och skrev talarmanus. AI hittade motsägelser mellan våra delar (D10 för hela labbnätet mot bara .203, och larm mot inget larm i U9.3), och teamet rättade dem innan inlämning | Hugo |
| 2026-12-03 | Förberedelse inför frågestunden | AI angav fel tröskel för T1110-monitorn (5 försök inom en timme). Jag kontrollerade mot vecka_06/elev-46/detektioner.md, där det står 5 försök inom 5 minuter | Hugo |
| 2026-11-26 – 2026-12-02 | Flera (bevis-manuella.txt, testprotokoll, triagelogg) | Avvikelse: teamets regel att maskera adresser och värdnamn innan fångstdata och loggrader delas med AI följdes inte konsekvent. Hela adresser och värdnamn klistrades in vid felsökning. Inga lösenord eller nycklar delades. Framåt maskeras underlaget före inklistring | Hugo |
