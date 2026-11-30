# redesigned-palm-tree – team Alladinarna

Teamrepo för ITSX26, kurs 2 på Chas Academy: zonindelning, brandvägg, central loggning och detektion i en labbmiljö på Hetzner.

## Teamet

| Namn | Server | Labbnät | Teamnät |
|---|---|---|---|
| Gabriel | elev-09 | 172.20.1.109 | 10.40.1.2 (Klientzon) |
| Stef | elev-24 | 172.20.1.124 | 10.40.1.98 (Serverzon) |
| Naima | elev-38 | 172.20.1.138 | 10.40.1.162 (Databaszon) |
| Hugo | elev-46 | 172.20.1.146 | 10.40.1.146 (DMZ) |

## Struktur

```
docs/
  vecka_01/ … vecka_06/   veckans dokumentation, en mapp per elev där det behövs
  metodbillagaAI.md       redovisning av AI-användning
```

## Arbetssätt

- Var och en arbetar i sin egen branch (namnet på branchen = förnamnet) och gör pull request mot main.
- Hela teamet granskar innan något läggs in i main.
- AI-användning redovisas i `docs/metodbillagaAI.md`.

Teamnätets adresser följer [adressplanen](docs/vecka_02/adressplan.md), som är källan som övriga dokument rättas mot.

## Innehållsförteckning (leveransen, vecka 9)

| Del | Var | Vecka |
|---|---|---|
| Tillgångar och klassning | [docs/vecka_01/tillgangar.md](docs/vecka_01/tillgangar.md) | 1–2 |
| Trafikbaslinje och lagerkarta | [trafikbaslinje.md](docs/vecka_01/trafikbaslinje.md), [lagerkarta.md](docs/vecka_01/lagerkarta.md) | 1 |
| Adressplan (subnät i det privata nätet) | [docs/vecka_02/adressplan.md](docs/vecka_02/adressplan.md) | 2 |
| Zonmodell och flödestabell | [flodestabell.md](docs/vecka_03/flodestabell.md), [Zero Trust-checklista](docs/vecka_03/Checklista%20Zero%20Trust-principer.md), [zoner-i-labbet.md](docs/vecka_04/zoner-i-labbet.md) | 3–4 |
| Regelverk och spårbarhetslista | `docs/vecka_04/elev-NN/zon.nft`, `sparbarhetslista.md`, `molnregler.md` (elev-38: [vecka_05/elev-38](docs/vecka_05/elev-38/)) | 4 |
| Testprotokoll med verifieringsskript | `docs/vecka_04/elev-NN/test.sh`, `testfall.csv`, `Bevis/` | 4, omkört v9 |
| Loggstrategi och skyddsbeskrivning | `docs/vecka_05/elev-NN/` (loggstrategi, loggkällekarta, skyddsbeskrivning, verifieringsanteckning) | 5 |
| Detektioner och playbooks | `docs/vecka_06/elev-NN/detektioner.md`, [playbooks/](docs/vecka_06/playbooks/), [triagelogg](docs/vecka_06/triagelogg.md) | 6 |
| Härdningsrapport med verifieringsskript | `docs/vecka_07/elev-NN/` (hardningsrapport, verifiera-hardning, zonvakt-policy) | 7 |
| Incidentrapport | `docs/vecka_08/` (korrelationsrapport, skillnadstabell, `elev-NN/avvikelselista.md`) | 8 |
| Beslutsunderlag | `docs/vecka_09/` (workshop 1, 2/12) | 9 |
| Metodbilaga för AI-stöd | [docs/metodbillagaAI.md](docs/metodbillagaAI.md), `docs/vecka_07/elev-NN/metodbilaga.md` | alla |

**Läsanvisning:** börja med adressplanen och flödestabellen. De beskriver miljön som allt annat hänvisar till. Gå sedan till din servers regelverk och spårbarhetslista (rad → regel → test) och kör `test.sh` för att se att regelverket gäller. Loggstrategin och detektionerna visar vad som syns i efterhand, och playbookarna visar vad du gör när något larmar.
