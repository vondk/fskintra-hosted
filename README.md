# fskintra-hosted

En lille tjeneste, der kører [fskintra](https://github.com/vondk/fskintra)
for flere forældre. Forældrene tilmelder sig på en webside med en
invitationskode og indtaster selv deres ForældreIntra-login. Derefter får de
nye beskeder, opslag, ugeplaner, lektier og billeder som mails, uden selv at
hoste noget og uden Home Assistant.

Siden *Overblik* samler lektier, afleveringer, ture og ændringer fra
ugeplanerne pr. barn. Forælderen kan også lave et hemmeligt kalenderlink
(ICS) og abonnere på det i sin egen kalender. Har forælderen sin egen
fskintra og Home Assistant, kan den hente overblikket via et hemmeligt link
(`fskintra.py --overview-from-url`), så AI kun kaldes her.

Kører på Fly.io i EU (én maskine og et krypteret volume, ca. 35 kr/md inkl.
moms for en klasse).

## Arkitektur

```
Fly Machine (fra), non-root
├─ gunicorn :8080  offentlig app (Flask, server-renderet, uden JavaScript,
│                  kan installeres som web app via manifest.webmanifest)
├─ :9090           admin, ikke eksponeret, kun via `fly proxy`
├─ 127.0.0.1:9191  AI-cache foran Claude API: forældre med samme ugeplan
│                  deler ét svar, og fskintra får aldrig API-nøglen
├─ planlægger      hver halve time kl. 6-22, én forælder ad gangen
│   └─ subprocess: vendor/fskintra/fskintra.py  (env kun fra en allowlist)
├─ /data/app.db         SQLite, hemmeligheder AES-256-GCM-krypteret
└─ /data/tenants/<id>/  FSKINTRA_ROOT pr. forælder (0700)
    └─ overblik.json    skrives af fskintra, vises på /overblik, som
                        kalender på /kalender/<token>.ics og som JSON
                        til Home Assistant på /overblik/<token>.json
```

`vendor/fskintra` er et git submodule, der er låst til en bestemt commit.

## Sikkerhed i korte træk

* **Kodeord og API-nøgler** krypteres med AES-256-GCM. AAD binder dem til
  forælder og felt. Nøglen findes kun som Fly secret og sendes aldrig til
  fskintra-processen.
* **Login** sker kun med engangslinks eller -koder på mail. Der gemmes kun
  SHA-256 af tokens og sessions. Links skal bekræftes med et klik, så
  mail-scannere ikke kan bruge dem. Koden er til web appen på
  hjemmeskærmen (den har egne cookies) og virker kun sammen med en cookie
  i den browser, der bad om den.
* **Nye modtagere** skal godkendes fra login-mailen og bekræftes af
  modtageren selv.
* **Skoler** vælges fra en allowlist (`*.m.skoleintra.dk`). Det forhindrer
  SSRF.
* **Web:** CSRF, strict CSP uden JS, HSTS og rate limits. Der er ingen
  access-log, fordi URL'er kan indeholde tokens.
* **Kalenderlinket** er valgfrit og virker som et kodeord til kalenderen
  (kun læsning). Der gemmes en SHA-256 til opslag og en krypteret kopi, så
  det kan vises igen. Det kan fornyes eller slås fra. **Linket til Home
  Assistant** virker på samme måde, men med sit eget token, for det viser
  hele overblikket.
* **Afvist login** sætter forælderen på pause med det samme, så kontoen hos
  skolen ikke låses.
* **Dataminimering:** Der gemmes ingen kopier af sendte mails. Cachen
  slettes efter 30 dage, log efter højst 30 dage, og ugeplaner og seneste
  ændring efter 14 dage. Pauserede forældre mister hentede filer efter 30
  dage og hele kontoen efter 90 (med varsel på mail). Ufærdige tilmeldinger
  slettes efter 7 dage. Se `app/retention.py`.
* **Supply chain:** Afhængigheder er låst med hashes, og base-image og
  actions er låst på digest/SHA. Renovate (Claude-review), CodeQL, bandit og pip-audit
  kører i CI.

Se [SECURITY.md](SECURITY.md) og [docs/drift.md](docs/drift.md).

## Udvikling

```bash
git clone --recurse-submodules https://github.com/vondk/fskintra-hosted
cd fskintra-hosted
python3.12 -m venv .venv && . .venv/bin/activate
pip install --require-hashes --no-deps -r requirements.txt
pip install -r requirements-dev.txt
python -m pytest
```

Testene kræver en dansk locale (`da_DK.UTF-8`). Afhængighederne opdateres
med:

```bash
uv pip compile --python-version=3.12 --generate-hashes requirements.in --output-file=requirements.txt
```

## Licens

BSD 3-clause, se [LICENSE](LICENSE). `vendor/fskintra` har sin egen licens
(`vendor/fskintra/LICENSE.txt`).
