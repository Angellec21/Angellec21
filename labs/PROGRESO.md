# Progreso de proyectos comerciales

Archivo de estado del plan diario de proyectos. Lo actualiza la tarea programada.

## Proyecto actual

**4. zapateria-catalogo-web** (HTML/CSS/JS) — día 5 de ~6 entregado el 2026-12-21. Último commit `797501b`. Bundle en `labs/entregas/zapateria-catalogo-web.bundle` con el día 5 (pendiente de publicar por el Mac; el push directo fue rechazado).

- Hecho: catálogo con 16 modelos de ejemplo (Calzados Piraí, Santa Cruz), filtros, búsqueda y orden con estado en la URL; panel de filtros plegable en celulares; ficha de producto con galería, elección de talla, relacionados y pedido por WhatsApp; carrito de varios pares con total en Bs; SEO local (JSON-LD de tienda, productos y migas, URL canónica, Open Graph, sitemap/robots, 404) y flujo de GitHub Pages; CI y README. 78 pruebas.
- Falta: CHANGELOG, versión 1.0.0 y notas de la release (día 6).
- Para activar GitHub Pages (una vez, Angel o el Mac): Settings → Pages → Source "GitHub Actions" y variable de Actions `PUBLICAR_PAGES=true` (o `gh api -X POST repos/Angellec21/zapateria-catalogo-web/pages -f build_type=workflow` y `gh api -X POST repos/Angellec21/zapateria-catalogo-web/actions/variables -f name=PUBLICAR_PAGES -f value=true`). Sin eso, el flujo se omite sin marcar error.
- Pendiente del Mac: los repos de farmacia-pos-api, boutique-inventario y licoreria-pos no tienen ninguna etiqueta de versión al 2026-12-16, así que sus releases v1.0.0 siguen sin crearse (las notas están en `labs/entregas/*.release.md`).

## Bitácora

- 2026-10-07: se creó este archivo. No se pudo avanzar en farmacia-pos-api porque la sesión no pudo adjuntar el repo (la herramienta `add_repo` no estaba disponible).

- 2026-10-07 (más tarde): se programó el día 1 de farmacia-pos-api (3 commits, 22 pruebas). Se entregó a Angel como .zip con historial para que cree el repo y lo publique desde su Mac.

- 2026-10-08: día 2 de farmacia-pos-api — servicio y endpoints de ventas, ticket térmico, resumen diario, README con arquitectura (3 commits, 39 pruebas). Push rechazado (repo fuera de las fuentes de la sesión); se entregó bundle + parches a Angel.

- 2026-10-09: sin avance. El repo farmacia-pos-api sigue en el día 1 (no se aplicó el bundle del día 2) y el push volvió a ser rechazado por el proxy (repo fuera de las fuentes autorizadas de la sesión). No se rehízo el trabajo para no duplicar ni chocar con el bundle del día 2 pendiente.

- 2026-10-10: sin avance, mismo bloqueo. `add_repo` no está disponible en la sesión y el proxy rechaza el push a farmacia-pos-api (no está en las fuentes autorizadas). El repo remoto sigue en `82fa9d2` (día 1). Solución: agregar los repos de proyectos a las fuentes de la tarea programada (o instalar la app de Claude con acceso a ellos) y aplicar el bundle del día 2.

- 2026-10-13: sin avance, mismo bloqueo (4.º día seguido). `add_repo` sigue sin estar disponible y el acceso a farmacia-pos-api es rechazado (la sesión solo autoriza Angellec21/angellec21). El repo remoto sigue en `82fa9d2` (día 1). Solución: en la configuración de la tarea programada, agregar los 12 repos de proyectos como fuentes (o habilitar `add_repo`) y aplicar el bundle del día 2.

- 2026-10-14: sin avance, mismo bloqueo (5.º día seguido). `add_repo` sigue sin aparecer en la sesión y el proxy rechaza el push a farmacia-pos-api (403: no está en las fuentes autorizadas; solo Angellec21/angellec21). El repo remoto sigue en `82fa9d2` (día 1). Solución: en la tarea programada (app de Claude → Tareas programadas → esta tarea → Fuentes/Repositorios) agregar farmacia-pos-api y los demás repos de proyectos, o instalar la app de Claude en GitHub con acceso a ellos.

