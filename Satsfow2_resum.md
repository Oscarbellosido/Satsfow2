# SatsFlow — Resum tècnic

## Què és
PWA (Progressive Web App) de seguiment de Bitcoin en temps real. Una sola pàgina (`index.html`, ~5000 línies), sense framework, desplegada a GitHub Pages. Multiidioma (CA/ES/EN).

## URL de producció
`https://oscarbellosido.github.io/Satsfow2/`

Desplegament automàtic via `.github/workflows/deploy.yml` a cada push a `main`.

---

## Pestanyes (tabs)

| Tab | Icona | Contingut |
|-----|-------|-----------|
| `home` | 🏠 | Preu BTC (USD/EUR), gràfic de preus, Fear & Greed, conversió sats |
| `technical` | 📊 | Gràfics OHLC (candlestick), indicadors tècnics, gràfic tècnic automàtic |
| `market` | 🏪 | Termòmetre (Fear & Greed + dominància + cap. total), ETF Bitcoin (fluxos) |
| `mempool` | ⛓️ | Fees recomanades, mempool, blocs recents, halving countdown |
| `atm` | 🏧 | Mapa d'ATMs Bitcoin (Leaflet + OpenStreetMap) |
| `news` | 📰 | Notícies Bitcoin filtrades per IA |
| `alerts` | 🔔 | Alertes de preu personalitzades (via Service Worker) |
| `macroglobal` | 🌍 | Propers esdeveniments, dominància BTC històrica, mapa d'adopció, correlació BTC vs MSTR/SPY/GLD/WTI |
| `cycles` | 🔄 | Evidència del cicle: Cycle Score, corredor Power Law, Pi Cycle i comparador de cicles |
| `forecast` | 🔮 | **La predicció** (estat + nivells + rangs) i tota la seva evidència |
| `dca` | 📐 | Calculadora DCA (Dollar Cost Averaging) |

---

## Estat global (`S`)
Tot l'estat de l'app viu en l'objecte `S` (definit a la línia ~79):
- `S.price` — preu actual USD/EUR
- `S.etfData` — dades ETF (Worker o fallback)
- `S.currentTab` — pestanya activa
- `S.lang` — idioma (`ca`/`es`/`en`), guardat a `localStorage`
- `S.dark` — tema fosc/clar
- `S.alerts` — alertes de preu

### Les sèries de preus (no són duplicats)
Hi ha quatre sèries i es confonen fàcilment pel nom:

| Sèrie | Què és | Per a què |
|---|---|---|
| `S.history` | el període que tries al gràfic (24h…1A) | gràfic d'inici |
| `S.ohlc` | les mateixes espelmes amb noms OHLC | vista de veles |
| `S.ohlcTA` = `S.historyTA` | **90 veles diàries fixes** | tots els indicadors |
| `S.ohlcW` | veles setmanals | estructura de màxims i mínims |

`S.ohlcTA` i `S.historyTA` **són el mateix array**: abans es construïen dues
vegades des de les mateixes dades amb noms de camp diferents (`price`/`time`/`vol`
contra `ts`/`open`/`high`/`low`/`close`), i la cache de `localStorage` només
n'omplia un, de manera que en recarregar la pestanya Tècnic es quedava amb
l'esquelet encara que les dades ja hi fossin. Ara és una sola sèrie amb tots els
camps (clau de cache `sf-ohlc-ta2`).

`S.history` i `S.ohlc` segueixen separades a posta: el camp `date` porta una
etiqueta diferent a cadascuna (l'una depèn del període triat, l'altra sempre és
dia/mes) i és la que fan servir els eixos dels gràfics.

---

## Fonts de dades

### Preu BTC
1. Binance API (`api.binance.com`) — principal
2. CoinGecko (`api.coingecko.com`) — fallback
3. Kraken — fallback addicional

