<!-- SPDX-License-Identifier: AGPL-3.0-only · Copyright (c) 2026 SBS BiM Consulting, Jordi Subirós -->
# guaitaMón

<p align="center">
<img src="https://img.shields.io/badge/versi%C3%B3-1.13N-C6FF00?style=for-the-badge&labelColor=0b0d07" alt="v1.13N">
<img src="https://img.shields.io/badge/llic%C3%A8ncia-AGPL--3.0--only-FF2ECC?style=for-the-badge&labelColor=0b0d07" alt="AGPL-3.0-only">
<img src="https://img.shields.io/badge/offline-sense%20CDN*-00E5FF?style=for-the-badge&labelColor=0b0d07" alt="offline">
</p>

<p align="center"><b>🇨🇦 <a href="#català">Català</a></b> · <b>🇬🇧 <a href="#english">English</a></b></p>

<p align="center"><b>▶ <a href="https://subi2.github.io/guaitaMon/">Obre la pàgina / Open the page: subi2.github.io/guaitaMon</a></b></p>

---

## Català

**guaitaMón** és la pàgina de presentació de la suite **Guaita Apps**: una declaració d'intencions, els principis de les eines, un catàleg i les dades de contacte. És un sol fitxer HTML, sense dependències externes i amb interfície en **català i anglès** (selector CA/EN a la capçalera).

### Fitxers

| Fitxer | Contingut |
|---|---|
| `index.html` | La pàgina de presentació (landing). És la que serveix GitHub Pages. |
| `LICENSE` | GNU Affero General Public License v3.0. |

### Catàleg d'eines

