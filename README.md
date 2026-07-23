# XSpool documentation site — reactivation mirror

> ### 📖 Docs / Documentation : **https://benglut.github.io/xspool/**
> ### ▶️ Web installer / Installateur : **https://benglut.github.io/xspool/install/**
> Open the installer in **Chrome / Edge (desktop)**, plug your **ESP32** in via USB, choose **Stable** or **Beta**, and click to install.

### 🗺️ XSpool — where is what / où trouver quoi

| | Link / Lien | Repo |
|---|---|---|
| 📖 **Documentation** | https://benglut.github.io/xspool/ | **this repo / ce dépôt** — [`BenGlut/xspool`](https://github.com/BenGlut/xspool) |
| ▶️ **Web installer / Installateur** | https://benglut.github.io/xspool/install/ *(aussi / also : [standalone](https://benglut.github.io/xspool-bin/))* | [`BenGlut/xspool-bin`](https://github.com/BenGlut/xspool-bin) |

*This repo holds the **documentation site**; the firmware binaries + installer live in [`BenGlut/xspool-bin`](https://github.com/BenGlut/xspool-bin). / Ce dépôt contient le **site de documentation** ; les binaires firmware + l'installateur sont dans [`BenGlut/xspool-bin`](https://github.com/BenGlut/xspool-bin).*

*(English first — version française plus bas.)*

---

## 🇬🇧 English

This is a **fork of [`xperiments/xspool`](https://github.com/xperiments/xspool)**, the [Docusaurus](https://docusaurus.io/) documentation site for **XSpool** (an ESP32-based filament / spool tracker for 3D printers).

The official site `https://xspool.com` **is offline** and the project appears **abandoned upstream**. This fork **brings the docs back online** under GitHub Pages, with no dependency on `xspool.com`, and serves the repaired **Web installer** at `/install/`.

| | URL |
|---|---|
| Documentation | **https://benglut.github.io/xspool/** |
| Web installer (2 buttons: Stable / Beta) | **https://benglut.github.io/xspool/install/** |
| Installer source repo | [`BenGlut/xspool-bin`](https://github.com/BenGlut/xspool-bin) |

### What we changed vs. upstream

- **`docusaurus.config.ts`:** `url → https://benglut.github.io`, `baseUrl → /xspool/`, `organizationName → BenGlut` (GitHub **project pages** sub-path). Cookie scripts prefixed with `baseUrl` (Docusaurus does not auto-prepend it to `scripts[]`).
- **Removed `CNAME`** (`www.xspool.com`) so the dead domain is not hijacked.
- **Deploy workflow** now clones the repaired **[`BenGlut/xspool-bin`](https://github.com/BenGlut/xspool-bin)** into `build/install/`, so `/install/` serves the self-contained 2-button installer with no `xspool.com` dependency.
- **Not changed:** the documentation content itself. **This is a rescue mirror, not a development fork.**

### Local development

```bash
npm install
npm run build      # production build into ./build
npm run serve      # preview the build locally
```

### Deployment

Automated via **GitHub Actions** (`.github/workflows/deploy.yml`) → **GitHub Pages** on every push to `main` (or a `deploy_trigger` `repository_dispatch`). No manual `yarn deploy` needed. Pages **Source** must be set to **GitHub Actions**.

> **Web Serial** (the flashing API used by the installer) requires **Chrome or Edge on desktop** over **HTTPS** — not supported on Firefox, Safari, or mobile.

### Credits

Original project, firmware, docs and code: **Pedro Casaubon — [@xperiments](https://github.com/xperiments)** ([xperiments.in](http://www.xperiments.in)). Non-profit community preservation mirror, **not affiliated** with the original author and making no ownership claim. The author may request any change or removal by opening an *issue*.

---

## 🇫🇷 Français

Ce dépôt est une **copie (fork) de [`xperiments/xspool`](https://github.com/xperiments/xspool)**, le site de documentation [Docusaurus](https://docusaurus.io/) de **XSpool** (suivi de bobines / filaments pour imprimantes 3D, sur carte **ESP32**).

Le site officiel `https://xspool.com` **ne répond plus** (hors-ligne) et le **projet semble abandonné** côté source. Ce fork **remet la doc en ligne** sur GitHub Pages, sans dépendre de `xspool.com`, et sert l'**installateur Web** réparé sous `/install/`.

| | URL |
|---|---|
| Documentation | **https://benglut.github.io/xspool/** |
| Installateur Web (2 boutons : Stable / Beta) | **https://benglut.github.io/xspool/install/** |
| Dépôt source de l'installateur | [`BenGlut/xspool-bin`](https://github.com/BenGlut/xspool-bin) |

### Ce qu'on a modifié vs. l'upstream

- **`docusaurus.config.ts` :** `url → https://benglut.github.io`, `baseUrl → /xspool/`, `organizationName → BenGlut` (sous-chemin **GitHub project pages**). Scripts cookie préfixés par `baseUrl` (Docusaurus ne l'ajoute pas automatiquement dans `scripts[]`).
- **Suppression du `CNAME`** (`www.xspool.com`) pour ne pas détourner le domaine mort.
- **Workflow de déploiement** : clone désormais le dépôt réparé **[`BenGlut/xspool-bin`](https://github.com/BenGlut/xspool-bin)** dans `build/install/`, pour que `/install/` serve l'installateur autonome à 2 boutons sans dépendance à `xspool.com`.
- **Non modifié :** le contenu de la documentation. **C'est une remise en ligne, pas un fork de développement.**

### Développement local

```bash
npm install
npm run build      # build de production dans ./build
npm run serve      # prévisualiser le build en local
```

### Déploiement

Automatisé via **GitHub Actions** (`.github/workflows/deploy.yml`) → **GitHub Pages** à chaque push sur `main` (ou un `repository_dispatch` `deploy_trigger`). Aucun `yarn deploy` manuel nécessaire. La **Source** des Pages doit être réglée sur **GitHub Actions**.

> **Web Serial** (l'API de flash utilisée par l'installateur) nécessite **Chrome ou Edge sur ordinateur** en **HTTPS** — non supporté sur Firefox, Safari ou mobile.

### Crédits

Projet, firmware, doc et code d'origine : **Pedro Casaubon — [@xperiments](https://github.com/xperiments)** ([xperiments.in](http://www.xperiments.in)). Miroir communautaire de préservation, **sans affiliation** et sans revendication de propriété. L'auteur peut demander toute modification / retrait via une *issue*.
