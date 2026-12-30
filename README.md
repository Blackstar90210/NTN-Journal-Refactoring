# NTN Journal

Tema WordPress per siti di informazione videoludica, con estetica **brutalista ispirata a Nothing OS**: nero, bianco e rosso, matrice di punti, linee da 1 pixel, angoli vivi, tema chiaro e scuro.

**Versione 4.36.1** · WordPress 6.0+ · PHP 8.0+ · Licenza GPL-2.0-or-later

**[🇬🇧 English below](#english)**

## Com'è fatto

Tre pezzi che hanno sempre lo stesso numero di versione. Il tema mostra, il plugin gestisce i dati.

| Pezzo | Cartella | Ruolo |
|---|---|---|
| Plugin `ntn-journal-core` | `NTN_Journal_Core_Plugin/ntn-journal-core/` | Dati e logica: giochi, recensioni, IGDB, SEO, redirect, backup |
| Tema parent `ntn-journal` | `NTN_Journal_Theme_Reloaded/ntn-journal/` | Pagine, stile e script del sito |
| Tema child `ntn-journal-reloaded` | `NTN_Journal_Theme_Reloaded/ntn-journal-reloaded/` | Spazio per le tue personalizzazioni |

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

## Cosa serve

- WordPress 6.0 o superiore (provato fino alla 7.x) e PHP 8.0 o superiore (provato fino alla 8.5).
- Facoltativi: le tue chiavi **Twitch** per i dati IGDB, **Google Gemini** o **Groq** per i riassunti nell'editor, il plugin **The SEO Framework** 5.x.

## Installazione

1. Scarica il codice con **Code → Download ZIP** e scompattalo.
2. Copia `ntn-journal-core` in `wp-content/plugins/`.
3. Copia `ntn-journal` e `ntn-journal-reloaded` in `wp-content/themes/`.
4. Attiva il plugin **NTN Journal Core**, poi il tema **NTN Journal Reloaded**.

Per aggiornare segui lo stesso ordine: plugin, tema parent, tema child. Lo ZIP scaricato da GitHub non si carica così com'è dalla bacheca di WordPress.

Cancellando il plugin restano impostazioni, chiavi e redirect. Per toglierli aggiungi `define( 'NTN_CORE_REMOVE_ALL_DATA', true );` a `wp-config.php` prima di cancellarlo. Articoli, giochi, tag e categorie non vengono mai cancellati.

## Da sapere

- L'interfaccia del tema e del pannello è **in italiano**.
- Il progetto non è affiliato a Nothing, IGDB, Twitch, Google o Groq.

## Sostieni il progetto

NTN Journal è gratuito. Se ti piace, puoi offrirmi un caffè. La donazione è facoltativa e non sblocca funzioni in più.

<a href="https://paypal.me/LucaMaiolini"><img src="https://img.shields.io/badge/Dona_con-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Dona con PayPal" height="36"></a> <a href="https://ko-fi.com/blackstar90210"><img src="https://img.shields.io/badge/Sostienimi_su-Ko--fi-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white" alt="Sostienimi su Ko-fi" height="36"></a>

---

<a name="english"></a>

## English

A WordPress theme for video game news sites, with a **brutalist look inspired by Nothing OS**: black, white and red, dot matrix, 1 px lines, sharp corners, light and dark mode.

**Version 4.36.1** · WordPress 6.0+ · PHP 8.0+ · GPL-2.0-or-later

### What's inside

Three parts that always share the same version number. The theme displays, the plugin manages the data.

| Part | Folder | Role |
|---|---|---|
| Plugin `ntn-journal-core` | `NTN_Journal_Core_Plugin/ntn-journal-core/` | Data and logic: games, reviews, IGDB, SEO, redirects, backup |
| Parent theme `ntn-journal` | `NTN_Journal_Theme_Reloaded/ntn-journal/` | Page templates, styles and front-end scripts |
| Child theme `ntn-journal-reloaded` | `NTN_Journal_Theme_Reloaded/ntn-journal-reloaded/` | Room for your own customizations |

### Features

- Block-based **home page**: lead stories, latest news, reviews, editorials, upcoming releases, Twitch and YouTube.
- **Articles** with table of contents, numbered subheadings, "Recommended" and "Read also" boxes, tracking-free sharing.
- **Reviews** with a five-LED rating, pros, cons, verdict and game card, including multi-game articles.
- **Games** with their own page, a filterable catalog, instant search and data, covers and trailers from IGDB.
- **Hubs** for consoles, mobile, PC, game studios and statistics, plus a Team page.
- **Press releases** with a press room and dedicated pages.
- **SEO**: Schema.org structured data, Open Graph, sitemaps including Google News, 301 and 302 redirects.
- **Management**: NTN Journal admin panel, Breaking News bar, backup and restore.
- **Performance and accessibility**: self-hosted fonts, deferred scripts, images resized on upload, keyboard navigation.

### Requirements

- WordPress 6.0 or higher (tested up to 7.x) and PHP 8.0 or higher (tested up to 8.5).
- Optional: your own **Twitch** keys for IGDB data, **Google Gemini** or **Groq** for summaries in the editor, **The SEO Framework** 5.x plugin.

### Installation

1. Download the code with **Code → Download ZIP** and unzip it.
2. Copy `ntn-journal-core` to `wp-content/plugins/`.
3. Copy `ntn-journal` and `ntn-journal-reloaded` to `wp-content/themes/`.
4. Activate the **NTN Journal Core** plugin, then the **NTN Journal Reloaded** theme.

To update, follow the same order: plugin, parent theme, child theme. The ZIP downloaded from GitHub cannot be uploaded as it is from the WordPress dashboard.

Deleting the plugin keeps settings, keys and redirects. To remove them too, add `define( 'NTN_CORE_REMOVE_ALL_DATA', true );` to `wp-config.php` before deleting it. Posts, games, tags and categories are never deleted.

### Good to know

- The theme and admin panel interface is **in Italian**.
- This project is not affiliated with Nothing, IGDB, Twitch, Google or Groq.

### Support the project

NTN Journal is free. If you like it, you can buy me a coffee. Donations are optional and unlock no extra features.

<a href="https://paypal.me/LucaMaiolini"><img src="https://img.shields.io/badge/Donate_with-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Donate with PayPal" height="36"></a> <a href="https://ko-fi.com/blackstar90210"><img src="https://img.shields.io/badge/Support_me_on-Ko--fi-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white" alt="Support me on Ko-fi" height="36"></a>
