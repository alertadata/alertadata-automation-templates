# Alertadata Automation Templates for n8n & Make

<!-- alertadata-conversion-start -->
> **Explore & Download Full Daily Data on Alertadata**
> - **Interactive live explorer:** [Search public tenders, grants & new companies in your browser](https://alertadata.com/explorer/?ref=github)
> - **Free updated samples:** [Download fresh CSV/JSON samples](https://alertadata.com/samples?ref=github)
> - **Full catalog (53 unique products):** [44 live APIs & 31 daily CSV/JSON packs](https://alertadata.com/catalog?ref=github) · [AI Agents & MCP](https://alertadata.com/agents?ref=github)
> - **Launch offer:** **50% off** with code `LAUNCH50` until 16 March 2027 on standard Gumroad full data packs (excludes Apify API plans and the $9.90 Spain & Portugal starter pack).
<!-- alertadata-conversion-end -->

Ready-to-import, free workflow templates for **n8n** and **Make** powered by [Alertadata](https://alertadata.com/?ref=n8n-templates) direct-from-source APIs on [Apify](https://apify.com/alertadata).

- **No community nodes required:** every n8n template uses standard built-in nodes (`Schedule Trigger`, `HTTP Request`, `Code`, `IF`, `Telegram`, `Google Sheets`, `Slack`), so it works on both **n8n Cloud** and **self-hosted n8n**.
- **No secrets inside the files:** you use your own Apify API token. **The first 10 records of every Apify run are free**, and every template includes a `maxTotalChargeUsd=1` safeguard.
- **Zero personal data:** official open data and public employer career pages only.
- **Launch offer (until 16 March 2027):** get **50% off** any daily dataset on [Gumroad](https://alertadata.gumroad.com/?ref=n8n-templates) with code **`LAUNCH50`**.

> [Leer instrucciones en español más abajo ↓](#español--plantillas-de-automatización-para-n8n-y-make)

---

## Included templates

| # | Use case | Alertadata Apify Actor | n8n template | Make blueprint |
|---|---|---|---|---|
| 1 | **Daily Public Tenders Alert (Telegram)** — monitors newly detected open public tenders by country & keyword | [`alertadata/public-tenders-contracts-api`](https://apify.com/alertadata/public-tenders-contracts-api) | [Download JSON](https://raw.githubusercontent.com/alertadata/alertadata-automation-templates/main/n8n/01-daily-public-tenders-alert-telegram.json) | [Download Blueprint](https://raw.githubusercontent.com/alertadata/alertadata-automation-templates/main/make/01-daily-public-tenders-alert-telegram.blueprint.json) |
| 2 | **Weekly Target Company Jobs (Google Sheets)** — tracks new job postings from target companies and upserts without duplicates | [`alertadata/ofertas-empleo-espana-ue`](https://apify.com/alertadata/ofertas-empleo-espana-ue) | [Download JSON](https://raw.githubusercontent.com/alertadata/alertadata-automation-templates/main/n8n/02-weekly-target-company-jobs-google-sheets.json) | [Download Blueprint](https://raw.githubusercontent.com/alertadata/alertadata-automation-templates/main/make/02-weekly-target-company-jobs-google-sheets.blueprint.json) |
| 3 | **Daily Building Permits Alert (Slack)** — watches new municipal building permits by city, work type & minimum value | [`alertadata/building-permits-planning-api`](https://apify.com/alertadata/building-permits-planning-api) | [Download JSON](https://raw.githubusercontent.com/alertadata/alertadata-automation-templates/main/n8n/03-daily-building-permits-alert-slack.json) | [Download Blueprint](https://raw.githubusercontent.com/alertadata/alertadata-automation-templates/main/make/03-daily-building-permits-alert-slack.blueprint.json) |

---

## Quick start: import in n8n (2 minutes)

1. Download the desired `.json` file from the `n8n/` folder.
2. In n8n, open **Workflows → Import from File** and select the downloaded JSON.
3. Open the **HTTP Request** node and create a **Header Auth** credential:
   - **Name:** `Authorization`
   - **Value:** `Bearer YOUR_APIFY_API_TOKEN` *(from Apify Console → Settings → API & Integrations)*
4. Edit the **Set** node to customize countries, keywords, target companies, cities, or minimum value.
5. Connect your destination node (**Telegram**, **Google Sheets**, or **Slack**) and replace the placeholder ID (`YOUR_TELEGRAM_CHAT_ID`, `YOUR_GOOGLE_SHEET_ID`, or `YOUR_SLACK_CHANNEL_ID`).
6. Click **Test workflow** once to verify output, then toggle **Active**.

---

## Quick start: import in Make (2 minutes)

1. Download the desired `.blueprint.json` file from the `make/` folder.
2. In Make, create a new Scenario, click **More (`...`)** in the bottom toolbar, and choose **Import Blueprint**.
3. Open module **1 (HTTP – Make a request)** and replace `YOUR_APIFY_API_TOKEN` in the `Authorization` header (and customize the JSON filters in the request body).
4. Connect your **Telegram**, **Google Sheets**, or **Slack** account in the final module(s) and replace the placeholder ID.
5. Set your desired schedule (e.g. daily at 08:00 or weekly on Mondays), click **Run once** to verify, and turn the scenario **ON**.

---

## Useful links

- **Catalog & free samples:** [alertadata.com/catalog](https://alertadata.com/catalog?ref=n8n-templates) · [alertadata.com/samples](https://alertadata.com/samples?ref=n8n-templates)
- **Prefer managed alerts without building workflows?** [Alertadata Custom Alerts](https://alertadata.com/custom-alerts?ref=n8n-templates)
- **AI agents & MCP server:** [alertadata.com/agents](https://alertadata.com/agents?ref=n8n-templates) (`https://alertadata.com/mcp`)
- **Daily dataset downloads on Gumroad (50% off with `LAUNCH50` until 16 March 2027):**
  - [All datasets on Gumroad (n8n)](https://alertadata.gumroad.com/?ref=n8n-templates) · [All datasets on Gumroad (Make)](https://alertadata.gumroad.com/?ref=make-templates)
  - [Spain Public Tenders & Awards](https://alertadata.gumroad.com/l/twkwmb?ref=n8n-templates) · [Europe Public Tenders & Awards](https://alertadata.gumroad.com/l/tdkha?ref=n8n-templates)
  - [European Union Job Postings](https://alertadata.gumroad.com/l/stpwb?ref=n8n-templates) · [Spain Job Postings](https://alertadata.gumroad.com/l/yrvaeu?ref=n8n-templates)
  - [US Building Permits](https://alertadata.gumroad.com/l/bmyfxc?ref=n8n-templates) · [Canada Building Permits](https://alertadata.gumroad.com/l/wrfec?ref=n8n-templates) · [Spain Building Permits & Certificates](https://alertadata.gumroad.com/l/bshdvb?ref=n8n-templates)
- **Support:** `soporte@alertadata.com`

---

## Español · Plantillas de automatización para n8n y Make

Plantillas gratuitas y listas para importar en **n8n** y **Make**, conectadas a las API de [Alertadata](https://alertadata.com/?ref=n8n-templates) en [Apify](https://apify.com/alertadata).

- **Sin nodos externos que instalar:** las plantillas de n8n usan únicamente nodos oficiales integrados, por lo que funcionan tanto en **n8n Cloud** como en instalaciones propias.
- **Sin claves guardadas en los ficheros:** usas tu propio token de Apify. **Los 10 primeros registros de cada ejecución son gratuitos** y todas las plantillas incluyen tope de gasto por ejecución (`maxTotalChargeUsd=1`).
- **Sin datos personales:** solo datos abiertos oficiales y portales públicos de empleo de empresas.
- **Oferta de lanzamiento (hasta el 16 de marzo de 2027):** **50 % de descuento** en cualquier conjunto de datos diario en [Gumroad](https://alertadata.gumroad.com/?ref=make-templates) con el código **`LAUNCH50`**.

### Cómo importar en n8n en 2 minutos

1. Descarga el fichero `.json` que quieras de la carpeta `n8n/`.
2. En n8n, ve a **Workflows → Import from File** y selecciona el archivo.
3. Abre el nodo **HTTP Request** y crea una credencial **Header Auth**:
   - **Name:** `Authorization`
   - **Value:** `Bearer TU_TOKEN_DE_APIFY` *(en Apify Console → Settings → API & Integrations)*
4. Edita el nodo **Set** para elegir países, palabras clave, empresas objetivo, ciudades o importe mínimo.
5. Conecta tu cuenta de **Telegram**, **Google Sheets** o **Slack** y sustituye el identificador de ejemplo (`YOUR_TELEGRAM_CHAT_ID`, `YOUR_GOOGLE_SHEET_ID` o `YOUR_SLACK_CHANNEL_ID`).
6. Pulsa **Test workflow** para comprobar la salida y activa el flujo.

### Cómo importar en Make en 2 minutos

1. Descarga el fichero `.blueprint.json` de la carpeta `make/`.
2. En Make, crea un escenario nuevo, pulsa el icono de menú (**`...`**) en la barra inferior y selecciona **Import Blueprint**.
3. Abre el módulo **1 (HTTP – Make a request)** y sustituye `YOUR_APIFY_API_TOKEN` en la cabecera `Authorization` (puedes ajustar también los filtros del cuerpo JSON).
4. Conecta tu cuenta de **Telegram**, **Google Sheets** o **Slack** en los módulos finales y sustituye el identificador de destino.
5. Configura la programación (diaria o semanal), pulsa **Run once** para verificar y activa el escenario.

### ¿Prefieres recibir los avisos hechos sin configurar nada?

Consulta nuestros [avisos a medida en Alertadata](https://alertadata.com/custom-alerts?ref=make-templates) o escríbenos a `soporte@alertadata.com`.