### ETF Bitcoin (fluxos)
1. **Cloudflare Worker propi** `satsfow-etf.oscarbellosido.workers.dev` — **font principal**
   - Fa scraping de `farside.co.uk/bitcoin-etf-flow-all-data/` des de l'edge de CF
   - Guarda a KV (cache 2 dies), s'actualitza cada dia a les **20:00 UTC** via cron
   - Endpoint de forçar actualització: `/fetch`
2. Fallback hardcoded (últimes dades conegudes: IBIT, FBTC, ARKB)

**Dies sense publicar:** farside no publica fins al tancament i el worker converteix
les cel·les buides en `0` (`last.total || 0`). La targeta detecta el cas amb una
heurística — dia amb *tots* els fons a zero — i mostra l'últim flux publicat amb un
"hoy sin publicar" en lloc d'un fals `+0M`. No s'ha canviat el worker perquè emeti
`null`: els clients amb la PWA cachejada fan `todayFlow.toFixed()` i petarien.

**Total acumulat:** és net de *tots* els ETF, inclosos els que no es llisten (GBTC i
les seves sortides), per això pot ser inferior a l'acumulat d'IBIT tot sol. La targeta
mostra una fila "Otros (incl. GBTC)" amb la diferència perquè la suma quadri a la vista.

**Fusió live + fallback:** quan el worker retorna dades en directe, es fusionen amb els ETFs del fallback per evitar que ETFs nous desapareguin si el worker encara no els coneix (`fetchETF`, ~línia 1290).

### Mempool / Mining
- `mempool.space/api` — fees, blocs, hashrate, dificultat

### Correlació d'actius (tab Macro)
- Yahoo Finance (`query1.finance.yahoo.com/v8/finance/chart/`) — MSTR, SPY, GLD, WTI (petroli)
- Stooq — fallback per a alguns actius

### Notícies
- Worker de notícies (`noticies` worker, directori `../Noticies/`) — filtra i tradueix notícies al català amb Claude AI
- Fallback: scraping RSS directe

### Dominància BTC
- CoinGecko (`/api/v3/global`)

---

## Cloudflare Workers

| Worker | URL | Funció |
|--------|-----|--------|
| `satsfow-etf` | `satsfow-etf.oscarbellosido.workers.dev` | Scraping ETF farside.co.uk, KV cache |
| `mecai` | `mecai.oscarbellosido.workers.dev` | Proxy CORS genèric (paràmetre `?url=`) |

### Worker ETF (`scripts/etf-worker.js`)
- Config: `scripts/wrangler-etf.toml`
- KV namespace: `ETF_DATA` (id: `f35636ac7c7348fe9d1c8edebe785e40`)
- Cron: `0 20 * * *` (20:00 UTC diari)
- Desplegar: `wrangler deploy --config scripts/wrangler-etf.toml`
- Forçar actualització: `curl https://satsfow-etf.oscarbellosido.workers.dev/fetch`

---

## Fitxers principals

```
index.html          — App SPA completa (~5000 línies, tot-en-un)
manifest.json       — Config PWA
sw.js               — Service Worker (cache offline + alertes push)
data/etf-flows.json — Fallback estàtic ETF
lib/                — Biblioteques: Leaflet, topojson-client, world-atlas i TensorFlow.js
                      (còpies exactes de npm, amb la versió al nom de la carpeta)
scripts/
  etf-worker.js     — Cloudflare Worker ETF (font principal de dades ETF)
  wrangler-etf.toml — Config wrangler per al Worker ETF
  scrape_etf.py     — Script Python legacy (substituït pel Worker)
.github/workflows/
  deploy.yml        — Deploy a GitHub Pages a cada push a main
  update-etf.yml    — GitHub Actions ETF (deprecated, substituït pel Worker CF)
```

---

## GitHub Actions
- `deploy.yml` — **Actiu.** Desplega a GitHub Pages a cada push a `main`.
- `update-etf.yml` — **Deprecated.** Substituït pel Worker CF. farside.co.uk bloqueja IPs de GitHub Actions (403 Cloudflare), per això no funcionava.

---

