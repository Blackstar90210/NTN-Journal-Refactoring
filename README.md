# NTN Journal

**[🇮🇹 Italiano](#italiano)** · **[🇬🇧 English](#english)** · [Issues](../../issues)

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="promo/copertina-scuro.png">
    <img src="promo/copertina-chiaro.png" width="100%" alt="NTN Journal: prima pagina e recensione su telefono">
  </picture>
</p>

<a name="italiano"></a>

# 🇮🇹 Italiano

**Un tema WordPress per chi scrive di videogiochi, in stile Nothing OS.** Nero, bianco e rosso, matrice di punti, linee da 1 pixel, angoli vivi, tema chiaro e scuro. Un plugin lo accompagna e gestisce giochi, recensioni e SEO.

**Versione 4.36.1** · WordPress 6.0+ · PHP 8.0+ · Licenza GPL-2.0-or-later

> Il progetto **non è affiliato** a Nothing, IGDB, Twitch, Google o Groq.

**Vai a:** [Anteprima](#it-anteprima) · [Cosa fa](#it-funzioni) · [Cosa serve](#it-serve) · [Installazione](#it-installazione) · [Segnalazioni](#it-segnalazioni) · [Per chi programma](#it-codice) · [Sostieni](#it-sostieni) · [Licenza](#it-licenza)

<a name="it-anteprima"></a>

## Anteprima

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="promo/home-scuro.png">
    <img src="promo/home-chiaro.png" width="32%" alt="Prima pagina con articolo di apertura e recensioni">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="promo/articolo-scuro.png">
    <img src="promo/articolo-chiaro.png" width="32%" alt="Articolo con indice automatico">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="promo/recensione-scuro.png">
    <img src="promo/recensione-chiaro.png" width="32%" alt="Recensione con voto, pro, contro e verdetto">
  </picture>
</p>

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="promo/gioco-scuro.png">
    <img src="promo/gioco-chiaro.png" width="32%" alt="Pagina dedicata a un gioco">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="promo/catalogo-scuro.png">
    <img src="promo/catalogo-chiaro.png" width="32%" alt="Catalogo dei giochi e prossime uscite">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="promo/piattaforme-scuro.png">
    <img src="promo/piattaforme-chiaro.png" width="32%" alt="Hub delle console">
  </picture>
</p>

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="promo/studi-scuro.png">
    <img src="promo/studi-chiaro.png" width="32%" alt="Indice degli studi italiani">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="promo/ricerca-scuro.png">
    <img src="promo/ricerca-chiaro.png" width="32%" alt="Ricerca istantanea e menu">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="promo/pannello-scuro.png">
    <img src="promo/pannello-chiaro.png" width="32%" alt="Pannello di gestione e pagina Redazione">
  </picture>
</p>

Tocca un'immagine per ingrandirla. Le schermate vengono dal tema vero, installato su un sito di prova. Giochi, studi, firme, articoli e immagini sono inventati.

<a name="it-funzioni"></a>

## Cosa fa

- **Home** a blocchi: aperture, ultime notizie, recensioni, editoriali, prossime uscite, Twitch e YouTube.
- **Articoli** con indice, sottotitoli numerati, "Consigliati", "Leggi anche", condivisione senza tracciamenti.
- **Recensioni** con voto a cinque LED, pro, contro, verdetto e scheda del gioco, anche con più giochi.
- **Giochi** con pagina dedicata, catalogo con filtri, ricerca istantanea e dati, copertine e trailer da IGDB.
- **Hub** per console, mobile, PC, studi di sviluppo e statistiche, più la pagina Redazione.
- **Comunicati stampa** con sala stampa e schede dedicate.
- **SEO**: dati strutturati Schema.org, Open Graph, sitemap anche per Google News, redirect 301 e 302.
- **Gestione**: pannello NTN Journal in bacheca, barra Breaking News, backup e ripristino.
- **Prestazioni e accessibilità**: caratteri serviti dal sito, script differiti, immagini ridotte al caricamento, navigazione da tastiera.

<a name="it-serve"></a>

## Cosa serve

- WordPress 6.0 o superiore (provato fino alla 7.x) e PHP 8.0 o superiore (provato fino alla 8.5).
- Facoltativi: le tue chiavi **Twitch** per i dati IGDB, **Google Gemini** o **Groq** per i riassunti nell'editor, il plugin **The SEO Framework** 5.x.
- L'interfaccia del tema e del pannello è **in italiano**.

<a name="it-installazione"></a>

## Installazione

1. Scarica il codice con **Code → Download ZIP** e scompattalo.
2. Copia `ntn-journal-core` in `wp-content/plugins/`.
3. Copia `ntn-journal` e `ntn-journal-reloaded` in `wp-content/themes/`.
4. Attiva il plugin **NTN Journal Core**, poi il tema **NTN Journal Reloaded**.

Per aggiornare segui lo stesso ordine: plugin, tema parent, tema child. Lo ZIP scaricato da GitHub non si carica così com'è dalla bacheca di WordPress.

Cancellando il plugin restano impostazioni, chiavi e redirect. Per toglierli aggiungi `define( 'NTN_CORE_REMOVE_ALL_DATA', true );` a `wp-config.php` prima di cancellarlo. Articoli, giochi, tag e categorie non vengono mai cancellati.

<a name="it-segnalazioni"></a>

## Segnalazioni

Apri una segnalazione nella scheda [Issues](../../issues), in italiano o in inglese: versione di NTN Journal, di WordPress e di PHP, cosa hai fatto e cosa è successo. **La pagina è pubblica**: non scrivere password o chiavi API e controlla le schermate prima di allegarle.

<a name="it-codice"></a>

## Per chi programma

Tre pezzi che hanno sempre lo stesso numero di versione. Il tema mostra, il plugin gestisce i dati.

| Pezzo | Cartella | Ruolo |
|---|---|---|
| Plugin `ntn-journal-core` | `NTN_Journal_Core_Plugin/ntn-journal-core/` | Dati e logica: giochi, recensioni, IGDB, SEO, redirect, backup |
| Tema parent `ntn-journal` | `NTN_Journal_Theme_Reloaded/ntn-journal/` | Pagine, stile e script del sito |
| Tema child `ntn-journal-reloaded` | `NTN_Journal_Theme_Reloaded/ntn-journal-reloaded/` | Spazio per le tue personalizzazioni |

I commenti nel codice sono in italiano. La cartella `promo/` contiene le immagini di questa pagina.

<a name="it-sostieni"></a>

## Sostieni il progetto

NTN Journal è gratuito. Se ti piace, puoi offrirmi un caffè. La donazione è facoltativa e non sblocca funzioni in più.

<a href="https://paypal.me/LucaMaiolini"><img src="https://img.shields.io/badge/Dona_con-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Dona con PayPal" height="36"></a> <a href="https://ko-fi.com/blackstar90210"><img src="https://img.shields.io/badge/Sostienimi_su-Ko--fi-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white" alt="Sostienimi su Ko-fi" height="36"></a>

<a name="it-licenza"></a>

## Licenza

Copyright (C) 2026 Luca Maiolini. **GPL 2.0 o successiva** ([testo](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html)).

---

<a name="english"></a>

# 🇬🇧 English

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="promo/en/copertina-scuro.png">
    <img src="promo/en/copertina-chiaro.png" width="100%" alt="NTN Journal: front page and review on a phone">
  </picture>
</p>

**A WordPress theme for people who write about video games, in Nothing OS style.** Black, white and red, dot matrix, 1 px lines, sharp corners, light and dark mode. A companion plugin handles games, reviews and SEO.

**Version 4.36.1** · WordPress 6.0+ · PHP 8.0+ · GPL-2.0-or-later

> This project is **not affiliated** with Nothing, IGDB, Twitch, Google or Groq.

**Jump to:** [Preview](#en-preview) · [Features](#en-features) · [Requirements](#en-requirements) · [Installation](#en-installation) · [Feedback](#en-feedback) · [For developers](#en-code) · [Support](#en-support) · [License](#en-license)

<a name="en-preview"></a>

## Preview

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="promo/en/home-scuro.png">
    <img src="promo/en/home-chiaro.png" width="32%" alt="Front page with lead story and reviews">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="promo/en/articolo-scuro.png">
    <img src="promo/en/articolo-chiaro.png" width="32%" alt="Article with automatic table of contents">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="promo/en/recensione-scuro.png">
    <img src="promo/en/recensione-chiaro.png" width="32%" alt="Review with rating, pros, cons and verdict">
  </picture>
</p>

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="promo/en/gioco-scuro.png">
    <img src="promo/en/gioco-chiaro.png" width="32%" alt="A game's own page">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="promo/en/catalogo-scuro.png">
    <img src="promo/en/catalogo-chiaro.png" width="32%" alt="Game catalogue and upcoming releases">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="promo/en/piattaforme-scuro.png">
    <img src="promo/en/piattaforme-chiaro.png" width="32%" alt="Console hub">
  </picture>
</p>

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="promo/en/studi-scuro.png">
    <img src="promo/en/studi-chiaro.png" width="32%" alt="Index of Italian studios">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="promo/en/ricerca-scuro.png">
    <img src="promo/en/ricerca-chiaro.png" width="32%" alt="Instant search and menu">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="promo/en/pannello-scuro.png">
    <img src="promo/en/pannello-chiaro.png" width="32%" alt="Admin panel and Team page">
  </picture>
</p>

Tap an image to enlarge it. The screens come from the real theme, installed on a test site. The interface is in Italian. Games, studios, bylines, articles and pictures are made up.

<a name="en-features"></a>

## Features

- Block-based **home page**: lead stories, latest news, reviews, editorials, upcoming releases, Twitch and YouTube.
- **Articles** with table of contents, numbered subheadings, "Recommended" and "Read also" boxes, tracking-free sharing.
- **Reviews** with a five-LED rating, pros, cons, verdict and game card, including multi-game articles.
- **Games** with their own page, a filterable catalog, instant search and data, covers and trailers from IGDB.
- **Hubs** for consoles, mobile, PC, game studios and statistics, plus a Team page.
- **Press releases** with a press room and dedicated pages.
- **SEO**: Schema.org structured data, Open Graph, sitemaps including Google News, 301 and 302 redirects.
- **Management**: NTN Journal admin panel, Breaking News bar, backup and restore.
- **Performance and accessibility**: self-hosted fonts, deferred scripts, images resized on upload, keyboard navigation.

<a name="en-requirements"></a>

## Requirements

- WordPress 6.0 or higher (tested up to 7.x) and PHP 8.0 or higher (tested up to 8.5).
- Optional: your own **Twitch** keys for IGDB data, **Google Gemini** or **Groq** for summaries in the editor, **The SEO Framework** 5.x plugin.
- The theme and admin panel interface is **in Italian**.

<a name="en-installation"></a>

## Installation

1. Download the code with **Code → Download ZIP** and unzip it.
2. Copy `ntn-journal-core` to `wp-content/plugins/`.
3. Copy `ntn-journal` and `ntn-journal-reloaded` to `wp-content/themes/`.
4. Activate the **NTN Journal Core** plugin, then the **NTN Journal Reloaded** theme.

To update, follow the same order: plugin, parent theme, child theme. The ZIP downloaded from GitHub cannot be uploaded as it is from the WordPress dashboard.

Deleting the plugin keeps settings, keys and redirects. To remove them too, add `define( 'NTN_CORE_REMOVE_ALL_DATA', true );` to `wp-config.php` before deleting it. Posts, games, tags and categories are never deleted.

<a name="en-feedback"></a>

## Feedback

Open an issue in the [Issues](../../issues) tab, in Italian or English: your NTN Journal, WordPress and PHP versions, what you did and what happened. **The page is public**: do not post passwords or API keys, and check your screenshots before attaching them.

<a name="en-code"></a>

## For developers

Three parts that always share the same version number. The theme displays, the plugin manages the data.

| Part | Folder | Role |
|---|---|---|
| Plugin `ntn-journal-core` | `NTN_Journal_Core_Plugin/ntn-journal-core/` | Data and logic: games, reviews, IGDB, SEO, redirects, backup |
| Parent theme `ntn-journal` | `NTN_Journal_Theme_Reloaded/ntn-journal/` | Page templates, styles and front-end scripts |
| Child theme `ntn-journal-reloaded` | `NTN_Journal_Theme_Reloaded/ntn-journal-reloaded/` | Room for your own customizations |

Code comments are in Italian. The `promo/` folder holds the images on this page.

<a name="en-support"></a>

## Support the project

NTN Journal is free. If you like it, you can buy me a coffee. Donations are optional and unlock no extra features.

<a href="https://paypal.me/LucaMaiolini"><img src="https://img.shields.io/badge/Donate_with-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Donate with PayPal" height="36"></a> <a href="https://ko-fi.com/blackstar90210"><img src="https://img.shields.io/badge/Support_me_on-Ko--fi-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white" alt="Support me on Ko-fi" height="36"></a>

<a name="en-license"></a>

## License

Copyright (C) 2026 Luca Maiolini. **GPL 2.0 or later** ([text](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html)).
