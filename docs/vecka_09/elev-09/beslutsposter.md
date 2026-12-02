# Beslutsposter (ADR) – elev-09, ändringar ur incidentrapporten

Underlag till teamets beslutsunderlag, avsnitt 5. Formen följer Nygard: titel, status, kontext, övervägda alternativ, beslut och konsekvenser. Underlag: incidentrapporten och korrelationsrapporten från vecka 8, huvudfall elev-09. Tider i UTC.

## ADR-G1: Larm på lyckad inloggning som inte kommer via jump

- **Status:** föreslagen (vecka 9)
- **Kontext:** i incidenten loggades den lyckade inloggningen 11:09:23 (sshd "Accepted password", samma källport som paket 695), men den gav inget larm. Brute force-monitorn larmar bara på misslyckade försök. Servrarna ska bara administreras via jump (F16, D1), så en lyckad inloggning från någon annan adress ska inte förekomma. MCFFS 2026:11 4 kap. 21 § kräver loggning av åtkomst till system, och 22 § kräver att loggarna analyseras.
- **Övervägt alternativ:** att fortsätta larma bara på misslyckade försök. Det ger inga larm vid vanlig administration, men en angripare som redan har ett lösenord loggar in utan att någon märker det.
- **Beslut:** en egen regel i Wazuh som bygger på regel 5715 (lyckad SSH-inloggning) och höjer nivån när källadressen inte är jump.
- **Konsekvenser:** vi hade fått ett larm i steg 3, innan data fördes ut. Kursens kontroll från ctf kommer också att larma, så den behöver ett undantag eller en rad i testloggen innan den körs.

## ADR-G2: Brute force-larmet kontrolleras mot loggkedjan

- **Status:** genomförd (vecka 9)
- **Kontext:** i incidenten kom 17 inloggningsförsök (paket 337–) utan att larmet gick, eftersom inga Failed password-rader nådde loggservern.
- **Övervägt alternativ:** att lita på att monitorn fungerar eftersom den är konfigurerad. Det var just det som inte räckte i vecka 8.
- **Beslut:** kedjan prövas med CTF-kontrollerna: U9.2 (en händelse når loggservern över TLS, klockan är synkad) och U9.3 (åtta misslyckade inloggningar ger larm).
- **Konsekvenser:** båda godkända 30/11 och 2/12, larmet inom ungefär en minut. Kontrollen behöver göras om efter varje ändring i loggkedjan.

## Planerade ändringar (ur korrelationsrapporten)

| Lucka | Ändring | Status |
|---|---|---|
| L1 skanning | nftables-regel som loggar källor med många nya anslutningsförsök per sekund, med eget prefix och larm i Wazuh | planerad |
| L3 DNS-tunnel | lokal resolver som loggar varje fråga och skickar den till loggservern, larm på långa namn eller många frågor till samma domän | planerad |
| L4 lateral rörelse | SSH in bara från jump, larm på SSH mellan interna servrar | planerad |
| L5 inloggning utan larm | ADR-G1 | föreslagen |