## PWA / Service Worker
- `sw.js` gestiona cache offline i notificacions push d'alertes de preu.
- **L'app shell va en stale-while-revalidate** (`shellFetch`): es serveix de caché a
  l'instant i es revalida en segon pla. Abans era network-first, i cada obertura
  esperava la descàrrega sencera de l'index.html (431 KB, ~123 KB amb gzip) abans de
  pintar res. Mesurat en local: resposta de 6 ms contra ~50 ms, i FCP de ~110 ms
  contra ~390 ms; en mòbil la diferència és més gran perquè s'estalvia la descàrrega.
- Quan la revalidació detecta un document diferent (ETag, o Last-Modified /
  Content-Length com a reserva), el SW fa `postMessage({type:'SHELL_UPDATED'})` i la
  pàgina ensenya el banner de nova versió (`showUpdateBanner`). És el que fa segur
  servir de caché: sense aquest avís l'usuari es podria quedar en una versió vella.
- **No hi ha metes de cache-busting**: els `no-cache/no-store`, `pragma` i `expires`
  es van treure perquè lluitaven contra el propi service worker.
- ⚠️ `CACHE_VERSION` a `sw.js` es puja a mà.
- De `lib/`, només Leaflet es desa en instal·lar l'app; el mapa del món i TensorFlow.js
  es desen la primera vegada que es fan servir, i després també van sense connexió.

---

## Codi i textos de fora
- **La pàgina no carrega codi d'altres webs**: fins al desembre del 2026 el mapa, el mapa
  del món i TensorFlow.js venien d'unpkg i jsDelivr. Ara són a `lib/`, i la
  `Content-Security-Policy` del començament d'`index.html` bloqueja qualsevol altre
  codi de fora. Si s'hi afegeix una biblioteca, ha d'anar a `lib/`.
- La política porta `'unsafe-eval'` perquè TensorFlow.js el necessita per carregar-se:
  sense, `ML.lastError` queda a `tf_load_fail`.
- **Tot text que arriba de fora es pinta amb `escHtml()`** (titulars, enllaços, noms de
  caixers d'OpenStreetMap, dades d'ETF), i dels titulars només se'n vol el text
  (`nomesText()`). Abans, un titular o un nom amb codi a dins s'executava a l'app.

---

## Càrrega de dades i render

### Què es carrega i quan (`TAB_DATA`, `ensureTabData`)
L'arrencada carrega **només les dades de la pestanya que l'usuari està veient**. La
resta es precarrega després, amb un sòl de 3 s, només si el navegador està ociós i
l'app visible — i gens si `navigator.connection` diu `saveData` o 2g. En canviar de
pestanya, `ensureTabData(tab,true)` demana el que falti i repinta quan arriba, així
que cap pantalla depèn de la precàrrega. `_fetchOnce()` evita peticions duplicades.

Abans es disparaven els fetchers de totes les pestanyes alhora: 41 peticions a 15
hosts. Ara, en fred, són 9 peticions a 6 hosts als primers 2 segons.

### Estat d'UI entre repintats (`_captureUI` / `_restoreUI`)
Les pestanyes es repinten amb `innerHTML` sencer, també cada 60 s pel refresc
automàtic. Això destruïa el que havia posat l'usuari: els `<details>` oberts es
tancaven sols i el que escrivies a la calculadora DCA es perdia. `renderTab` ara
captura abans i restaura després: estat dels desplegables (per `data-dk` si en tenen,
si no per ordre), valors dels camps i focus amb posició del cursor; el camp enfocat
en aquell moment no es toca. `renderCurrentTab()` conserva a més l'scroll, només en
el repintat de la pestanya que ja mires.

**Si afegeixes un `<details>` nou**, posa-li un `data-dk="alguna-clau"` perquè
sobrevisqui encara que canviï l'ordre de les targetes.
---

## Errors i diagnòstic

