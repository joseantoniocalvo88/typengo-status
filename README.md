# TypeNGo Status

Independent public status site: https://status.typengo.com/. TypeNGo CMS v1.0 launched on 2026-11-22; official CLI 0.1.1 was published on 2026-11-24. This repository monitors public HTTP availability only, never customer data or credentials.

## Current architecture

Cloudflare Worker performs four HTTP GET probes every 15 minutes; D1 records actual observations. GitHub Pages serves the static UI and RSS; Actions synchronizes history and provides fallback when direct samples age. The visitor browser checks the CMS health endpoint every 60 seconds while visible, separately from historical measurements. Missing intervals remain unknown.

The production Cloudflare deployment on 2026-11-24 enabled the Worker, D1 and 15-minute cron. Three consecutive direct observations at 20:45, 21:00 and 21:15 CET were recorded with four HTTP 200 results each; [verification run](https://github.com/joseantoniocalvo88/typengo-status/actions/runs/45472193899). [Fallback run](https://github.com/joseantoniocalvo88/typengo-status/actions/runs/45471378297) preserved the history. [Isolated notification test](https://github.com/joseantoniocalvo88/typengo-status/actions/runs/45459786945) reached the owner's inbox without collecting or deploying. This does not certify live incident alert delivery or continuous uptime. No new live acceptance was performed in the 2026-12-01 documentation review.

HTTP availability is not proof of database persistence, authenticated access, SDK functionality or AI inference. Consult [OPERATIONS.md](OPERATIONS.md) and [Cloudflare setup](cloudflare/README.md). Run `node --test tests.mjs cloudflare/worker.test.mjs` locally. Documentation: https://typengo.com/docs#status.
