# CTF-slutkedjan U9.1–U9.3 – kvitton för elev-09

Kvitton till testprotokollet: ctf-servern provade demons beats mot elev-09. Flaggorna lämnas in personligen och står inte här. Tider i UTC, ungefärliga.

| Kontroll | Tid (UTC) | Kommando på jump | Utfall |
|---|---|---|---|
| U9.1 Segmenteringen i drift (beat 1) | 2/12 ≈ 09:07 | `kontrollera U9.1 stopp=7509 slapp=80` | "tcp/80 från 172.20.1.203: släpps igenom · tcp/7509 från 172.20.1.203: stoppas". 80 släpps av D10, och 7509 faller i policy drop eftersom D9 bara släpper in ctf |
| U9.2 Loggkedjan levererar | 1/12 ≈ 11:01 | `kontrollera U9.2` | "testhändelsen … på loggservern: hittad, kom över TLS · tidssynk (chronyc): synkroniserad". Före kontrollen: TLS-anslutning till log på 6514 uppe (`ss`), chrony mot ntp1.hetzner.de, Leap status Normal |
| U9.3 Larmet går (beat 2) | 1/12 ≈ 11:20 | `kontrollera U9.3 start` → `kontrollera U9.3` | Monitorn "T1110 brute force – minst 5 misslyckade inloggningar på 5 min" larmade. Monitorn körs varje minut, och larmet kom inom cirka 2 minuter |

## Ändringar som kontrollerna ledde till

- **D10:** första körningen av U9.1 (1/12) gav ingen port att släppa igenom, eftersom regelverket bara släppte in jump och ctf. D10 lades till, först för hela labbnätet och sedan, 2/12, bara för kontrollkällan 172.20.1.203. Se flödestabellen och teamets beslutsunderlag, avsnitt 3.
- **ct state invalid drop** lades till i ut-kedjan 2/12, efter återkoppling från den muntliga valideringen.

## Omkört testskript

2/12: 13 av 13 OK. F8-till ändrades från `oppen` till `avvisad` efter felsökning med tcpdump. Se `docs/vecka_04/elev-09/Bevis/testprotokoll-student-fran-elev-09-20261202T095219Z.csv`.
