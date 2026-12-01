# Monitor directo de TypeNGo en Cloudflare

- Worker `typengo-status-clock`, cron `*/15 * * * *` en UTC y binding D1 `STATUS_DB` a `typengo-status-history`.
- El Worker recoge las cuatro sondas HTTP de producción y registra la hora real de inicio y la hora programada. D1 conserva las muestras por día y admite una escritura por intervalo efectivo de 15 minutos. Los intervalos omitidos quedan sin datos.
- La primera ejecución que obtiene el histórico de GitHub Pages lo archiva en D1 con las horas originales. Se conserva la fuente estática de respaldo. La página combina los dos orígenes y, ante una coincidencia de intervalo, usa la muestra directa de Cloudflare.
- El Worker transmite `/status-history.json` por días con deduplicación en SQLite. El navegador pide los datos recientes tras la primera carga y el RSS conserva su URL en GitHub Pages. El navegador continúa con su comprobación HTTP individual cada 60 segundos para la pestaña visible. Las peticiones HTTP públicas del Worker son de lectura.
- GitHub Pages sigue sirviendo la aplicación estática. El cron de GitHub conserva su programación original y sincroniza las muestras de Cloudflare. Si el último dato de Cloudflare lleva 27 minutos sin actualizarse, el flujo puede tomar una muestra de respaldo cuando haya pasado un intervalo desde la última observación. Los dispatch manuales permiten una comprobación inmediata.
- Cloudflare registra aperturas y recuperaciones en los logs privados del Worker. GitHub Actions señala las nuevas aperturas al sincronizarlas. El flujo `notification-test` verifica la señal de Actions de forma aislada. Su entrega privada depende de la configuración de notificaciones del propietario de la cuenta.

## Implementación y pruebas

```sh
node --test tests.mjs cloudflare/worker.test.mjs
node cloudflare/bundle.mjs > worker-dashboard.mjs
node --check worker-dashboard.mjs
```

Cloudflare Workers Builds está vinculado a `joseantoniocalvo88/typengo-status` en `main`. Ejecuta las pruebas de arriba y despliega con `npx --yes wrangler@4 deploy --config cloudflare/wrangler.jsonc`. Las builds de preview están deshabilitadas.

El cron, las rutas y el binding D1 se aplican desde la configuración de Wrangler. En tres intentos de configuración manual, el panel mostró la próxima ejecución hasta recargar la página. Tras un cambio, comprueba la salida de Wrangler, la persistencia del cron en Cloudflare y las muestras reales en el histórico. El runtime del Worker no usa credenciales de GitHub.

## Verificación operativa

1. Ejecutar **Verify Cloudflare Status cron** en GitHub Actions con el inicio de la ventana UTC. Confirmar tres cron consecutivos con `recorded: true` en Observability. Comparar `scheduledAt` y `checkedAt`.
2. Consultar el JSON público y verificar que incluye las tres muestras con `source: "cloudflare"`, los cuatro resultados por muestra y las fechas anteriores a la migración.
3. Comprobar que el fallback de GitHub restaura el artefacto anterior y publica una instantánea funcional.
4. La prueba de notificaciones se dispara manualmente con `source=notification-test`. Falla a propósito y omite colector y despliegue. Confirmar por separado la recepción privada si está habilitada.

[Panel del Worker](https://dash.cloudflare.com/3807084ce9844c9a23f0d96f810484b5/workers/services/view/typengo-status-clock/production) · [Histórico directo](https://typengo-status-clock.joseantonio-calvo88.workers.dev/status-history.json) · [GitHub Actions](https://github.com/joseantoniocalvo88/typengo-status/actions)

## Evidencias de puesta en marcha — 24/11/2026

The production Cloudflare deployment on 2026-11-24 enabled the Worker, D1 and 15-minute cron. Three consecutive direct observations at 20:45, 21:00 and 21:15 CET were recorded with four HTTP 200 results each; [verification run](https://github.com/joseantoniocalvo88/typengo-status/actions/runs/45472193899). [Fallback run](https://github.com/joseantoniocalvo88/typengo-status/actions/runs/45471378297) preserved the history. [Isolated notification test](https://github.com/joseantoniocalvo88/typengo-status/actions/runs/45459786945) reached the owner's inbox without collecting or deploying. This does not certify live incident alert delivery or continuous uptime. No new live acceptance was performed in the 2026-12-01 documentation review.
