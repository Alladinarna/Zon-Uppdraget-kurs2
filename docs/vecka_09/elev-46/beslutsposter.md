# Beslutsposter (ADR) – elev-46, DMZ

Underlag till teamets beslutsunderlag (workshop 1, 2/12). Formen följer Nygard: titel, status, kontext, beslut och konsekvenser, plus övervägda alternativ. Varje skäl landar i en klassad tillgång, ett krav eller en fråga som ska kunna besvaras i efterhand.

## ADR-H1: D7 stängd – uppdateringar bara under patchfönster

- **Status:** beslutad (2026-12-01)
- **Kontext:** Webbservern elev-46 ligger i DMZ och nås från internet. D7 släppte ut tcp/443 till hela internet så att dnf kunde hämta uppdateringar. dnf väljer själv bland 63 speglar via en spegellista, så adresserna går inte att veta i förväg. Peter påpekade i valideringen att regeln är bredare än den behöver vara. Krav: MCFFS 2026:11 4 kap. 11 § (bara godkända informationsflöden). Beslutet gäller alla servrar (teambeslut 2026-12-02). Klientzonens F6 påverkas inte.
- **Övervägda alternativ:**
  - Öppen 443 som tidigare: dnf-uppdateringar går att köra utan konstigheter och det är enkelt att drifta, på bekostnad av att en angripare som tagit sig in på servern kan föra ut stulen data krypterat på port 443, och skadlig kod på servern kan kontakta angriparens server och ta emot kommandon. Efter ett intrång kan en angripare ladda ned fler verktyg, till exempel för att ta sig vidare till andra servrar.
  - Fast dnf-spegel: dnf hämtar alltid från en bestämd spegel, så D7 skulle kunna snävas in till bara den spegelns adresser i stället för hela internet. Det som fällde det var att tiden inte fanns för att göra alla ändringar i repofilerna i /etc/yum.repos.d, och testning hade inte hunnits med före leveransen. Det skulle även vara sårbart om spegeln går ner eller byter IP-adress, för då slutar uppdateringarna att fungera utan att någon märker det.
- **Beslut:** D7 togs bort ur zon.nft och ligger kvar som kommentar. Vid patchning tas #-tecknet bort och regelverket laddas om. Då öppnas D7-flödet och patchningen kan genomföras. Efteråt läggs #-tecknet tillbaka före regeln och regelverket laddas om för att stänga flödet igen.
- **Konsekvenser:** Bättre: om en angripare tar sig in på servern kan hen inte längre föra ut stulen data krypterat över 443, skadlig kod kan inte kontakta angriparens server över 443, och angriparen kan inte ladda ned fler verktyg den vägen för att ta sig vidare till andra servrar. Andra vägar ut, som DNS (D3), finns kvar, se incidentrapporten. Sämre: servern får inga säkerhetsuppdateringar mellan patchfönstren, och någon måste komma ihåg att öppna D7, uppdatera och stänga igen. Rekommenderat nästa steg: en fast dnf-spegel, så att uppdateringar kan gå automatiskt utan att 443 öppnas mot hela internet. Verifierat 2026-12-01: D7-stangd och D7-nek tysta, ZON-UT-DROP med DPT=443 (bevis-manuella.txt).


## ADR-H2: zonvakt körs under egen SELinux-policy i enforcing

- **Status:** beslutad (vecka 7)
- **Kontext:** Zonvakt kör som root och hamnade i unconfined_service_t, så overtrad kunde skriva i /etc. Tar någon över tjänsten kan den alltså ändra systemets inställningar. Webbservern ligger i DMZ och nås från internet, så en övertagen tjänst här är det troligaste första steget för en angripare.
- **Övervägda alternativ:**
  - Stänga av SELinux eller köra permissive: enklast, inga AVC-nekanden att felsöka. Men utan enforcing gäller bara DAC, och root går förbi den. En övertagen tjänst som kör som root kan då göra vad som helst på servern.
  - Låta zonvakt ligga kvar i unconfined_service_t: SELinux är på, men just zonvakt begränsas inte. Det är samma läge som ovan för den tjänst det gäller – overtrad kan fortfarande skriva i /etc.
- **Beslut:** Zonvakt får en egen domän, zonvakt_t (zonvakt.te, .fc och .if), och SELinux står i enforcing nu och efter omstart.
- **Konsekvenser:** Bättre: zonvakt får bara göra det policyn tillåter. overtrad nekas och loggas som AVC, även om tjänsten kör som root. Sämre/kvarstående: policyn är bredare än planerat. Zonvakt får också läsa filer i /etc och /etc/passwd, köra python3 och lyssna på valfri oreserverad port, inte bara 7546. Den får inte skriva i /etc. Att begränsa den till enbart port 7546 återstår (U7.6). Verifierat: verifiera-hardning (GÄLLER zonvakt kör i egen domän zonvakt_t, zonvakt-domänen är inte permissiv), senast 2026-12-01 efter omstart.

- ## ADR-H3: Loggflödet (D5) låst till eth1

- **Status:** beslutad (2026-11-26, efter den muntliga valideringen)
- **Kontext:** Loggarna är beviset på vem som gjorde vad, även om servern tas över (MCFFS 2026:11 4 kap. 21 och 25 §§). Loggservern 172.20.1.58 nås via labbnätet på eth1. Regeln släppte tidigare ut tcp/6514 till loggservern utan att ange nätkort, så det var routningen som avgjorde vilken väg loggarna tog. Peter påpekade i valideringen att loggflödet inte var låst till eth1.
- **Övervägda alternativ:**
  - Bara mål och port, utan nätkort (som tidigare): enklare regel som fungerar så länge routningen är rätt. Men om routningen ändras, av misstag eller av en angripare, kan loggtrafiken gå ut på det publika nätkortet eth0 utan att regelverket stoppar den.
- **Beslut:** `oifname "eth1" ip daddr 172.20.1.58 tcp dport 6514 accept`. Loggarna får bara lämna servern på eth1, krypterat med TLS och med certifikatkontroll mot log.sec.chas-lab.dev.
- **Konsekvenser:** Bättre: loggflödet följer exakt flödestabellen (D5), och en ändrad routning kan inte skicka loggarna ut på internet. Sämre: om nätkortet byter namn stoppas loggarna av vår egen regel. rsyslogs kö på disk gör att inga poster förloras, men de kommer fram först när felet är rättat. Verifierat: U9.2 (testhändelsen kom över TLS, 2026-12-01) och omstartstestet 2026-12-01 (anslutningen till 6514 gick via 172.20.1.146 på eth1).

## D10 – labböppning för U9.1

Se Stefs ADR-S4 (docs/vecka_09/elev-24/beslutsposter.md). Teamet följer den sedan 2026-12-02: D10 släpper bara in kursens kontroll från 172.20.1.203 på port 80.