Al catàleg, les eines amb **repositori públic a GitHub** surten al capdamunt, amb la insígnia *Disponible*, un botó **Codi** (el repositori) i, si el repositori té `index.html`, un botó **Obre** (la pàgina publicada a `subi2.github.io/<repo>/`). Les eines que viuen a la carpeta `apps/` de [guaitaApps](https://github.com/subi2/guaitaApps) no tenen pàgina de presentació pròpia: **Obre** va directament a l'app i hi ha un botó **Ajuda** amb el seu manual. La resta d'eines surten a *Properament*, sense enllaços.

Ara mateix, disponibles (cada eina té el seu repositori a `subi2/<nom>` amb un `index.html` publicat): guaitaPDF, guaitaFitxers, guaitaRVThistorial, guaitaRVTconveRTE, guaitaRVTkeyboardShortcuts, guaitaLlenc, guaitaCaptura, guaitaQuery, guaitaFedera, guaitaIFCparser, guaitaSKP, guaitaBIMup, guaitaPreus, guaitaCO2, guaitaGBxml, guaitaCDE, guaitaLaTeX, guaitaHTMLeditor, guaitaMDeditor, guaitaCorpus, guaitaHoraris i guaitaCalc. Tres d'elles (guaitaQuery, guaitaFedera i guaitaHTMLeditor) carreguen recursos externs o encara no tenen repositori confirmat; ho indiquen amb una nota a la targeta.

Per fer disponible una eina, cal afegir-hi `repo` (i `url`, si té pàgina publicada) a la llista `EINES` del `<script>` d'`index.html`.

### Com s'usa

1. Obre la pàgina publicada a [subi2.github.io/guaitaMon](https://subi2.github.io/guaitaMon/), o `index.html` en local en un navegador modern. No cal instal·lació.
2. Per publicar-la, activa GitHub Pages sobre la branca `main` (carpeta arrel).

### Estadístiques de visites

La pàgina pública (`subi2.github.io`) carrega l'script de [GoatCounter](https://www.goatcounter.com) (`gc.zgo.at`) per comptar visites i clics a **Obre**, **Ajuda** i **Codi** (esdeveniments `obre/<eina>`, `ajuda/<eina>` i `codi/<eina>`). El comptador no usa galetes; la pàgina només desa l'idioma triat (`localStorage`). És l'única crida externa de la pàgina (l'asterisc de la insígnia *sense CDN*): en una còpia local, o en un altre domini, l'script no es carrega i no s'envia res. Només es mesuren visites, mai el contingut dels fitxers. Responsable: SBS BIM Consulting · guaitaapps@gmail.com.

### Llicència

GNU Affero General Public License v3.0 only (`AGPL-3.0-only`). Vegeu [`LICENSE`](LICENSE).

Guaita Apps es distribueix «tal com és», sense cap garantia. Les eines estan pensades desde la recerca i com a suport tècnic i educatiu; la verificació dels resultats i la responsabilitat derivada del seu ús recauen únicament sobre l'usuari final.

### Contacte

guaitaapps@gmail.com · © 2026 SBS BiM Consulting, Jordi Subirós

---

## English

**guaitaMón** is the presentation page of the **Guaita Apps** suite: a statement of intent, the principles behind the tools, a catalogue and contact details. It is a single HTML file with no external dependencies and a **Catalan and English** interface (CA/EN switch in the header).

### Files

| File | Content |
|---|---|
| `index.html` | The presentation page (landing). This is what GitHub Pages serves. |
| `LICENSE` | GNU Affero General Public License v3.0. |

### Tool catalogue

In the catalogue, tools with a **public GitHub repository** are listed first, with an *Available* badge, a **Code** button (the repository) and, if the repository has an `index.html`, an **Open** button (the page published at `subi2.github.io/<repo>/`). Tools living in the `apps/` folder of [guaitaApps](https://github.com/subi2/guaitaApps) have no presentation page of their own: **Open** goes straight to the app and a **Help** button opens its manual (in Catalan). The remaining tools are listed under *Coming soon*, without links.

Currently available (each tool has its own repository `subi2/<name>` with a published `index.html`): guaitaPDF, guaitaFitxers, guaitaRVThistorial, guaitaRVTconveRTE, guaitaRVTkeyboardShortcuts, guaitaLlenc, guaitaCaptura, guaitaQuery, guaitaFedera, guaitaIFCparser, guaitaSKP, guaitaBIMup, guaitaPreus, guaitaCO2, guaitaGBxml, guaitaCDE, guaitaLaTeX, guaitaHTMLeditor, guaitaMDeditor, guaitaCorpus, guaitaHoraris and guaitaCalc. Three of them (guaitaQuery, guaitaFedera and guaitaHTMLeditor) load external resources or have no confirmed repository yet, and say so with a note on the card.

To make a tool available, add `repo` (and `url`, if it has a published page) to the `EINES` list in the `<script>` of `index.html`.

### How to use

1. Open the published page at [subi2.github.io/guaitaMon](https://subi2.github.io/guaitaMon/), or `index.html` locally in a modern browser. No installation needed.
2. To publish it, enable GitHub Pages on the `main` branch (root folder).

### Visit statistics

The public page (`subi2.github.io`) loads the [GoatCounter](https://www.goatcounter.com) script (`gc.zgo.at`) to count visits and clicks on **Open**, **Help** and **Code** (events `obre/<tool>`, `ajuda/<tool>` and `codi/<tool>`). The counter uses no cookies; the page only stores the chosen language (`localStorage`). It is the page's only external request (the asterisk on the *sense CDN* badge): in a local copy, or on another domain, the script is not loaded and nothing is sent. Only visits are measured, never the content of files. Controller: SBS BIM Consulting · guaitaapps@gmail.com.

### License

GNU Affero General Public License v3.0 only (`AGPL-3.0-only`). See [`LICENSE`](LICENSE).

Guaita Apps is distributed "as is", without any warranty. The tools are designed from research and as technical and educational support; verification of the results and responsibility for their use rest solely with the end user.

### Contact

guaitaapps@gmail.com · © 2026 SBS BiM Consulting, Jordi Subirós
