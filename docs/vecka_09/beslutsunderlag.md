# Beslutsunderlag – Zonuppdraget, team 1 Alladinarna

Underlag för de beslut vi fattade i Zonuppdraget, med alternativ vi valde bort och skälen. Varje skäl landar i en klassad tillgång (docs/vecka_01/tillgangar.md), ett krav eller en fråga som ska kunna besvaras i efterhand. Detaljerna står i varje persons beslutsposter (ADR) i docs/vecka_09/elev-NN/.

## Krav som styr besluten
[Kort inledning – vem som helst: cybersäkerhetslagen (2025:1506) 2 kap. 3 § (lämpliga och proportionella åtgärder: åtkomstkontroll, incidenthantering, kryptering) och 5 § (tidig varning inom 24 timmar från kännedom). MCFFS 2026:11 3 kap. 11 § (klassning), 4 kap. 11 § (segment och bara godkända informationsflöden), 21–23 och 25 §§ (loggning, analys, korrekt tid, kryptering vid överföring).]

## 1. Zonindelning och klassning – Naima
Zonerna följer klassningen i tillgångsförteckningen. Tillgångar med samma känslighet och driftkritikalitet ligger i samma zon, och mellan zonerna släpps bara flödena i flödestabellen (MCFFS 2026:11 3 kap. 11 § och 4 kap. 11 §). Gäster och klienter är skilda från servrarna, och den publika webben ligger i en egen DMZ eftersom den tar emot trafik från internet. Webben får bara hämta data från applikationsservern (F9), aldrig direkt från databasen.

Databasen är kundens mest känsliga tillgång (Hög/Hög), med hela företagets information inklusive kunduppgifter. Därför ligger den i en egen zon som bara Serverzonen når, och bara på port 5432 (F10). Vi valde bort att lägga databasen i Serverzonen tillsammans med applikationen. Det ger färre zoner och regler, men då når en angripare som tar över en applikationsserver databasen på alla portar, inte bara 5432. Vi valde också bort en zon per server. Det ger mest isolering, men många subnät med nästan likadana regler som är svåra att hålla i ordning. I stället har varje server en egen värdbrandvägg med policy drop, så att servrar i samma zon inte litar på varandra bara för att de sitter i samma nät (NIST SP 800-207, grundsats 2). (ADR-D1)

## 2. Loggkedjan och detektionerna – Stef
Loggarna skickas centralt till loggservern över TLS på port 6514, med certifikatkontroll och kö på disk, eftersom kunden i efterhand ska kunna visa vem som gjorde vad även om en server tas över – en angripare med root kan radera lokala loggar (MCFFS 4 kap. 21, 23 och 25 §§). Vi valde bort klartext på port 514: enklare, men loggarna kan läsas och förfalskas på nätet. Larmet för brute force (T1110) räknar misslyckade inloggningar och körs varje minut, så att vi får kännedom i tid för fristen på 24 timmar. Ett längre intervall valdes bort eftersom larmet då kommer för sent. Ett långsamt eller utspritt angrepp under tröskeln syns inte och står under kvarstående risker. (ADR-S1, ADR-S2)

## 3. SSH-åtkomst och labböppningar – Stef
SSH släpps bara in från jump och kontrolltjänsten, även på det interna nätet, eftersom nätverksplats inte ska ge tillit (NIST SP 800-207, grundsats 2). Kortlivade SSH-certifikat efter MFA valdes bort eftersom labbet saknar CA och identitetstjänst. Det står som rekommenderat nästa steg, eftersom den som tar över jump i dag når SSH på alla servrar. Kursens kontroller får smala öppningar, en regel per källa och port (D10 bara för kontrollkällan .203, inte hela labbnätet), eftersom bara godkända flöden ska tillåtas (MCFFS 4 kap. 11 §). Öppningarna ska tas bort när kursen är klar. (ADR-S3, ADR-S4)