- 2026-10-15: sin avance, mismo bloqueo (6.º día seguido). `add_repo` sigue sin estar disponible y el proxy rechaza el push a farmacia-pos-api con 403 ("not in this session's authorized repository set"). El repo remoto sigue en `82fa9d2` (día 1). Solución: en la tarea programada (app de Claude → Tareas programadas → esta tarea → Fuentes/Repositorios) agregar farmacia-pos-api y los otros 11 repos de proyectos.

- 2026-10-15 (día 2, rehecho con el nuevo flujo de bundles): el bundle del 2026-10-08 nunca llegó al repo, así que se rehízo el día 2 sobre `82fa9d2`. Commits: `e6a490f` feat: ventas todo-o-nada con FEFO y trazabilidad de lotes; `d004857` feat: ticket térmico de 58 mm y cierre de caja diario (incluye README con arquitectura). 37 pruebas pasando. Entregado en `labs/entregas/farmacia-pos-api.bundle`.

- 2026-10-16 (día 3): se continuó desde el bundle del día 2 (aún no publicado; origin/main es ancestro). Commits: `75c85d5` feat: proveedores y compras con ingreso de lotes y cuentas por pagar; `9af2fec` feat: endpoints de proveedores, compras y cuentas por pagar (README actualizado). 49 pruebas pasando. Bundle actualizado con días 2 y 3.

- 2026-10-18: la tarea "Preparar repos en Mac" estaba pausada desde el 15-oct (no encontraba el Mac). Angel la reactivó y la ejecutó a mano: días 2 y 3 publicados (`origin/main` = `9af2fec`).

- 2026-10-19 (día 4): `origin/main` ya tenía los días 1–3 (bundle anterior publicado). Commits: `a34c0f5` feat: autenticación JWT con usuarios y contraseñas cifradas; `402119b` feat: permisos por rol admin/cajero en ventas, productos y compras (README con tabla de permisos). 65 pruebas pasando. Bundle actualizado.

- 2026-10-20 (mejoras de perfil, a pedido de Angel): `115da62` ci: pruebas automáticas en GitHub Actions con Node 20, 22 y 24 + insignias en el README. Temas del repo en `labs/entregas/farmacia-pos-api.topics`. README de perfil: tabla de proyectos con estado e insignia de CI (los repos aún vacíos ya no tienen enlace). Nuevas reglas para las tareas: commits por etapa, CI desde el día 1, release v1.0.0 al terminar y repos creados solo cuando ya tienen contenido.

- 2026-10-20 (día 5): se continuó desde el bundle (origin/main = `402119b`, ancestro). Commits: `8b56fcb` feat: reportes del dueño (más vendidos, margen por producto, ventas por cajero); `907470d` feat: endpoints /reportes para el dueño, solo admin (README actualizado). 77 pruebas pasando. Bundle actualizado. README de perfil: descripción de farmacia-pos-api con reportes.

- 2026-10-21 (día 6, final): `origin/main` ya tenía los días 1–5 (`907470d`). Commits: `658bc8c` feat: persistencia en archivo JSON con guardado automático (escritura atómica, carga al iniciar); `3de7a9b` feat: datos de ejemplo de una farmacia de Santa Cruz (`npm run seed`); `158f9a7` docs: versión 1.0.0 con CHANGELOG y README final. 92 pruebas pasando. Se eligió archivo JSON en vez de SQLite porque `node:sqlite` no existe en Node 20 (incluido en el CI); SQLite/PostgreSQL queda en el roadmap. Notas de la release en `labs/entregas/farmacia-pos-api.release.md`. **farmacia-pos-api terminado (v1.0.0).** README de perfil: marcado como Terminado.

- 2026-10-22 (boutique-inventario, día 1): base sobre `911c841` (Initial commit ya publicado). Commits: `5526da5` feat: catálogo con variantes por talla y color y stock por sucursal; `f5cfe1b` feat: API REST con FastAPI para catálogo, variantes y stock (incluye CI); `3617638` docs: README con problema de negocio, arquitectura y uso de la API (LICENSE a nombre de Angel). 27 pruebas pasando. Entregado en `labs/entregas/boutique-inventario.bundle` + `.topics`.