Tot error passa per **`logErr(context, error)`**: el desa a `ERRS` (els últims 60)
i a `S.fetchError[context]`, i el treu per consola. `errsRecents(minuts)` els
retorna ordenats del més nou al més vell.

**Ajustos → 🩺 Diagnóstico** (`renderDiagnostic()`, dins de la pestanya Alertes)
ensenya els fallos dels últims 30 minuts amb hora i context. Serveix per respondre
la pregunta "per què aquest panell surt buit": normalment és una API caiguda, no
un error de l'app. Exemple real: `api.blockchain.info` tornant `HTTP 503` deixa
sense dades direccions actives, volum on-chain, netflow i balenes alhora.

Abans hi havia **51 `catch {}` buits** i 47 `console.warn` escampats: una API
caiguda no deixava cap rastre visible. Els que queden buits ho són a posta (quota
de `localStorage`, intents per font dins d'una cursa, guardes de render).

## Peticions HTTP (`getJSON` / `getJSONFirst`)

```js
const j = await getJSON(url, {ms:8000, ctx:'hashrate'});      // null si falla
const k = await getJSONFirst([urlA, urlB], {ms:6000, ctx:'klines', silenci:true});
```

`getJSON` fa el `fetch` amb `AbortSignal.timeout`, comprova `r.ok` (si no, llança
`HTTP <codi>`), parseja el JSON i, si res falla, ho apunta amb `logErr` i torna
`null`. `getJSONFirst` prova diverses fonts alhora i es queda amb la primera bona.
`silenci:true` quan hi ha un fallback a continuació i la fallada no és notícia.

Abans el patró `fetch` + timeout + `r.ok` + `r.json()` estava escrit a mà a 41
llocs; ara en queden 24 (els que fan coses especials: `POST`, `text()`, proxies).
El cas més perniciós era `if(r.ok){…}` **sense `else`**: amb un 503 no passava res
de res i no se n'assabentava ningú.

## Tecnologies
- HTML5 + CSS3 + JavaScript pur (sense framework ni build step)
- Cloudflare Workers (edge functions) + KV storage
- Leaflet.js (mapes ATM), topojson-client + world-atlas (mapa del món) i TensorFlow.js (ML), tots a `lib/`
- GitHub Pages (hosting estàtic)

---

## Gràfic tècnic automàtic (`renderAutoTechnicalChart`)
Funció independent (~línia 2061) que genera un gràfic de veles SVG amb:
- **Suports** (verd) i **resistències** (vermell) detectats automàticament per swing points + clustering
- **Canals de tendència** alcista (blau) i baixista (taronja) per regressió lineal
- **Llegenda interpretativa** amb el suport/resistència més proper al preu actual i resum dels canals detectats
- Botó "Ampliar" per veure a pantalla completa (`expandAutoTech`)

S'usa **només al tab `technical`**. El tab `forecast` té una funció diferent,
`renderTechnicalOutlook()` ("Perspectiva Técnica a Corto Plazo").

Els seus nivells són també els que mostra la targeta "Soporte & Resistencia" del tab
`technical`: abans aquesta targeta els calculava com a min/max de 30 dies amb un ±2%
arbitrari i donava xifres diferents per al mateix nivell a la mateixa pantalla.

---

## ML adaptatiu (TensorFlow.js) — objecte `ML` (~línia 4098)
Xarxa petita (10→16→8→3, softmax) que aprèn quin bloc d'indicadors (Tècnic / On-chain / Macro)
ha predit millor el preu real, i ajusta els pesos del forecast al 40% (`ML.blend`).

- **Dades d'entrenament:** snapshots de `predictions` (IndexedDB) amb ≥7 dies d'antiguitat
  i amb `taTotal`/`onChainTotal`/`macroTotal`. Mínim 5 mostres.
- **Preu real a 7 dies:** `mlResolveReal()` — primer busca el snapshot d'aquella data a
  IndexedDB, i només com a fallback el `sf-pricelog` de localStorage.
- **Persistència:** model a `localstorage://sf-ml-model`, mètriques a `sf-ml-meta`.
- **Backend forçat a CPU** (`mlEnsureTF`): el model és minúscul i la CPU és ~6× més ràpida
  que WebGL aquí, a més d'evitar contextos WebGL trencats en WebViews/PWA.
- **`yieldEvery:'never'` al `fit()`** — crític: per defecte tfjs cedeix el control amb
  `requestAnimationFrame`, que no dispara mai amb la pàgina no visible i deixa
  l'entrenament penjat per sempre sense error. Hi ha també un timeout de 45s.
- **Diagnòstic:** `ML.lastError` (`tf_load_fail` | `train_timeout` | `insufficient`) i
  `ML.diag` ({total, aged, resolved}) es mostren al panell perquè es vegi la causa real.
- **UI:** la targeta és `renderMLCard()` amb `id="ml-card"`; `mlRender()` només substitueix
  aquesta targeta (re-renderitzar tota la pestanya feia un flaix i saltava l'scroll a dalt).
  Només quan canvien els pesos es re-renderitza tot, conservant la posició d'scroll.
- **Reentrenar:** cal `ML.model.dispose()` abans de crear-ne un de nou, o tfjs llança
  "Variable with name dense_Dense1/bias was already registered".
- **Influència variable (`mlEffectiveBlend`):** el ML no toca els pesos fins que la seva
  precisió supera el 50% per més d'un error estàndard (`MLC.minSamples`=20 mostres
  mínimes, escalat fins a `ML.blend`=40% quan l'avantatge arriba a `MLC.fullEdge`=10
  punts). Amb poques mostres el "54% de precisió" és soroll, i barrejar-lo al 40%
  contaminava el model base. `ML.blendUsed` és el % realment aplicat i es mostra al panell.

## Una sola predicció — el motor unificat

Fins al setembre del 2026 l'app donava **vuit veredictes** repartits per tres pestanyes
(senyal COMPRAR/VENDER de Técnico, Perspectiva a curt, Señal global, Cycle Score, Pi
Cycle, banda Rainbow, posició Power Law i pesos del ML) i **sis mapes de preus**, cap
dels quals sabia que els altres existien. Ara n'hi ha **una**, i la resta és evidència.

### Les tres capes
1. **Estat** — `calcStructure()` sobre espelmes **setmanals** (`S.ohlcW`, 300 setmanes
   de Binance amb cache de 6 h). Estructura de màxims i mínims: en hivern són
   decreixents; el canvi es confirma amb un **mínim creixent** més un **tancament
   setmanal** per sobre del màxim anterior. Retorna `regime` (bear / transition /
   topping / bull), l'escala de nivells a recuperar (cada màxim swing és un esglaó, els
   superats queden marcats i el més proper per sobre és el següent a vigilar) i les
   dades del cicle: sostre, terra, caiguda, recuperació i mesos des del sostre.
   *Mètode pres del vídeo de Pablo Gil "¿fin del criptoinvierno o falsa señal?"
   (20-09-2026); amb les dades d'aquell dia el reprodueix sol, inclòs el nivell de
   $82.850 que ell dibuixava a mà com "83.000".*
