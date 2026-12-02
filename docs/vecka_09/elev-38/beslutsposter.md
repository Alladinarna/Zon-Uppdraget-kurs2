# Beslutsposter (ADR) – elev-38, Databaszonen

## ADR-D1: Databasen i en egen zon som bara applikationen når, på en port

- **Status:** beslutad (vecka 3), tillämpad i elev-38:s regelverk (vecka 4)

- **Kontext:** Databaszonen är klassad Hög/Hög ([tillgangar.md](../../vecka_01/tillgangar.md)). Kommer obehöriga åt databasen kommer de åt hela företagets information, inklusive kunduppgifter. Enligt MCFFS 2026:11 3 kap. 11 § ska informationen klassas. Enligt 4 kap. 11 § ska nätet delas i segment, och bara godkända informationsflöden får tillåtas mellan dem.

- **Övervägda alternativ:** att lägga databasen i Serverzonen tillsammans med applikationen. Det ger färre zoner och regler, och applikationen och databasen hör ihop i drift. Men då når allt i Serverzonen databasen på alla portar, och en angripare som tar över en applikationsserver når databasen direkt.

- **Beslut:** en egen zon, Databaszonen 10.40.1.160/29. In tillåts bara F10 (Serverzonen 10.40.1.96/27 → tcp 5432) och administration via jump (F16, D1). Ut tillåts bara loggar till log (F13/D5), DNS, tid, DHCP och paketuppdateringar (D3–D7). Allt annat stoppas av `policy drop` ([flodestabell.md](../../vecka_03/flodestabell.md), [elev-38-zon.nft](../../vecka_05/elev-38/elev-38-zon.nft)).

- **Konsekvenser:**
  - En angripare som tar över en applikationsserver når databasen bara på port 5432, inte på SSH eller andra tjänster.
  - Ny tjänst i Databaszonen kräver en ny rad i flödestabellen och en regel.
  - Regeln för loggar i klartext på tcp 514 finns kvar i regelverket, fast loggarna går över TLS på 6514 sedan vecka 5. Den ska tas bort, samtidigt på alla fyra servrar (kvarstående risk).
  - I labbet körs ingen databas ännu: inget lyssnar på 5432 (`ss -tlnp`, 2026-11-23). Flödet F10 är förberett men inte testat mot en riktig databas. Det står under kvarstående risker.

## ADR-D2: Egna tjänster körs under en egen tvingande SELinux-policy

- **Status:** beslutad (vecka 7)

- **Kontext:** Tjänsten zonvakt kör som root. Utan egen policy hamnar den i `unconfined_service_t` och kunde skriva `/etc/zonvakt-otillaten`. Filrättigheterna (DAC) stoppar inte root. Databaszonen är Hög/Hög, så en tjänst som tas över får inte kunna ändra systemets konfiguration. Cybersäkerhetslagen (2025:1506) 2 kap. 3 § kräver säkerhetsåtgärder, bland annat åtkomstkontroll.

- **Övervägda alternativ:**
  1. Låta tjänsten köra i `unconfined_service_t`. Det fungerar direkt och kräver inget arbete, men MAC skyddar inte då.
  2. Ta förslagen från `audit2allow` rakt av. Tjänsten fungerar, men förslagen innehöll `files_manage_etc_files`, alltså just skrivningen i /etc som skulle stoppas.
  3. Sätta SELinux i permissive när något strular. Det döljer problemet i stället för att lösa det.

- **Beslut:**
  - En egen policymodul med domänen `zonvakt_t` ([zonvakt.te](../../vecka_07/elev-38/policy/zonvakt.te)).
  - Varje rad från audit2allow granskades. `files_manage_etc_files` och `auth_etc_filetrans_shadow` togs inte med.
  - Permissivt läge användes bara för domänen under felsökningen, och raden togs bort sedan.
  - SELinux står i Enforcing både nu och efter omstart.
  - Filkontext sätts med `semanage fcontext` och `restorecon`, inte med `chcon`, så att den tål en relabel.

- **Konsekvenser:**
  - `overtrad` nekas trots root. AVC löpnummer 2536 (`denied { write }` på `etc_t`, `permissive=0`) syns lokalt och i Wazuh (rule.id 100200).
  - [verifiera-hardning](../../vecka_07/elev-38/verifiera-hardning) kontrollerar läget efter omstart.
  - Nya funktioner i tjänsten kräver en policyändring. audit2allow missade `read` och `write` på uttaget, och det märktes först när tjänsten testades. Varje policyändring ska därför testas.
  - `corenet_tcp_bind_generic_port` låter tjänsten binda vilken oreserverad port som helst. Det är bredare än nödvändigt (kvarstående risk, kan snävas in med en egen porttyp).

## ADR-D3: Stoppad trafik loggas med en gräns – ändras efter incidenten

- **Status:** beslutad (vecka 4), med en ändring som kommer ur incidentrapporten (vecka 8)

- **Kontext:** Kunden ska i efterhand kunna svara på frågan: vem försökte nå något i Databaszonen som inte är tillåtet? MCFFS 2026:11 4 kap. 21 § kräver loggning och att loggarna skyddas, och 22 § att de analyseras. Loggservern (Loggzon, Hög/Medel) får samtidigt inte kunna dränkas av trafik som en angripare skapar.

- **Övervägda alternativ:**
  1. Logga varje stoppat paket utan gräns. Det ger full bild, men en skanning eller översvämning kan fylla loggservern och dränka andra poster.
  2. Inte logga stoppad trafik alls. Det är tyst och billigt, men då syns inga försök.

- **Beslut (vecka 4):** sist i kedjan `in`: `limit rate 10/minute log prefix "ZON-IN-DROP "`. Detektionen T1046 i Wazuh larmar på första träffen ([detektioner.md](../../vecka_06/elev-38/detektioner.md)).

- **Konsekvenser:**
  - Försök syns och larmar, och loggservern skyddas mot översvämning.
  - Incidenten visade svagheten: en skanning med 220 SYN på 11 sekunder blir bara några rader, och det går inte att se att det var många portar (lucka L1 i [korrelationsrapporten](../../vecka_08/korrelationsrapport.md)).

- **Ändring (ur incidentrapporten):** behåll gränsen för den vanliga loggraden, men lägg till en regel med `meter` som räknar nya anslutningsförsök per källa och loggar källor med fler än 20 per sekund med prefixet `ZON-SKANNING`. Lägg till en detektion på prefixet i Wazuh (teamets förslag för L1). Då syns skanningen som en händelse per källa, utan att loggservern översvämmas.
