# Drift på Fly.io

## 1. Forudsætninger

* Fly.io-konto **med 2FA** og `flyctl` installeret.
* Domæne til afsenderadressen og en SMTP-udbyder (fx Brevo, gratis op til
  300 mails/dag) med **SPF, DKIM og DMARC** sat op i DNS.
* Evt. en Anthropic API-nøgle i et separat workspace med lav *spend limit*.

## 2. Opret app og volume

```bash
fly apps create fskintra-hosted
fly volumes create data --app fskintra-hosted --region fra --size 1 --snapshot-retention 5
```

Volumet er krypteret som standard. Tjek med `fly volumes list`.

## 3. Hemmeligheder

Generér nøgler lokalt. De må aldrig ligge i git:

```bash
python3 -c "import os,base64;print(base64.b64encode(os.urandom(32)).decode())"   # MASTER_KEY
python3 -c "import secrets;print(secrets.token_urlsafe(16))"                      # INVITE_CODE
```

Gem `MASTER_KEY` i din password manager. Uden den skal alle forældre
indtaste deres kodeord igen.

```bash
fly secrets set --app fskintra-hosted \
  MASTER_KEY=... \
  INVITE_CODE=... \
  ADMIN_EMAIL=dig@example.dk \
  ALLOWED_SCHOOL_HOSTS=dinskole.m.skoleintra.dk \
  FSKINTRA_SENDER_EMAIL=skole@ditdomæne.dk \
  FSKINTRA_SMTP_HOST=smtp-relay.brevo.com \
  FSKINTRA_SMTP_USER=... \
  FSKINTRA_SMTP_PASSWORD=... \
  FSKINTRA_ANTHROPIC_API_KEY=...
```

Ret `PUBLIC_URL` i `fly.toml`, hvis du bruger eget domæne.

## 4. Deploy (præcis én maskine)

```bash
fly deploy --ha=false
fly scale count 1
```

Volumet hører til én maskine. To maskiner ville give to forskellige
databaser.

Sidefoden viser Fly-releasenummeret (fx `v14`, samme som `fly releases`).
Det tælles op af Fly ved hvert deploy - og ved `fly secrets set`, der også
laver en ny release - så ingen skal bumpe det. `entrypoint.sh` læser det fra
maskinens metadata ved opstart. Uden for Fly kan det sættes med
`APP_VERSION`.

Eget domæne:

```bash
fly certs add skole.ditdomæne.dk
```

## 5. Første test (spike)

Tilmeld dig selv først. Når du gemmer indstillingerne, logger tjenesten ind
på ForældreIntra fra Fly. Vises "Login OK: fandt …", virker login fra
datacentret. Kør med en eller to andre forældre i en uge, før koden deles.

## 6. GitHub

* **Settings → Environments → `production`:** begræns til branch `main`, og
  tilføj secret `FLY_API_TOKEN` fra
  `fly tokens create deploy --app fskintra-hosted --expiry 8760h`.
* **Beskyt `main`:** *Settings → Rules → Rulesets → New ruleset → Import a
  ruleset*, og vælg `.github/rulesets/main.json`. Rulesettet blokerer
  force push og sletning og kræver en PR med løste tråde. Derudover skal
  `test`, `docker` og `analyze` være grønne, og der må ikke være CodeQL-fund
  på high eller derover. Der kræves 0 godkendelser, fordi du ikke kan
  godkende dine egne PR'er, og ingen kan omgå reglerne.
* **Code security:** slå secret scanning, push protection, Dependabot
  alerts og private vulnerability reporting til.

## 7. Admin

```bash
fly proxy 9090:9090 --app fskintra-hosted
```

Åbn derefter <http://localhost:9090/admin>. Brug `localhost`, ikke
`127.0.0.1`, fordi Origin-tjekket kræver præcis `ADMIN_URL`. Login-linket
sendes til `ADMIN_EMAIL`.

## 8. Drift