- 2026-10-23 (boutique-inventario, día 2): `origin/main` ya tenía el día 1 (`3617638`, publicado por el Mac). Commits: `65f7617` feat: transferencias entre sucursales con envío, recepción y anulación; `16f049a` feat: endpoints de transferencias entre sucursales; `d288c52` docs: transferencias en el README con ciclo de vida y ejemplos. 43 pruebas pasando. Bundle actualizado. README de perfil: boutique-inventario ya con enlace e insignia de CI.

- 2026-10-26 (boutique-inventario, día 3): el Mac aún no había publicado el día 2 (`origin/main` = `3617638`, ancestro del bundle); se continuó desde el bundle. Commits: `6de1bb5` feat: ventas en caja con descuento de stock y anulaciones; `d4c5b15` feat: reportes de más vendidos, ventas por talla, cierre de caja y valor de inventario; `034848f` feat: endpoints de ventas y reportes del dueño (README actualizado). 68 pruebas pasando. Bundle actualizado con días 2 y 3.

- 2026-10-27 (boutique-inventario, día 4): `origin/main` ya tenía el día 3 (`034848f`, publicado por el Mac). Commits: `6454ace` feat: usuarios con contraseñas cifradas (PBKDF2) y tokens JWT; `aa98b15` feat: inicio de sesión y permisos por rol en toda la API (encargado limitado a su sucursal, costos/reportes/anulaciones solo admin); `6d79ad0` docs: roles y permisos, configuración de acceso y ejemplos con token. 107 pruebas pasando. Bundle actualizado. README de perfil: descripción con roles y 107 pruebas.

- 2026-10-28 (boutique-inventario, día 5): `origin/main` ya tenía el día 4 (`6d79ad0`, publicado por el Mac). Commits: `a56788e` feat: persistencia del inventario y usuarios en archivo JSON (escritura atómica, carga todo o nada); `b58d916` feat: la API guarda cada cambio y recupera los datos al reiniciar (`BOUTIQUE_DATOS`); `a95fcf6` feat: datos de ejemplo de una boutique de Santa Cruz (3 tiendas, 54 variantes, 2 semanas de ventas, usuarios demo). 133 pruebas pasando. Se eligió archivo JSON (igual que farmacia-pos-api); SQLite/PostgreSQL queda en el roadmap. Bundle actualizado. README de perfil: descripción con persistencia, datos de ejemplo y 133 pruebas.

- 2026-10-29 (boutique-inventario, día 6, final): `origin/main` ya tenía el día 5 (`a95fcf6`, publicado por el Mac). Commits: `44f4bf8` feat: respaldo descargable (`GET /respaldo`, solo admin) y `/salud` con versión y modo de guardado; `e28ebc8` docs: versión 1.0.0 con CHANGELOG y README final. 139 pruebas pasando. Notas de la release en `labs/entregas/boutique-inventario.release.md`. **boutique-inventario terminado (v1.0.0).** README de perfil: marcado como Terminado.

- 2026-10-30 (licoreria-pos, día 1): base sobre `bc976e9` (Initial commit ya publicado). Commits: `cbb4ab8` feat: catálogo y stock con venta por unidad y por caja (incluye CI y LICENSE a nombre de Angel); `9ef73f2` feat: turnos de caja con ventas, anulaciones y arqueo de cierre; `e7b4cbf` docs: README con el problema de negocio, arquitectura y uso. 28 pruebas pasando y build OK. Entregado en `labs/entregas/licoreria-pos.bundle` + `.topics`. README de perfil: licoreria-pos "En desarrollo" (enlace e insignia desde la próxima ejecución) y erp-pymes-api como "Próximamente".

- 2026-11-02 (licoreria-pos, día 2): `origin/main` ya tenía el día 1 (`e7b4cbf`, publicado por el Mac). Commits: `de9f460` feat: carrito de cobro con lector de código de barras y ticket de 58 mm; `ab6d338` feat: pantalla de cobro con apertura, ticket y cierre de turno; `187e8c2` docs: pantalla de cobro, ticket y cierre en el README. 48 pruebas pasando y build OK (probado en navegador, también a 390 px). Bundle actualizado. README de perfil: licoreria-pos ya con enlace e insignia de CI.

