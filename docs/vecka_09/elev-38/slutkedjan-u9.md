# CTF-slutkedjan U9.1–U9.3 – kvitton för elev-38

Kvitton till testprotokollet: ctf-servern provade demons beats mot elev-38. Flaggorna lämnas in personligen och står inte här. Tider i UTC.

| Kontroll | Tid (UTC) | Kommando på jump | Utfall |
|---|---|---|---|
| U9.1 Segmenteringen i drift (beat 1) | 2026-12-02 ≈ 13:21, efter att D10 lagts till | `kontrollera U9.1 stopp=7538 slapp=80` | tcp/80 från 172.20.1.203 släpps igenom (D10), tcp/7538 stoppas (D9 släpper bara ctf, resten policy drop) |
| U9.2 Loggkedjan levererar | 2026-12-02 ≈ 13:44 | `kontrollera U9.2` | Testhändelsen hittad på loggservern, kom över TLS, tidssynk synkroniserad |
| U9.3 Larmet går (beat 2) | 2026-12-02, godkänd ≈ 13:47 | `kontrollera U9.3 start` → `kontrollera U9.3` | 8 misslyckade inloggningar med påhittade användarnamn. Monitorn "T1110 brute force mot elev-38" larmade inom ett par minuter |

**Ändringar före körningen (2026-12-02):** D10 lades till (bara 172.20.1.203 på tcp/80), D7 stängdes och ctf-reglerna fick id:na D8 och D9. Se [elev-38-zon.nft](../../vecka_05/elev-38/elev-38-zon.nft).

**Konsekvens av att D7 stängdes:** git på servern når inte GitHub, eftersom git använder tcp/443. För att uppdatera repot från servern öppnades 443 tillfälligt i minnet (`nft insert rule`) och stängdes igen genom att regelfilen laddades om. Kontrollerat med `sudo nft list ruleset | grep "dport 443"`: ingen träff.