| Opgave | Hvordan |
|---|---|
| Logs | `fly logs`. Der logges kun tenant-id, exit-kode og varighed. |
| AI-forbrug | `fly logs \| grep ai-cache`. `hit` er et svar fra den fælles cache, `miss` er et kald til Anthropic. Forældre i samme klasse bør give ét `miss` og resten `hit` pr. ændret ugeplan. Porten kan flyttes med `AI_PROXY_PORT` (standard 9191, kun 127.0.0.1). |
| Rotér `MASTER_KEY` | Sæt den nye som `MASTER_KEY` og den gamle som `MASTER_KEY_OLD`. Ved næste start genkrypteres alt. Fjern derefter `MASTER_KEY_OLD`. |
| Skift invitationskode | `fly secrets set INVITE_CODE=...`. Eksisterende brugere påvirkes ikke. |
| Opdatér fskintra | Dependabot laver en PR for submodulet. Alternativt `git -C vendor/fskintra fetch && git -C vendor/fskintra checkout <tag>` og commit. |
| Backup/gendannelse | `fly volumes snapshots list <vol-id>`, derefter `fly volumes create data --snapshot-id <id>`. |
| Opbevaring | `CACHE_RETENTION_DAYS` (30), `MARKER_RETENTION_DAYS` (90, min. 30), `INACTIVE_ACCOUNT_DAYS` (90, min. 30) og `UNFINISHED_SIGNUP_DAYS` (7). Ret `privatliv.html`, hvis du ændrer dem. Oprydningen kører i planlæggeren og skriver `Slettede …` i `fly logs`. Selve filerne ryddes og slettes af fskintra (`FSKINTRA_PRUNE_CACHE_DAYS`, `FSKINTRA_PRUNE_MARKERS_DAYS` og `--purge`); hvad det gemmer og hvor længe, står i `vendor/fskintra/README.md`. Markeringer af sendte mails slettes, når indholdet ikke har været at se på ForældreIntra i `MARKER_RETENTION_DAYS` dage - tidligst så mange dage efter, at oprydningen blev slået til, eller efter en pause. Sænk ikke værdien uden at læse README: en gammel tråd, der får et nyt svar efter grænsen, sendes igen i sin helhed. |
| Måling af hukommelse | `fly metrics` / Grafana. Peak under 200 MB gør det muligt at prøve 256 MB med swap. |

## 9. Verifikation efter deploy

```bash
curl -sI https://fskintra-hosted.fly.dev | grep -iE 'strict-transport|content-security|x-frame'
curl -s -m 5 http://fskintra-hosted.fly.dev:9090/ || echo "9090 er lukket udefra (godt)"
```

Kør desuden securityheaders.com og SSL Labs på domænet. Begge skal give A
eller bedre.

## 10. Flyt region (ARN → FRA, Fly region-konsolidering 2027)

Fly lukker Stockholm (`arn`). Appen bruger ikke Managed Postgres, så vi flytter
selv før 1. februar 2027. Kør det efter kl. 22 (uden for `RUN_HOURS`). Appen
er nede i ca. 10-15 minutter. Se også fly.io/region-consolidation.

Brug **ikke** `fly scale count 0` + `fly deploy`: med et ledigt `data`-volume i
begge regioner kan deploy vælge det gamle volume i `arn`. Opret i stedet
maskinen i `fra` eksplicit med `fly machine clone`.

```bash
APP=fskintra-hosted
fly version update
fly machine list -a $APP     # notér maskinens id → M_ARN
fly volumes list -a $APP     # notér ARN-volumets id → VOL_ARN

# 1. Stop maskinen (så SQLite ikke skrives under kopieringen)
fly machine stop M_ARN -a $APP

# 2. Snapshot som sikkerhedsnet. Vent til status er "created".
fly volumes snapshots create VOL_ARN -a $APP
fly volumes snapshots list VOL_ARN -a $APP

# 3. Kopiér volumet til Frankfurt
fly machine list -a $APP     # skal stadig være "stopped"
fly volumes fork VOL_ARN --region fra -a $APP          # → VOL_FRA
fly machine list -a $APP     # stadig "stopped"? Ellers: stop, slet VOL_FRA, gentag
#   Hvis fork på tværs af regioner afvises:
#   fly volumes create data --region fra --size 1 --snapshot-id <snap-id> --snapshot-retention 5 -a $APP

# 4. Ny maskine i fra med samme config og det nye volume
fly machine clone M_ARN --region fra --attach-volume VOL_FRA:/data -a $APP

# 5. Fjern ARN-maskinen (volumet bliver som backup)
fly machine destroy M_ARN -a $APP

# 6. Verificér
fly machine list -a $APP                    # 1 maskine, region fra
fly ssh console -a $APP -C "ls -la /data"   # app.db m.m. er der
curl -fsS https://fskintra-hosted.fly.dev/healthz
fly logs -a $APP
```

Merge derefter ændringen til `main` (`primary_region = "fra"`). Fremtidige
deploys opdaterer blot maskinen i `fra`.

**Rollback** (før ARN-volumet er slettet): `fly machine clone <M_FRA> --region arn
--attach-volume VOL_ARN:/data`, derefter `fly machine destroy <M_FRA>`. Det, der
er skrevet i FRA i mellemtiden, går tabt.

**Oprydning** når FRA har kørt fint i en uges tid:
`fly volumes destroy VOL_ARN -a $APP`.