2. **Rangs** — `calcForecast()` segueix calculant els 4 horitzons bear/base/bull, però
   ara el **règim li ve de l'estructura** (abans en tenia un de propi fet amb preu vs
   SMA + Fear&Greed + dominància) i aplica un `structBias` al `netScore`:
   bull +0,05 · transition +0,02 · topping −0,03 · bear −0,05. Els valors de `regime`
   es mantenen dins del vocabulari del ML (bull/bear/trend_up/trend_down/lateral)
   perquè els snapshots antics segueixin comparables.
3. **Ancoratge de llarg termini** — `calcPowerLaw()` (veure més avall).

`renderPrediction()` pinta l'única predicció i `calcConfirmations()` la llista de
confirmacions que en fixa la confiança (estructura, mínim creixent, calendari del
cicle, valoració, tècnic, on-chain, macro i dominància; les que no tenen dades
s'exclouen del denominador en lloc de comptar com a fallades).

### Model de valoració (`calcPowerLaw`)
Únic model estructural. Substitueix el Rainbow Chart (era la **mateixa fórmula** amb
altres bandes) i el Stock-to-Flow (interpolava cap a un objectiu de cicle de $300.000
escrit a mà). Calibrat per regressió log-log sobre els extrems reals dels cicles, amb
exponents separats per a sostres (4,369, R² 0,988) i terres (5,660, R² 0,999): els
terres pugen més de pressa, així que el corredor s'estreny (x3,7 avui, x2,7 el 2031).
Els paràmetres antics (A=5,84, offset −17,01) donaven terra $14k i sostre $1,4M.

Aquests paràmetres encara vivien en un segon lloc: `OC.rainbow`, que puntuava com a
factor macro amb el nom "Rainbow Chart (valoración)". A banda de duplicar la mateixa
valoració que el Power Law, **la fórmula estava trencada**: a desembre de 2026
donava un valor just de **$803.150.272.711.730**, de manera que la banda sortia
sempre la 1 i el factor era un **+0,15 fix** que no mesurava res — i sortia escrit a
la pantalla, sota "⚡ SEÑALES EXTREMAS HOY". Fora. Amb les mateixes dades, el
`netScore` baixa 0,06 (el +0,15 fantasma × `wMacro` 0,4); els factors passen de 36 a 35.

### Projecció de preus (`projectaHoritzo`)
Una sola funció calcula els escenaris bear/base/bull, els percentatges i les
probabilitats de cada horitzó. **N'hi havia dues còpies divergides**:
`renderForecast` tenia la bona i `calcForecast` una de vella amb el cap del base a
`bullMult*0,9` (que queda per sota d'1 quan la volatilitat és baixa) i límits
±1% en lloc de ±3%. Les targetes de la pantalla ensenyaven un número i **el con
del gràfic i les prediccions desades al diari en feien servir un altre**: en una
prova de 15.840 combinacions divergien en el 52% dels casos, amb desviacions del
base de fins al 34% del preu, i l'escenari marcat com a més probable canviava en
el 21%. Com que el diari és el que alimenta el backtest, l'app s'estava corregint
contra números que mai havia ensenyat.

També s'han tret de `calcForecast` el model de volatilitat
(`volatilitatRealitzada` + `volsPerHoritzo`) i els 210 punts de puntuació macro i
on-chain (`factorsMacro(dom, fg)`, que només llegeix `OC`/`S` i torna la nota i
l'explicació de cada factor). La funció ha passat de 613 línies a 378.

### Pestanya Previsió
🔮 Predicción BTC (l'única predicció) → 🧭 Evidencia: qué dicen los indicadores →
🎯 Calidad del modelo (backtest + biaix + ML) → 📐 Evidencia técnica (velas diarias) →
📅 Rangos por horizonte → 🧩 Factores → 📖 Metodología → 📜 Historial.

### Les altres pestanyes
- **Técnico**: el banner ja no és un veredicte de mercat sinó "Balance de indicadores
  (diario)", amb `renderStateStrip()` a sota recordant l'estat únic.
- **Cicles**: encapçalada per la mateixa tira d'estat; Cycle Score, Power Law i Pi
  Cycle hi són com a evidència. La "Proyección ATH ciclo 2024" projectava $742.842 per
  a un cicle que ja havia fet sostre a $126.200: ara és un **marcador** que compara el
  que deia el model amb el que va passar (−83% d'error, 2,0x real contra 11,6x previst).

La pestanya Previsió és tota en castellà; **la de Cicles encara barreja català i
castellà**. Els textos narratius que genera `calcForecast` no passen per `t()`.

---

## Repositori
- GitHub: `https://github.com/Oscarbellosido/Satsfow2`
- Branca principal: `main`
- Worktrees Claude: `.claude/worktrees/` (branques temporals de Claude Code, es poden ignorar)