## 4. Utgående trafik, härdning och loggflödet – Hugo
D7, som släppte ut port 443 till hela internet för paketuppdateringar, är stängd på servrarna och öppnas bara under patchfönster. Om en server tas över kan angriparen då inte ringa hem, föra ut data eller hämta verktyg över 443. Vi valde bort att låta 443 vara öppen, och en fast dnf-spegel, som hade krävt ändrade repofiler och blir sårbar om spegeln går ner. Priset är att uppdateringar bara kommer in under patchfönster. Fast spegel är rekommenderat nästa steg (ADR-H1). Zonvakt körs under en egen SELinux-policy i enforcing i stället för att SELinux stängs av, eftersom tjänsten kör som root och annars kunde ändra systemets inställningar. Utan enforcing går root förbi de vanliga rättigheterna. Policyn är bredare än planerat, och att begränsa den till tjänstens egen port återstår (ADR-H2). Loggflödet är låst till nätkortet mot labbnätet, så att en ändrad routning inte kan skicka loggarna ut på internet (ADR-H3).

## 5. Ändringar ur incidentrapporten – Gabriel
I incidenten i vecka 8 syntes hela angreppet i trafiken, men bara den lyckade inloggningen fanns i loggarna, och inget steg gav larm: skanningen, lösenordsgissningen, inloggningen och utförseln via DNS. Lösningen kunde alltså utreda i efterhand men inte upptäcka i tid, och fristen på 24 timmar räknas från kännedom (cybersäkerhetslagen 2 kap. 5 §). Genomfört: loggkedjan över TLS är kontrollerad och brute force-larmet går inom ungefär en minut (CTF U9.2 och U9.3, 30/11 och 2/12). Den viktigaste ändringen är ett larm på lyckad inloggning som inte kommer via jump, eftersom det hade larmat i steg 3, innan data fördes ut. Vi valde bort att fortsätta larma bara på misslyckade försök, eftersom en angripare som redan har ett lösenord då loggar in utan att någon märker det (ADR-G1). Planerat: loggning av snabba skanningar i paketfiltret, loggning av serverns DNS-frågor och larm på SSH mellan interna servrar. De står under kvarstående risker tills de är gjorda.

## Kvarstående risker

| Risk | Varför det spelar roll | Rekommenderat nästa steg |
|---|---|---|
| Lösenords- och root-inloggning i SSH tillåts fortfarande (elev-46) | Lösenord kan gissas; verifiera-hardning visar GÄLLER INTE på båda | Nyckelinloggning för alla konton, därefter stängs lösenord och root av |
| Jump når SSH på alla servrar | Den som tar över jump når alla servrar – tillit via plats (NIST 800-207 grundsats 2) | Kortlivade SSH-certifikat efter MFA, och larm på inloggning som inte kommer från jump |
| Uppdateringar bara under patchfönster (D7) | Säkerhetsuppdateringar kommer inte in mellan fönstren | Fast dnf-spegel så att uppdateringar kan gå automatiskt utan öppen 443 mot hela internet |
| Labböppningar för kursens kontroller (D2, D8, D9, D10) | Flöden som inte finns i kundens flödestabell | Tas bort när kursen är klar |
| Zonvakts SELinux-policy är bredare än planerat | Tjänsten kan läsa /etc och lyssna på fler portar än sin egen | Begränsa policyn till tjänstens egen port |
| Brute force-larmet har en tröskel | Ett långsamt eller utspritt angrepp under tröskeln syns inte | Larm per källa över längre tid, och larm på lyckad inloggning från oväntad källa |
| Snabba skanningar loggas inte (incidentrapporten, L1) | Loggregeln har en gräns på 10 rader per minut, så en skanning mot många portar syns inte och larmar inte | Regel som loggar källor med många nya anslutningsförsök per sekund, med eget prefix och larm i Wazuh |
| Utförsel via DNS syns inte (incidentrapporten, L3) | Servern loggar inte sina namnuppslag, så data kan föras ut utan spår i loggarna | Lokal resolver som loggar varje fråga till loggservern, larm på långa namn eller många frågor till samma domän |
| Lateral rörelse mellan servrar larmar inte (incidentrapporten, L4) | Syntes i två av teamets fångster, utan loggpost | SSH in bara från jump, och larm på SSH mellan interna servrar |
| Klienternas webbtrafik går till alla adresser (F6, elev-09) | En kapad klient kan ringa hem på 443, och det ser ut som vanlig webbtrafik | En proxy som klienterna måste gå via och som loggar och filtrerar |
