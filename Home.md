# Diseasome SDK Wiki

The **Diseasome SDK** is a JavaScript library and web application for computing
polygenic risk scores (PRS) from publicly available 23andMe-format consumer genotype data from the
[Personal Genome Project (PGP)](https://my.pgp-hms.org/) and polygenic score models from the
[PGS Catalog](https://www.pgscatalog.org/), including model variants, effect alleles, and effect weights.

PGS model metadata are accessed through the
[PGS Catalog REST API](https://www.pgscatalog.org/rest/), with scoring files
containing variants, effect alleles, and effect weights available through the
[PGS Catalog download resources](https://www.pgscatalog.org/downloads/).

It runs in both the browser and Node.js.

**Live app:** https://lorenasandoval88.github.io/diseasome/

---

## Documentation

| Page | Contents |
|---|---|
| [Core Functions](Core-Functions) | One-page index of every public function |
| [PGP SDK](PGP-SDK) | Personal Genome Project participants and 23andMe genome files |
| [PGS Catalog SDK](PGS-Catalog-SDK) | Score metadata, traits, categories, scoring files |
| [PRS SDK](PRS-SDK) | `Match2` / `MatchOptimized` — the PRS math |
| [App Runtime API](App-Runtime-API) | `window.sdk` functions exposed by the web app |
| [PRS Workflow](PRS-Workflow) | End-to-end pipeline: load scores → load genomes → calculate |
| [Data Structures](Data-Structures) | Shapes of parsed genomes, scoring files, and PRS results |
| [Caching](Caching) | LocalForage namespaces and cache-clearing helpers |

---

## Entry points

```js
// Browser SDK (ESM)
const sdk = await import("https://lorenasandoval88.github.io/diseasome/dist/sdk.mjs");

// Node / Cloud Run SDK (no browser APIs)
const sdk = await import("https://lorenasandoval88.github.io/diseasome/dist/cloud_sdk.mjs");
```

The public entry point is [`sdk.js`](https://github.com/lorenasandoval88/diseasome/blob/main/sdk.js),
which groups exports into three namespaces plus two extras:

| Namespace | Source module | Purpose |
|---|---|---|
| `sdk.pgp` | `src/sdk/pgpSdk.js` | Participants and genome files |
| `sdk.pgs` | `src/sdk/pgsSdk.js` | PGS Catalog metadata and scoring files |
| `sdk.prs` | `src/sdk/prs.js` | PRS matching and scoring |
| `sdk.clustjs` | `src/sdk/clustSdk.js` | Hierarchical clustering / heatmaps |
| `sdk.localforage` | npm `localforage` | IndexedDB cache used by all modules |

---

## Repository layout

```
diseasome/
├── sdk.js              # public SDK entry point
├── index.html          # web interface
├── src/
│   ├── app/            # browser app (tabs, UI wiring, plotting, AI)
│   ├── sdk/            # SDK wrappers (PGP, PGS, PRS, clustering)
│   └── css/
├── data/               # example 23andMe genomes + PGS scoring files
└── dist/               # rollup build outputs (sdk.mjs, cloud_sdk.mjs)
```

## Build & run

```powershell
npm install
npm run build        # emits dist/sdk.mjs and dist/cloud_sdk.mjs
```

Open `index.html` with a static server (e.g. VS Code Live Server).
