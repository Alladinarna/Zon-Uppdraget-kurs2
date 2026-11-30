# Avvikelselista – elev-24 (U8.1)

Milstolpe v08 "Utredd incident med tidslinje". Alla tider i UTC, från fångsten.

## Tidslinje – nätverk ↔ logg

Observation (det som syns i fångsten eller loggen) och slutsats (min tolkning) står i separata kolumner.

| # | Tid (UTC) | Observation – nätverk (pcap) | Observation – logg | Slutsats / ATT&CK | Status |
|---|-----------|------------------------------|--------------------|-------------------|--------|
| 0 | 11:07:10 → | .124 → .58:1514: SYN, svaret är alltid RST, exakt var 5:e s, #5–#624 (38 SYN + 38 RST) | – | Felkonfiguration: loggklienten pekar på en port där ingen lyssnar (inget angrepp) | belagd |
| 1 | 11:09:08–11:09:20 | .108:44000 → .124: SYN mot 220 olika portar (12–1023), en gång var, RST tillbaka, #93–#537 | ingen post | Portskanning – T1046 | **lucka 1** |
| 2 | 11:09:29 | .108:52984 → .124:22: en SSH-session, 10 paket, 5 382 byte, 16 s, #543–#600 | `2026-11-18T11:09:30.366 UTC sshd[59269]: Accepted password for student from 172.20.1.108 port 52984` (nonce=bb58deda), Wazuh regel 5715, nivå 3, inget larm | Lyckad inloggning med giltigt konto – T1078 | belagd, **lucka 4** |
| 3 | 11:09:34 | .124:45098 → .112:22: SSH-session, 10 paket, 0,2 s, #552–#561, medan session #543 pågår | ingen post från .112 | Lateral rörelse från min server – T1021 | **lucka 2** |
| 4 | 11:09:38–11:09:42 | 14 TXT-frågor (typ 16) från .124 mot `*.sync.telemetri-app.net` med långa kodade labels, #564–#596 | ingen post (DNS-frågor loggas inte) | Exfiltration via DNS – T1048 | **lucka 3** |

## AI-domar

| AI-förslag | Dom | Kommando/filter som avgjorde | Utfall |
|------------|-----|------------------------------|--------|
| "Det finns brute force mot SSH (T1110)" | **fel** | SSH-flöden .108 → .124:22 | bara 1 SYN-kontroll (#462) + 1 session (#543), inga upprepade korta sessioner |
| Filter `dns.qry.type == 16` för att hitta tunneln | **stämmer** | samma filter | 14 TXT-frågor #564–#596 |
| "Flödet mot 1514 är en skanning" | **fel** | `tcp.dstport==1514` | ett mål, en port, jämn takt på 5 s → trasig loggklient (bekräftat av U8.4) |
| "Angriparen laddade upp data via HTTPS" | **fel** | `tcp.port==443`, `tls` | Fångsten säger emot förslaget. `tcp.port==443` ger 0 paket, och det finns ingen TLS-post på någon port. TCP-nyttolast finns bara på port 80 (395 byte, korta HTTP-anrop in till servern) och 22 (SSH). Exfiltrationen gick via DNS. *(Rättat 30/11 efter granskning: domen var "ogrundat", men det finns belägg emot, och då är domen fel.)* |
| "Angriparen använde ett giltigt konto" | **stämmer** (efter U8.3) | sshd `Accepted` i wazuh-archives | posten matchar tid, källa och port |

## Ändringsförslag per lucka

| Lucka | Ändring | Typ |
|-------|---------|-----|
| 0 – loggklienten skickar till 1514 | Rätta vidarebefordran till loggserverns riktiga port (log tar emot på **514/6514**, inte 1514). Lägg dessutom en kontroll i verifieringsskriptet: varnar om `ss -tn` visar SYN-SENT/RST mot loggservern. Kontrollerat 2026-11-24: den riktiga servern är rätt konfigurerad (`/etc/rsyslog.d/90-logg.conf:22` → `target="172.20.1.58" port="6514" protocol="tcp"`), så felet finns bara i scenariot. | loggstrategi |
| 1 – skanningen syns inte | Lägg en nftables-regel som loggar nya inkommande anslutningar till stängda portar med rate limit: `ct state new limit rate 10/second log prefix "NFT-SCAN "`. Lägg en Wazuh-regel som larmar när en källa träffar >20 portar på 10 s. | loggstrategi |
| 2 – lateral SSH .124 → .112 syns inte | **Segmentering:** tillåt tcp/22 in till servrarna **endast från jump** (`ip saddr <jump> tcp dport 22 accept`, resten `drop` + `log`). **Logg:** vidarebefordra `authpriv.*` från alla servrar, plus en detektionsregel för SSH mellan interna servrar som inte kommer från jump. | segmentering + logg |
| 3 – DNS-tunneln syns inte | Tvinga DNS via en intern resolver med frågeloggning. Blockera direkt utgående 53 till externa resolvrar i paketfiltret. Larma på TXT-frågor och på långa eller många unika subdomäner mot samma domän. | segmentering + logg |
| 4 – lyckad inloggning från intern icke-jump-adress gav inget larm | Inloggningen från .108 syntes i loggen men fick bara regel 5715, nivå 3, så ingen larmade. Lägg en egen Wazuh-regel som bygger på 5715 och höjer nivån när `data.srcip` **inte** är jump. En lyckad SSH-inloggning som inte kommer via jump ska alltid larma. | loggstrategi |
