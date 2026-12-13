# duka.tr guidelines

How every duka.tr repository, release and web page is set up and written. When a repository needs something
different, it says so in its own README or CONTRIBUTING and gives the reason.

Contents: [Principles](#1-principles) · [Languages](#2-languages) · [Names](#3-names) ·
[Repository setup](#4-repository-setup) · [README](#5-readme) · [Standard blocks](#6-standard-blocks) ·
[Releases](#7-releases-and-changelog) · [About screen](#8-about-screen-in-apps) · [Website](#9-website) ·
[Writing style](#10-writing-style) · [Commits](#11-commits) · [New product checklist](#12-new-product-checklist)

---

## 1. Principles

These three principles are written the same way everywhere: the organization profile, the home page and product
pages. Change them here first, then everywhere else.

| | English | Türkçe |
| --- | --- | --- |
| **1** | **Your data stays with you.** Our products work on your own devices. Your data leaves them only when you choose to use a feature that needs it, and it is encrypted on the way. | **Veriniz sizde kalır.** Ürünlerimiz kendi cihazlarınızda çalışır. Verileriniz yalnızca buna ihtiyaç duyan bir özelliği kullanmayı seçtiğinizde cihazınızdan çıkar ve şifreli olarak taşınır. |
| **2** | **No tracking.** We do not collect personal data, and we add no analytics or tracking tools. If a component from another company sends anything of its own, the privacy policy names it and says what it sends. | **İzleme yok.** Kişisel veri toplamayız; ürünlerimize analiz ya da izleme aracı eklemeyiz. Başka bir şirketin bileşeni kendi başına bir şey gönderiyorsa, gizlilik politikası o bileşeni ve ne gönderdiğini açıkça yazar. |
| **3** | **Transparency.** Each product's privacy policy lists every connection it makes and everything it keeps. Many of our products are open source, so you can check this yourself. | **Şeffaflık.** Her ürünün gizlilik politikası yaptığı her bağlantıyı ve sakladığı her şeyi listeler. Ürünlerimizin çoğu açık kaynaktır; bunu kendiniz de doğrulayabilirsiniz. |

What this means in practice:

- A product that needs a server (for example KeyWay shared vaults) says so plainly on its page, keeps the server
  optional where possible, encrypts the contents end to end, and lists in its privacy policy what the server stores.
- Never promise more than the product does. "No servers" is only written for a product that has none.
- Components from other companies (for example Google ML Kit) count as part of the product. If one sends data of its
  own, even only diagnostics, the privacy policy names the component, says what it sends and to whom, and never
  writes a plain "no analytics" for that product.
- "No ads" is not an organization-wide promise. A product page says it when it is true for that product.
- The website itself follows the same rules: no cookies, analytics, external fonts or third-party scripts.

## 2. Languages

| What | Language |
| --- | --- |
| Code, comments, commit messages, issues, repository documents | English |
| Everything a user sees: app text, website, privacy policies, terms | English **and** Turkish |
| README | `README.md` in English, plus `README.tr.md` in Turkish, in every repository, private ones included |
| CHANGELOG | English |
| GitHub release notes | English, followed by the Turkish version in a `<details>` block |
| Store listings | English and Turkish |

- English uses **American spelling**: license, color, localization, organization.
- Turkish addresses the reader as **siz** ("indirin", "açın").
- Product names take Turkish suffixes with an apostrophe, as usual: "Duo'yu açın", "KeyWay'in sunucusu".
- Both languages carry the same information in the same order. One is never a summary of the other.
- If a contributor only knows one language, the pull request is still welcome; the other language is added before
  merging.
- `README.md` and `README.tr.md` link to each other on their first line:
  `**English** · [Türkçe](README.tr.md)` and `[English](README.md) · **Türkçe**`.

## 3. Names

| What | Rule | Examples |
| --- | --- | --- |
| Product name | Its own spelling, always the same | ScanRead, KeyWay, Diff, Duo |
| Organization | Always lowercase with the dot | duka.tr (never "Duka") |
| Repository | Product name in lowercase, words joined with hyphens, no `duka` prefix | `scan-read`, `keyway`, `diff`, `duo` |
| Website path | Same as the repository name: `duka.tr/<repo>/` | `duka.tr/duo/`, `duka.tr/scan-read/` |
| Package and file identifiers | Lowercase | `tr.duka.scanread`, `keyway-server` |

For a web tool published with GitHub Pages the repository name is its address, so choose a name that will not need
to change. When a page moves anyway, its old address stays as a small page that redirects to the new one, because
released apps keep linking to it.

## 4. Repository setup

### GitHub settings

- **Description:** one or two sentences, at most about 160 characters, without repeating the product name:
  `<What it is> for <platform>: <main benefit>. <One privacy fact>.`
  Example: "Private text, JSON and XML diff that runs entirely in your browser. Nothing is uploaded, no cookies, no
  analytics." The bold first sentence of the README is the same text.
- **Website:** `https://duka.tr/<repo>/` with the trailing slash.
- **Topics:** `duka-tr`, at least one principle topic (`privacy`, `offline`, `no-tracking`, `end-to-end-encryption`,
  `self-hosted`), then platform, technology and subject topics. 6 to 12 in total, lowercase with hyphens.
- **Social preview:** `docs/images/social-preview.png`, 1280 × 640, also uploaded in Settings.
- **Features:** Issues on, Wiki off, Discussions only when they will be used.

### Files

| File | Where | Notes |
| --- | --- | --- |
| `README.md`, `README.tr.md` | every repository | See [README](#5-readme). |
| `LICENSE` | every repository | Apache License 2.0 for open source; the proprietary license otherwise. |
| `NOTICE` | open-source repositories | Copyright line, third-party components, and that the names and logos are not covered by the license. |
| `CHANGELOG.md` | every released product | See [Releases](#7-releases-and-changelog). |
| `.editorconfig` | every repository | UTF-8, LF, final newline, 4 spaces (2 for HTML, CSS, JS, JSON, YAML), keep trailing spaces in `.md`, CRLF for `.bat`/`.ps1`. |
| `.gitattributes` | every repository | `* text=auto eol=lf`, images and archives `binary`, Windows scripts `eol=crlf`. |
| `.github/workflows/ci.yml` | every code repository | `name: CI`: tests and lint on pull requests. Releases in `release.yml` (`name: Release`), GitHub Pages in `pages.yml` (`name: Pages`). |
| `docs/` | when needed | `ARCHITECTURE.md`, decisions in `docs/adr/NNNN-<title>.md`, formats and protocols in `docs/spec/`, images in `docs/images/`. |
| `CONTRIBUTING.md`, `SECURITY.md` | only if the repository needs its own | Otherwise the defaults in [duka-tr/.github](https://github.com/duka-tr/.github) apply. A repository's own `SECURITY.md` keeps the reporting section of the default one word for word. |

Issue and pull request templates come from `duka-tr/.github` and apply to every repository.

## 5. README

Sections have fixed names and a fixed order. A section that does not apply is left out; the others keep their order.
Sections marked * are required.

```markdown
**English** · [Türkçe](README.tr.md)

<p align="center">
  <img src="docs/images/logo.svg" alt="<Product> logo" width="96" height="96">
</p>

<h1 align="center"><Product></h1>

**<Same sentence as the GitHub description.>**

<Two or three sentences: what it does, where it runs, who it is for.>

**Download:** [<where>](<link>) · **Website:** [duka.tr/<repo>](https://duka.tr/<repo>/) · **Privacy:** [policy](https://duka.tr/<repo>/privacy/)

<p align="center"><img src="docs/images/screenshot-<subject>-en.png" width="720" alt="<what it shows>"></p>

## Features *
## Privacy *
## Install            (apps) / Usage (web tools)
## How it works
## Requirements
## Building           (from source, including how to run the tests)
## Project structure
## Documentation
## Localization
## Roadmap
## Support and contact *
## Contributing *     (open-source repositories)
## License *
```

- Logo 96 px. At most one badge, the CI status. No marketing badges.
- Feature list items: `- **Short name** — one sentence.` (em dash).
- Wrap Markdown at about 120 characters.
- Links inside the repository are relative; links to the organization files use the full address, because GitHub
  does not copy them into each repository.
- `README.tr.md` has the same sections in the same order, with Turkish headings: Özellikler, Gizlilik, Kurulum /
  Kullanım, Nasıl çalışır, Gereksinimler, Derleme, Proje yapısı, Belgeler, Yerelleştirme, Yol haritası, Destek ve
  iletişim, Katkıda bulunma, Lisans. Purely technical sections (Building, Project structure) may stay short and link
  to the English README.

## 6. Standard blocks

Copy these word for word and change only the `<...>` parts.

### Privacy

```markdown
## Privacy

<Product> runs entirely on your <device / computer / browser>. It does not collect or send <the user's data>,
personal data or analytics. No accounts, no ads, no tracking.

<Network use, listed one by one: "The internet is used only to download language files." or
"<Product> makes no network requests.">
See the [privacy policy](https://duka.tr/<repo>/privacy/).
```

A product with an optional server adds: "<Feature> is optional. Its contents are end-to-end encrypted, so the
server cannot read them. The privacy policy lists what the server keeps."

### Support and contact

```markdown
## Support and contact

- Report problems and ideas in [Issues](https://github.com/duka-tr/<repo>/issues).
- Contact: [support@duka.tr](mailto:support@duka.tr) · Website: [duka.tr](https://duka.tr)
```

In a private repository the first line is "Questions, problems and ideas: [support@duka.tr](mailto:support@duka.tr)."

### Contributing

```markdown
## Contributing

Pull requests are welcome, including translations. Please read the duka.tr
[contributing guide](https://github.com/duka-tr/.github/blob/main/CONTRIBUTING.md) first, and report security
problems privately as described in the [security policy](https://github.com/duka-tr/.github/blob/main/SECURITY.md).

Specific to this project:

- <at most five points>
```

### License

Open source:

```markdown
## License

Copyright 2026 duka.tr. <Product> is licensed under the [Apache License 2.0](LICENSE).
The <Product> name and logo are not covered by the license; see [NOTICE](NOTICE).
```

Not open source:

```markdown
## License

Copyright 2026 duka.tr. All rights reserved. <Product> is free to use under its
[terms of use](https://duka.tr/<repo>/terms/); its source code is not published. See [LICENSE](LICENSE).
Open-source components keep their own licenses, listed in the app under Settings → About.
```

## 7. Releases and changelog

### Versions and tags

- [Semantic Versioning](https://semver.org). Tags: `v<version>` for the product (`v1.0.1`), `<component>-v<version>`
  for a second component in the same repository (`server-v0.11.0`).
- Release title: `<Product> <version>`, or `<Product> <Component> <version>` ("KeyWay Server 0.11.0"). Always in
  English.
- Mark a release as pre-release only when its version has `-alpha`, `-beta` or `-rc`. A stable release is "Latest".

### Files

```
<repo>-<version>-<platform>-<architecture>.<extension>
SHA256SUMS.txt
```

All lowercase, one checksum file per release: `scan-read-0.1.3-android-arm64-v8a.apk`,
`duo-1.0.1-windows-x64.zip`, `keyway-server-0.12.0-linux-amd64.tar.gz`. Leave out the architecture when there is
only one build for the platform (`duo-1.0.1-android.apk`).

### CHANGELOG.md

[Keep a Changelog 1.1](https://keepachangelog.com/en/1.1.0/), in English:

```markdown
# Changelog

All notable changes to <Product> are documented here. GitHub release notes are copied from this file.

## Unreleased

## 1.0.1 — 2026-12-13

### Added
### Changed
### Fixed
### Security
### Removed
```

Only those five headings, ISO dates, em dash between version and date.

### Release notes

```markdown
<One sentence: what this release brings.>

**Which file?** <Who should download which file.>             ← when there is more than one file
**Compatibility:** <for example "Server: no update needed">   ← when components depend on each other

### Added
### Changed
### Fixed
### Security

### Install or update
<Short steps. Does it install over the previous version, are settings kept?>

Checksums are in `SHA256SUMS.txt`.

<details><summary>Türkçe</summary>

<The same notes in Turkish: Yenilikler / Değişenler / Düzeltmeler / Güvenlik / Kurulum ve güncelleme>
</details>
```

## 8. About screen in apps

Every app shows the same rows in the same order, read from one configuration file:

| Row | English | Türkçe | Value |
| --- | --- | --- | --- |
| Version | Version | Sürüm | `1.0.1` |
| Developer | Developer | Geliştirici | duka.tr → https://duka.tr |
| Support | Support | Destek | support@duka.tr |
| Privacy policy | Privacy policy | Gizlilik politikası | https://duka.tr/<repo>/privacy/ |
| Terms of use | Terms of use | Kullanım koşulları | https://duka.tr/<repo>/terms/ (if any) |
| Source code | Source code | Kaynak kodu | https://github.com/duka-tr/<repo> (if open source) |
| Licenses | Open-source licenses | Açık kaynak lisansları | list |

Web tools put the same links in their footer: `duka.tr · Privacy policy · Source code · support@duka.tr`.

## 9. Website

The site is [duka-tr.github.io](https://github.com/duka-tr/duka-tr.github.io): plain HTML and CSS, no build step.
Its README explains the technical side (languages, theme, running locally). This section covers what goes on it.

### Home page

1. **Hero:** what duka.tr is, in one sentence.
2. **Principles:** the three principles from [section 1](#1-principles), word for word.
3. **Products:** one list, not grouped. Each card has the icon, name, platforms, one sentence, a primary button
   (Details, or Open for a web tool) and a secondary button (GitHub for open source, otherwise the store).
   Newest product first.

Games are not on the home page or in the menu. `duka.tr/games/` stays reachable by its address.

### Product page: `duka.tr/<repo>/`

| Order | Section (EN / TR) | Content |
| --- | --- | --- |
| 1 | Hero | Icon, eyebrow, product name, one-sentence lead, buttons (download or store, Source code if open source), a screenshot |
| 2 | What it does / Neler yapar? | Four cards with a short title and one sentence. One card is always about privacy. |
| 3 | How to use it / Nasıl kullanılır? | Three steps, each starting with a verb. |
| 4 | Good to know / Bilmeniz gerekenler | Optional: limits and requirements, stated plainly. |
| 5 | Support / Destek | GitHub Issues (open source) and support@duka.tr. |

- **Eyebrow:** `<Platforms> · Free · Open source` (TR: `· Ücretsiz · Açık kaynak`). A product that is not open source
  leaves the last part out. A product that needs something extra, such as a server for a feature, says so in the
  What it does cards or in Good to know, not in the eyebrow.
- **Title:** `<Product> — <lead sentence>`, `data-title-tr` with the Turkish one.
- **Images:** `assets/img/<repo>/logo.svg`, `icon-512.png` (for `og:image` and `apple-touch-icon`), screenshots per
  language using `data-l`.
- Download buttons point to `https://github.com/duka-tr/<repo>/releases/latest`, which keeps working when the
  version changes.

### Privacy policy: `duka.tr/<repo>/privacy/`, terms: `duka.tr/<repo>/terms/`

Both languages on one page, Turkish first, with `#turkce` and `#english` anchors. Sections, numbered:

1. In short / Kısaca — the same text as the README Privacy section
2. Data we collect / Topladığımız veriler
3. Data stored on your device / Cihazınızda saklanan veriler
4. Network connections / Ağ bağlantıları — every connection, one by one
5. Third-party services / Üçüncü taraf hizmetler
6. Permissions / İzinler — if any
7. Ads and analytics / Reklam ve analiz — ours, and anything a third-party component sends of its own
8. Children / Çocuklar
9. Changes / Değişiklikler
10. Contact / İletişim — support@duka.tr

"Last updated: 13 December 2026" / "Son güncelleme: 13 Aralık 2026".

### Adding a product

The site README lists the steps. In short: the product page and privacy policy, the images, a card on the home
page, `sitemap.xml`, the product's name in `NOTICE`, and a line in the organization profile.

## 10. Writing style

English:

- Address the reader as "you" and duka.tr as "we". The product is "it" ("Duo sends…").
- Short sentences, one idea each. Facts instead of adjectives: "compares 10,000 lines in tens of milliseconds", not
  "blazing fast".
- No marketing words (revolutionary, seamless, powerful, AI-powered), no exclamation marks, no emoji.
- State limits openly: "On Android, Duo receives while the app is open."
- Headings in sentence case: "Support and contact".
- Dates in text: "13 December 2026". In changelogs: `2026-12-13`.

Türkçe:

- Kısa cümleler, etken çatı: "Uygulama ekranı yalnızca düğmeye dokunduğunuzda yakalar."
- Yerleşik terimler: gizlilik politikası, kullanım koşulları, sürüm, güncelleme, kaynak kodu, parola, uçtan uca
  şifreli, paylaşımlı kasa, destek. İngilizce terim yalnızca Türkçesi yerleşmemişse (APK, GitHub Issues).
- Başlıklar soru olabilir: "Neler yapar?", "Nasıl kullanılır?".
- Sayılar: "yaklaşık 225 MB"; tarih: "13 Aralık 2026".

## 11. Commits

- English, imperative, sentence case, no trailing period: "Add the Duo product page".
- One change per commit and per pull request. The body, when needed, says why.
- A repository may use its own convention (for example Conventional Commits in KeyWay) if its CONTRIBUTING says so.

## 12. New product checklist

1. Repository named by [section 3](#3-names); description, website, topics and settings by [section 4](#4-repository-setup).
2. `README.md` and `README.tr.md` by [section 5](#5-readme) and [section 6](#6-standard-blocks).
3. `LICENSE`, `NOTICE`, `CHANGELOG.md`, `.editorconfig`, `.gitattributes`, CI.
4. `docs/images/`: `logo.svg`, `social-preview.png`, screenshots in English and Turkish.
5. About screen by [section 8](#8-about-screen-in-apps).
6. Website: product page, privacy policy, images, home page card, `sitemap.xml`, `NOTICE`.
7. Organization profile: a line in `profile/README.md`.
8. First release by [section 7](#7-releases-and-changelog).