- 2026-11-03 (licoreria-pos, día 3): `origin/main` ya tenía el día 2 (`187e8c2`, publicado por el Mac). Commits: `781cac3` feat: reporte diario del dueño con margen por categoría y hora pico (día comercial en UTC−4 fijo, CSV para Excel); `df52f05` feat: pantalla "Reporte del día" con KPIs, hora pico y exportación a CSV; `3dcf258` docs: reporte del día en el README. 59 pruebas pasando y build OK (probado en navegador a 1200 y 390 px, sin errores de consola). Bundle actualizado. README de perfil: descripción con reporte del día y 59 pruebas.

- 2026-11-04 (licoreria-pos, día 4): `origin/main` ya tenía el día 3 (`3dcf258`, publicado por el Mac). Commits: `c02b926` feat: ingreso de mercadería con costo promedio ponderado, proveedor/factura, historial y pedido sugerido en cajas; `d880208` feat: pantalla "Ventas del turno" con anulación con motivo (hora registrada, motivo en el ticket) y copia del ticket; `ccbb86d` docs: README actualizado. 65 pruebas pasando y build OK (probado en navegador a 1200 y 390 px, sin errores de consola ni desborde horizontal). Bundle actualizado. README de perfil: descripción con ingreso de mercadería, anulaciones y 65 pruebas.

- 2026-11-05 (licoreria-pos, día 5): `origin/main` ya tenía el día 4 (`ccbb86d`, publicado por el Mac). Commits: `4077160` feat: guardado y restauración del estado (exportar/restaurar en Inventario y Caja, JSON con esquema versionado, guardado dañado se aparta en vez de borrarse); `a9c1c38` feat: guardado automático en localStorage, estado de guardado en el encabezado, panel "Datos y respaldo" (descargar respaldo, restaurar desde archivo, volver a datos de ejemplo) y sincronización entre pestañas; `e5eab08` docs: README actualizado. 73 pruebas pasando y build OK (probado en navegador: venta → recarga conserva el turno, respaldo/restauración, archivo inválido rechazado, guardado dañado apartado; 1200 y 390 px sin errores de consola ni desborde). Bundle actualizado. README de perfil: descripción con guardado y 73 pruebas.
- 2026-11-06 (licoreria-pos, día 6, final): `origin/main` ya tenía el día 5 (`e5eab08`, publicado por el Mac). Commits: `1dedaa7` feat: historial de ventas de ejemplo de una semana en Santa Cruz (dos turnos por día, más ventas viernes/sábado y de noche, compras al distribuidor cada mañana, anulaciones y arqueos con faltante; generado con las operaciones reales de la caja y determinista); `b7bd46f` feat: la app arranca con esos datos y el reporte abre en el último día con ventas si hoy no hubo ninguna; `f9af304` docs: versión 1.0.0 con CHANGELOG y README final. 84 pruebas pasando y build OK (probado en navegador a 1200 y 390 px, sin errores de consola ni desborde). Notas de la release en `labs/entregas/licoreria-pos.release.md`. **licoreria-pos terminado (v1.0.0).** README de perfil: marcado como Terminado.
- 2026-11-09 (zapateria-catalogo-web, día 1): base sobre `d625659` (Initial commit ya publicado). Commits: `43be56c` feat: catálogo base con productos de ejemplo y diseño responsive (incluye CI, LICENSE a nombre de Angel); `37211e9` feat: filtros por categoría, talla y género con búsqueda y orden (estado en la URL); `37e482c` docs: README con el problema de negocio, arquitectura y uso. 25 pruebas pasando y HTML válido con reglas de accesibilidad (probado en navegador a 1200 y 390 px, sin errores de consola ni desborde). Entregado en `labs/entregas/zapateria-catalogo-web.bundle` + `.topics`. Aviso: el día 6 de licoreria-pos (`f9af304`) todavía no fue publicado por el Mac. README de perfil: zapateria-catalogo-web "En desarrollo" (enlace e insignia desde la próxima ejecución) y ferreteria-stock como "Próximamente".
- 2026-12-15 (zapateria-catalogo-web, día 2): sin entregas registradas entre el 2026-11-09 y hoy. `origin/main` ya tenía el día 1 (`37e482c`) y licoreria-pos ya está publicado en `f9af304`. Commits: `6168050` feat: mensajes de pedido y consulta por WhatsApp; `2eec7e1` feat: ficha de producto con elección de talla y pedido por WhatsApp; `7ce3b4b` docs: README actualizado. 39 pruebas pasando y HTML válido (probado en navegador a 1200 y 390 px, sin errores de consola ni desborde). Bundle actualizado. README de perfil: zapateria-catalogo-web ya con enlace e insignia de CI.
- 2026-12-16 (zapateria-catalogo-web, día 3): el Mac aún no había publicado el día 2 (`origin/main` = `37e482c`, ancestro del bundle); se continuó desde el bundle. Commits: `f9224cc` feat: carrito de varios pares con control de stock y total en Bs; `86d11cb` feat: página del carrito con entrega y pedido por WhatsApp (guardado en el navegador, sincronizado entre pestañas); `1673ea1` docs: README actualizado. 50 pruebas pasando y HTML válido (probado en navegador a 1200, 390 y 320 px, sin errores de consola ni desborde). Bundle actualizado con días 2 y 3. README de perfil: descripción con carrito y 50 pruebas.
- 2026-12-18 (zapateria-catalogo-web, día 4): el Mac aún no había publicado los días 2 y 3 (`origin/main` = `37e482c`, ancestro del bundle); se continuó desde el bundle. Commits: `780edcd` feat: galería de fotos por modelo (vistas lateral, desde arriba y de la suela; campo opcional `galeria`; miniaturas con flechas del teclado); `1cbc578` feat: panel de filtros plegable en celulares (contador de filtros activos, "Ver N modelos", Escape devuelve el foco; sin JS o en escritorio siempre visibles); `45c5c47` docs: README actualizado. 56 pruebas pasando y HTML válido (probado en navegador a 1200 y 390 px y sin JavaScript, sin errores de consola ni desborde). Bundle actualizado con días 2, 3 y 4. README de perfil: descripción con galería, filtros plegables y 56 pruebas.
- 2026-12-21 (zapateria-catalogo-web, día 5): `origin/main` ya tenía los días 2–4 (`45c5c47`, publicados por el Mac). Commits: `64290a3` feat: datos estructurados para Google (ShoeStore con dirección, ubicación y horario; Product con precio en BOB y disponibilidad; migas; URL canónica sin talla; noindex en fichas inexistentes; imagen 1200x630 para compartir); `017bb15` feat: preparación para GitHub Pages (flujo pages.yml que se omite hasta activarse con `PUBLICAR_PAGES`, sitemap.xml y robots.txt generados con `npm run seo`, Open Graph, 404 propia, carrito con noindex); `797501b` docs: README actualizado. 78 pruebas pasando y HTML válido (probado en navegador servido bajo `/zapateria-catalogo-web/` como en Pages, a 1200 y 390 px, sin errores de consola ni desborde). Push directo rechazado (repo fuera de las fuentes de la sesión): entregado por bundle. README de perfil: descripción con SEO, Pages y 78 pruebas.

