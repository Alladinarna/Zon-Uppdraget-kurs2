# CTF-slutkedjan U9.1–U9.3 – kvitton för elev-46

Kvitton till testprotokollet: ctf-servern provade demons beats mot elev-46. Flaggorna lämnas in personligen och står inte här. Tider i UTC.

| Kontroll | Tid (UTC) | Kommando på jump | Utfall |
|---|---|---|---|
| U9.1 Segmenteringen i drift (beat 1) | 2026-12-01 ≈ 13:46, omkörd 2026-12-02 09:06 efter att D10 smalnats av | `kontrollera U9.1 stopp=7546 slapp=80` | tcp/80 från 172.20.1.203 släpps igenom (D10), tcp/7546 stoppas (D9 släpper bara ctf, resten policy drop) |
| U9.2 Loggkedjan levererar | 2026-12-01 ≈ 12:46 | `kontrollera U9.2` | Testhändelsen hittad på loggservern, kom över TLS, tidssynk synkroniserad |
| U9.3 Larmet går (beat 2) | 2026-12-01 ≈ 13:28; 2026-12-02 start 07:26:12, larm 07:27 | `kontrollera U9.3 start` → `kontrollera U9.3` | 8 × Invalid user från 172.20.1.10. Monitorn "T1110 brute force mot elev-46" larmade inom en minut |

**Första försöket med U9.3** (2026-12-01) blev underkänt: kontrollen kördes direkt efter start, innan monitorn hunnit köra. Godkänt vid nästa körning.

**Omkört testskript:** resultat-elev-46.csv (2026-12-01) och resultat-jump.csv (2026-12-02, efter att D10 smalnats av). Alla TCP-fall OK.
