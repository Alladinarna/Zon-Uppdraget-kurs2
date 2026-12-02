# Demo del 3 – originalskärmbilder (elev-46, 2026-12-02)

Originalen bakom utdragen på bilderna i del 3 av leveransmötet. Alla körningar gjordes 2026-12-02.
Servern och jump loggar i UTC, Wazuh visar svensk tid (UTC + 1 h).

| Fil | Beat | Vad den visar |
|---|---|---|
| 01-beat1-jump-7546-rc124.png | 1 Stoppas | Anslutning från jump till zonvakt (tcp/7546) får inget svar, rc=124, 07:22:47 UTC |
| 02-beat1-elev46-zon-in-drop.png | 1 Stoppas | ZON-IN-DROP på elev-46 för samma anslutning (IN=eth1, SRC=172.20.1.2, DPT=7546) |
| 03-beat2-elev46-invalid-user.png | 2 Larmar | 8 misslyckade SSH-inloggningar från ctf (172.20.1.10), 07:26:12–07:26:20 UTC |
| 04-beat2-loggsok-tls.png | 2 Larmar | Samma händelser mottagna på loggservern över TLS |
| 05-beat2-wazuh-larm-t1110.png | 2 Larmar | Larm från monitorn T1110 brute force mot elev-46, start 08:27 svensk tid |
| 06-beat3-discover-srcip-srcuser.png | 3 Triage | Discover: rule.id 5710/5712, källa och användarnamn, 8 träffar |
| 07-beat3-ingen-accepted.png | 3 Triage | Ingen lyckad inloggning (Accepted) från 172.20.1.10 |
| 08-beat3-triagepost.png | 3 Triage | Posten i triageloggen: beslut avfärda och lärdom |

Inloggningsförsöken startades med `kontrollera U9.3 start` på jump. Testet finns i testloggen, inlagt i efterhand.
Triageposten finns i docs/vecka_06/triagelogg.md. Larmtid: under en minut från första försöket till larm.
