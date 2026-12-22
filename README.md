# Mer från utvecklaren (PC-CATALOG-01)

Remote catalog för Mr Ericsson-spel.

- Spec: `C:\dev\ALL GAMES\knowledge\installations\pc-catalog-01-more-from-developer.md`
- UI: [`UI-SPEC.md`](UI-SPEC.md)
- Data: [`games.json`](games.json)
- Ikonprocess: [`scripts/process_icons.py`](scripts/process_icons.py)

## In-app menyentré — logga (läxa)

När “Mer från utvecklaren” läggs in i en spelapp: **loggan måste vara stor och trimmad.**  
Det har misslyckats i de flesta appar (pytteliten mark i stor tom/blaffig ruta).

| Krav | Detalj |
|------|--------|
| Asset | Trimma padding från `assets/logo-white.png` (mörk UI) eller `logo-mr-ericsson.png` utan vit bakgrund (ljus UI) |
| Storlek i Compose | **~70–80 dp** höjd, `fillMaxWidth(0.85–0.90)`, `ContentScale.Fit` — **inte** 48–56 dp |
| Visuellt | Loggan dominerar raden; texten “Mer från utvecklaren” är sekundär |
| Bakgrund | Matcha appens övriga kort / `surfaceVariant` — ingen egen skrikig gradient |

Full agent-checklista: ALL GAMES `pc-catalog-01-more-from-developer.md` → **Menyentré + developer-logga**.

## Obligatoriskt i varje app-WebView (bakåt)

Header-knappen `#back-btn` anropar `window.AndroidCatalog.goBack()`.

**Utan** JS-bridge i `CatalogScreen` händer inget när man trycker bakåt inne i katalogen
(sidan är ofta första history-entry → `history.back()` hjälper inte). Systemets bakåtknapp
räcker **inte** ensam för header-knappen.

Varje app måste i WebView:

```kotlin
addJavascriptInterface(CatalogJsBridge { navigateBack() }, "AndroidCatalog")
```

Referens: Block Burst / Familjespelen `CatalogScreen.kt` (`CatalogJsBridge` + `BackHandler`).
Full fallbeskrivning: ALL GAMES `pc-catalog-01-more-from-developer.md` → sektion **Bakåt-fällan**.

## Sidor

| Fil | Innehåll |
|-----|----------|
| `index.html` | Katalog (Play / testning / utveckling) |
| `about.html` | Vem är Mr Ericsson? (tom, fylls senare) |
| `testers.html` | Lista appar testare ska ha installerade |

## Preview

```bash
npx --yes serve -l tcp://0.0.0.0:5173
```

Telefon (samma Wi‑Fi): `http://<pc-ip>:5173/`  
Hide: `?hide=com.mrericsson.numbermerge`

## Data

- `live` — produktion på Play  
- `testing` — under testning  
- `upcoming` — utvecklingsidéer (länk → hemsida)  
- `testers.installNow` — id:n som visas på testarsidan  
- `social.*` / `playDeveloperUrl` — fyll i när URL:er finns  

Hemsida: `https://www.mrericsson.com`
