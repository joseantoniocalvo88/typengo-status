# Independent TypeNGo Status operations

Authoritative deployed host: https://status.typengo.com/ on separate GitHub Pages repository joseantoniocalvo88/typengo-status. No CMS hosting dependency. The synchronized export is generated with node tooling/status/export.mjs /new/directory and includes its model, UI, collector, tests and workflow.

## Historical GitHub-only collection (before direct Cloudflare deployment)

On 2026-11-23, scheduled runs were observed but with large gaps (e.g. 02:54 UTC and 12:18 UTC); both collection and Pages deployment succeeded. GitHub's cron dispatcher, rather than the probes, was too infrequent for the stated 15-minute objective. The workflow now requests a schedule event every five minutes, restoring and validating the previous artifact on each attempt, then skipping new samples/deployments if the last sample is under 12 minutes old. The objective is about one historical sample per 15 minutes, NOT a guarantee: GitHub can still delay or drop schedule events, and missing intervals remain unknown. Independently, the status page now performs an HTTP GET of the production health endpoint in the visitor's browser on load and periodically while visible; this is a single CMS HTTP liveness observation, displayed separately without affecting historical samples, coverage, incidents or RSS. Frontend live checks need the public health endpoint's CORS header (already provided). Scheduled execution frequency and alert delivery should be reviewed periodically.

Four GET probes each run: /api/health, /, /login form HTML, /api/tigo public configuration. These do not test credential authentication, database content, storage persistence or model inference. API/database components remain unverified. No direct DB polling, no POST inference, no customer website scanning. At the configured regular interval this is 384 public GETs/day, plus manual/operator runs.

History is a v2 status-history.json artifact retained for 30 days, bounded at 12,000 samples. Download by artifact ID uses merge-multiple:true so the file is restored at the expected root. A missing/corrupt prior artifact fails the job instead of silently starting over. Target changes intentionally start separate history. Two consecutive failures open an incident; two recoveries resolve it; gaps over 45 minutes become unknown. RSS is feed.xml. A new confirmed incident fails the separate notification job after deployment to signal through GitHub Actions. At this historical stage actual private delivery depended on the owner's notification settings and had not been verified; see the later isolated test below.

Real run 43743562346 exposed a download-layout bug. Fixed at 461f9d01a6f668bc20937f43593c929bb008e7fd; successful run 43744617366 preserved the earlier sample and added the new one. No missing old sample was fabricated. Six model/probe tests cover migration, coverage, incidents/recovery/gaps, target changes and GET-only behavior.

Production launch accepted on 2026-11-22. Current HTTP target is https://typengo.com/api/health, set directly in .github/workflows/status.yml (not controlled by the former TYPENGO_HEALTH_URL repository variable). Monitoring remains limited to the four documented public GET probes; API/database/authentication/inference are not covered. The historical samples for staging do not count as production measurements.

## Recogida directa desde Cloudflare

El Worker `typengo-status-clock` realiza las cuatro sondas HTTP cada 15 minutos. D1 almacena la hora de las observaciones reales y el histórico original importado. GitHub Pages conserva el diseño y su copia estática. El cron de Actions sigue activo y puede recoger una muestra de respaldo cuando las observaciones de Cloudflare envejecen. Se mantiene la consulta HTTP independiente del navegador por cada minuto visible.

Ver [la configuración, pruebas y comprobaciones operativas](cloudflare/README.md). Las referencias a GitHub como único colector en las notas históricas de arriba reflejan el despliegue anterior a esta migración.

## Current operational evidence — documentation reconciliation 2026-12-01

The production Cloudflare deployment on 2026-11-24 enabled the Worker, D1 and 15-minute cron. Three consecutive direct observations at 20:45, 21:00 and 21:15 CET were recorded with four HTTP 200 results each; [verification run](https://github.com/joseantoniocalvo88/typengo-status/actions/runs/45472193899). [Fallback run](https://github.com/joseantoniocalvo88/typengo-status/actions/runs/45471378297) preserved the history. [Isolated notification test](https://github.com/joseantoniocalvo88/typengo-status/actions/runs/45459786945) reached the owner's inbox without collecting or deploying. This does not certify live incident alert delivery or continuous uptime. No new live acceptance was performed in the 2026-12-01 documentation review.
