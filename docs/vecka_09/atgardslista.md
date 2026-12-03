# Åtgärdslista – Alladinarna

Underlag: kamratgranskningarna från sex team efter leveransmötet 3 december 2026.

## Rättas i repot

| # | Vad granskarna såg | Åtgärd | Status |
|---|---|---|---|
| 1 | Larmtiden var olika på två bilder: 1,5 min på bild 4 och under en minut på bild 6 | Vi kontrollerar tiden mot beviset och skriver samma tid överallt | Att göra |
| 2 | Det saknas en förklaring till varför vi valde våra adresser | Vi lägger till en kort motivering i adressplanen | Att göra |
| 3 | Det är oklart vilka angrepp som larmar inom en minut och vilka som inte gör det | Vi lägger till en tabell: "larmar i dag" och "larmar inte än" (L1, L3, L4, L5) | Att göra |
| 4 | Delen om tidssynkning var otydlig | Vi förtydligar i loggstrategin varför rätt tid behövs och hur chrony används (MCFFS 4 kap. 23 §) | Att göra |

## Redan planerat

| # | Vad granskarna såg | Var det står | Status |
|---|---|---|---|
| 5 | Ett larm saknas för lyckad inloggning som inte kommer via jump | ADR-G1 i docs/vecka_09/elev-09/beslutsposter.md | Planerat |
| 6 | Den som tar över jump når alla servrar | Kvarstående risker i beslutsunderlaget. Bättre lösning: MFA och kortlivade SSH-certifikat (ADR-S3) | Planerat |

## Lärdomar från presentationen

| # | Vad granskarna såg | Vad vi gör nästa gång |
|---|---|---|
| 7 | AI-användningen var för tunn i presentationen. Bara en rad och ett exempel | En egen bild med två eller tre exempel: vad vi matade in och hur vi kontrollerade svaret |
