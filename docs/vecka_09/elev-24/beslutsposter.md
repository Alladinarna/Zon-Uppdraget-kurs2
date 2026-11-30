# Beslutsposter (ADR) – elev-24, Serverzonen

Underlag till teamets beslutsunderlag (workshop 1, 2/12). Formen följer Nygard: titel, status, kontext, beslut och konsekvenser, plus övervägda alternativ. Varje skäl landar i en klassad tillgång, ett krav eller en fråga som ska kunna besvaras i efterhand.

## ADR-S1: Loggar skickas centralt över TLS med kö på disk
- **Status:** beslutad (vecka 5)
- **Kontext:** Serverzonen är klassad Hög/Hög ([tillgangar.md](../../vecka_01/tillgangar.md)). Kunden ska i efterhand kunna visa vem som loggade in och vad den gjorde som root, även om servern tas över. En angripare med root kan radera lokala loggar. Krav: MCFFS 2026:11 4 kap. 21 § (loggning och skydd av loggarna), 23 § (robust och korrekt tid) och 25 § (kryptering vid överföring).
- **Övervägda alternativ:** TCP 514 i klartext, som användes i vecka 4. Det är enklare och kräver ingen CA, men loggarna går att läsa och förfalska på nätet. UDP 514 tappar poster utan att någon märker det.
- **Beslut:** rsyslog skickar till log 172.20.1.58 på TCP 6514 med gtls och `x509/name` mot `log.sec.chas-lab.dev`, med en diskkö på 256 MB, `saveOnShutdown` och oändliga omförsök ([90-logg.conf](../../vecka_05/elev-24/90-logg.conf)). Tiden kommer från chrony mot ntp.hetzner.com, i UTC.
- **Konsekvenser:** CA:n måste delas ut till alla servrar. En tappad anslutning blir en kö i stället för förlorade poster. Byter log certifikat måste alla klienter lita på den nya CA:n. Verifierat 30/11 med U9.2 (testhändelsen kom över TLS, klockan synkad).

## ADR-S2: Brute force-larm per källa, minst 5 försök på 5 minuter, monitorn körs varje minut
- **Status:** beslutad (vecka 6)
- **Kontext:** inloggningsförsök mot SSH är det vanligaste första steget mot Serverzonen (ATT&CK T1110). Fristen för en tidig varning räknas från kännedom: 24 timmar enligt cybersäkerhetslagen (2025:1506) 2 kap. 5 §.
- **Övervägda alternativ:** en gemensam tröskel för alla källor. Den fångar distribuerade försök men gav fler falsklarm i normaltrafiken. Ett längre intervall, till exempel 10 minuter, är billigare, men då kommer larmet för sent både i en demo och en natt.
- **Beslut:** sökning i `wazuh-alerts-*` på rule.id 5710, 5712, 5760 och 5763, location elev-24, minst 5 träffar på 5 minuter per `data.srcip`, intervall 1 minut ([detektioner.md](../../vecka_06/elev-24/detektioner.md)).
- **Konsekvenser:** larmet kommer inom cirka 1,5 minut (U9.3, 30/11: försök 10:24:20 UTC, godkänt larm 10:25:54 UTC). Ett långsamt eller distribuerat angrepp med färre än 5 försök per källa syns inte. Det är en kvarstående risk.

## ADR-S3: SSH släpps igenom på källadress (jump och ctf) – kvarstående risk
- **Status:** beslutad (vecka 4), med en rekommenderad ändring
- **Kontext:** servrarna administreras bara via bastionen jump (Adminzonen, Hög/Hög). Enligt NIST SP 800-207 avsnitt 2.1, grundsats 2, ska nätverksplats inte ge tillit, och enligt grundsats 3 ska åtkomst beslutas per session.
- **Övervägda alternativ:** beslut per begäran med kortlivade SSH-certifikat som utfärdas efter MFA, med PE/PA och nftables som PEP. Det stämmer bättre med principen, men kräver en egen CA och en identitetstjänst som labbet inte har.
- **Beslut:** `ip saddr 172.20.1.2 tcp dport 22 accept` (D1/F16) och `ip saddr 172.20.1.10 tcp dport 22 accept` (D2), med nyckelinloggning. Alla inloggningar loggas centralt (ADR-S1).
- **Konsekvenser:** lätt att driva och lätt att testa (D1-till). Men den som tar över jump når SSH på alla fyra servrar utan att filtret stoppar något, och en lyckad inloggning från fel källa larmar inte i dag (lucka L5 i [korrelationsrapporten](../../vecka_08/)). Rekommenderat nästa steg: SSH-certifikat med kort giltighet och en detektion på inloggning som inte kommer från jump.

## ADR-S4: Labböppningar läggs till smalt och märks i regelverket
- **Status:** beslutad (vecka 4, tillämpad v7 och v9)
- **Kontext:** kursens kontroller (ctf 172.20.1.10, 172.20.1.203) måste nå vissa portar. Varje öppning är ett flöde som inte finns i kundens flödestabell. MCFFS 2026:11 4 kap. 11 § säger att bara godkända informationsflöden ska tillåtas.
- **Övervägda alternativ:** att öppna port 80 för hela labbnätet 172.20.1.0/24, som i kursens exempel. Det är enklare men släpper in alla klasskamraters servrar.
- **Beslut:** en regel per källa och port, med kommentar om vilken labb den gäller: `U7.2`, `D9`, `U9.1` ([zon.nft](../../vecka_04/elev-24/zon.nft), [spårbarhetslista](../../vecka_04/elev-24/sparbarhetslista.md)).
- **Konsekvenser:** regelverket växer med labbarna. Öppningarna ska tas bort när kursen är klar, och det står under kvarstående risker.
