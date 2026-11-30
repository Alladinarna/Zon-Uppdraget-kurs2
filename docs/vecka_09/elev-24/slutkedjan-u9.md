# CTF-slutkedjan U9.1–U9.3 – kvitton för elev-24 (2026-11-30)

Kvitton till testprotokollet: ctf-servern provade demons beats mot elev-24. Flaggorna lämnas in personligen och står inte här.

| Kontroll | Tid (UTC) | Kommando på jump | Utfall |
|---|---|---|---|
| U9.1 Segmenteringen i drift (beat 1) | 30/11 ≈ 10:31 | `kontrollera U9.1 stopp=7524 slapp=80` | "tcp/80 från 172.20.1.203: släpps igenom · tcp/7524 från 172.20.1.203: stoppas". Regeln `U9.1 kontroll från annan intern källa (labb)`, och 7524 faller i `policy drop` |
| U9.2 Loggkedjan levererar | 30/11 förmiddag (före 10:24) | `kontrollera U9.2` | "testhändelsen … på loggservern: hittad, kom över TLS · tidssynk (chronyc): synkroniserad" |
| U9.3 Larmet går (beat 2) | start 10:24:29, godkänd 10:25:54 | `kontrollera U9.3 start` → `kontrollera U9.3` | 8 × "Invalid user demo… from 172.20.1.10" (journalctl). Monitorn "T1110 brute force mot elev-24" larmade inom ≈ 1,5 min |

**Första försöket med U9.1** (`stopp=80 slapp=22`) gav "tcp/22 … STOPPAS (ska släppas)". Från 172.20.1.203 släpptes ingenting, eftersom SSH bara är tillåtet från jump och ctf. Det visar att filtret stoppar en intern källa som inte står i flödestabellen.

**Omkört testskript 30/11:** se [spårbarhetslistan](../../vecka_04/elev-24/sparbarhetslista.md) (11 av 12 OK, F10-till avviker eftersom inget lyssnar på 5432 på elev-38).