## Lista de proyectos

| # | Proyecto | Estado |
|---|----------|--------|
| 1 | farmacia-pos-api | Terminado |
| 2 | boutique-inventario | Terminado |
| 3 | licoreria-pos | Terminado |
| 4 | zapateria-catalogo-web | En desarrollo |
| 5 | erp-pymes-api | Pendiente |
| 6 | ferreteria-stock | Pendiente |
| 7 | restaurante-comandas | Pendiente |
| 8 | distribuidora-catalogo-web | Pendiente |
| 9 | rrhh-planillas-api | Pendiente |
| 10 | crm-ventas-api | Pendiente |
| 11 | dashboard-gerencial-react | Pendiente |
| 12 | minimarket-pos-web | Pendiente |

## Proyectos terminados

- [farmacia-pos-api](https://github.com/Angellec21/farmacia-pos-api) — v1.0.0 (2026-10-21), 92 pruebas, último commit `158f9a7`. Release pendiente de crear por el Mac con `labs/entregas/farmacia-pos-api.release.md`.
- [boutique-inventario](https://github.com/Angellec21/boutique-inventario) — v1.0.0 (2026-10-29), 139 pruebas, último commit `e28ebc8`. Release pendiente de crear por el Mac con `labs/entregas/boutique-inventario.release.md`.
- [licoreria-pos](https://github.com/Angellec21/licoreria-pos) — v1.0.0 (2026-11-06), 84 pruebas, último commit `f9af304`. Release pendiente de crear por el Mac con `labs/entregas/licoreria-pos.release.md`.
