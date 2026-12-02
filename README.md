# Fiori Library Management UI

SAPUI5 / SAP Fiori frontend project workspace (`com.zkc.library.mock`) configured with TypeScript and SAP Fiori Tools, designed as the UI companion to [`library-odata-service`](https://github.com/CoskunKaan1/library-odata-service).

> **Repository Status:** This repository currently contains the root SAPUI5 / TypeScript / UI5 CLI configuration (`package.json`, `tsconfig.json`, `ui5.yaml`, `ui5-local.yaml`) and OpenUI5 framework scripts (`core.js`, `test.js`, `tnt.js`). The `webapp/` application source directory (`index.html`, `manifest.json`, XML views, and TypeScript controllers) has not been committed yet, so `npm start` / `npm run build` require adding `webapp/` first.

## Tech Stack & Configuration

- **Framework**: SAPUI5 `1.120.0` (`sap.m`, `sap.ui.core`, `sap.ui.layout`, `sap.ui.table`, `sap.f`, `sap.ui.comp`, `sap.ui.generic.app`, `sap.ushell`, `sap.tnt`, `sap.suite.ui.microchart`, `sap.suite.ui.commons`, `sap.ui.export`)
- **Language**: TypeScript `5.x` (`ES2022` target, `@sapui5/types`, `@openui5/ts-types-esm`)
- **Tooling**: UI5 CLI `v4`, SAP Fiori Tools (`@sap/ux-ui5-tooling`, `fiori-tools-appreload`), `ui5-tooling-transpile`
- **Themes**: `sap_horizon`, `sap_bluecrystal`

## Project Structure

```text
fiori-library-management-ui/
├── package.json        # Scripts & SAPUI5/Fiori devDependencies
├── package-lock.json
├── tsconfig.json       # TypeScript config (rootDir: ./webapp)
├── ui5.yaml            # UI5 CLI server & transpile configuration
├── ui5-local.yaml      # Local SAPUI5 runtime configuration
├── core.js / test.js   # OpenUI5 core bootstrap files
└── tnt.js              # OpenUI5 sap.tnt library script
```

## Setup & Scripts

```bash
git clone https://github.com/CoskunKaan1/fiori-library-management-ui.git
cd fiori-library-management-ui
npm install
```

Available npm scripts (once `webapp/` is present):

| Script | Command | Description |
| :--- | :--- | :--- |
| `npm start` | `npm run build:ts && ui5 serve --open index.html` | Transpile TypeScript and start UI5 dev server |
| `npm run start-noflp` | `fiori run --open "index.html"` | Launch standalone without Fiori Launchpad |
| `npm run start-mock` | `fiori run --config ./ui5-mock.yaml --open "index.html"` | Launch with mock server configuration |
| `npm run build` | `ui5 build --clean-dest` | Build production bundle |

## Related Backend Repository

- [`library-odata-service`](https://github.com/CoskunKaan1/library-odata-service) — SAP Gateway OData service (`ZKC_LIBRARY_SRV`) and RFCs for Member, Book, and Loan CRUD operations.
