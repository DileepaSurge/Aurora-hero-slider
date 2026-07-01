# AuroraHero

A premium WordPress hero slider with per-slide layouts, image/video/Unsplash backgrounds, and choreographed **Swiper + GSAP** animations — all controlled from the backend.

![WordPress](https://img.shields.io/badge/WordPress-6.0%2B-21759b)
![PHP](https://img.shields.io/badge/PHP-7.4%2B-777bb4)
![Swiper](https://img.shields.io/badge/Swiper-11-6332f6)
![GSAP](https://img.shields.io/badge/GSAP-3%20(core)-88ce02)
![License](https://img.shields.io/badge/License-GPL--2.0--or--later-blue)

Build unlimited hero sliders as a dedicated post type. Every slide is independent: pick a layout, choose where the background comes from (Media Library, a self-hosted video, or a live Unsplash search), write the content, and select an entrance animation. Drop a slider anywhere with a shortcode or the AuroraHero Slider block.

---

## Features

- **Six per-slide layouts**, each independently selectable:
  - `split` — half content, half image
  - `centered` — full image with centered text
  - `full-bare` — full image, no text
  - `content-left` / `content-right` — text anchored to a lower corner
  - `full-lower` — text in a bottom gradient band
- **Per-slide background source** — Media Library image, self-hosted MP4 video, or a live Unsplash query (type `dogs` on one slide, `mountains` on the next).
- **Swiper-powered transitions** (slide, fade, creative) with optional parallax layers.
- **GSAP entrance choreography** — fade-up stagger, split-text reveal, clip-path reveal, Ken Burns — built on GSAP's **free core** via a custom character splitter (no paid SplitText plugin).
- **Everything is backend-controlled** — transition, autoplay, speed, loop, height, pagination style, navigation arrows, and photo credits.
- **Encrypted API key storage** — Unsplash keys are encrypted at rest and never exposed to the front end; all requests are made server-side.
- **Accessible by default** — respects `prefers-reduced-motion`, ships keyboard navigation and visible focus states.
- **Theme-overridable** layout templates and full CSS-variable theming.
- **No build step required** — installs as a plain zip; the admin builder is vanilla JS.

---

## Requirements

- WordPress 6.0 or higher
- PHP 7.4 or higher
- An [Unsplash API](https://unsplash.com/developers) Access Key — **optional**, only needed for slides that pull their background from Unsplash. Image and video slides work with no key at all.

---

## Installation

### From the release zip (end users)

1. Download `aurora-hero.zip`.
2. In WordPress, go to **Plugins → Add New → Upload Plugin**, choose the zip, and click **Install Now**.
3. Activate the plugin. No further steps required.

### From source (developers)

```bash
git clone https://github.com/<your-org>/aurora-hero.git
cd aurora-hero
```

The plugin ships with the Swiper and GSAP libraries already vendored in `assets/vendor/`, so there is nothing to compile. If you need to refresh them:

```bash
npm install swiper@11 gsap@3
cp node_modules/swiper/swiper-bundle.min.js  assets/vendor/
cp node_modules/swiper/swiper-bundle.min.css assets/vendor/
cp node_modules/gsap/dist/gsap.min.js        assets/vendor/
```

> Only GSAP's free core (`gsap.min.js`) is bundled — none of the Club plugins — so the plugin stays GPL-compatible.

Symlink or copy the folder into `wp-content/plugins/aurora-hero/` and activate.

---

## Usage

### 1. Add your Unsplash key (optional)

Go to **AuroraHero → Settings**, paste your Access Key, and click **Save & test Unsplash** to fetch a live test image and confirm it works.

### 2. Create a slider

**AuroraHero → Add New.** Add slides, choose a layout for each, pick the background source, write the content, and select an entrance animation. Drag to reorder.

### 3. Place it

**Shortcode:**

```
[aurora_hero id="123"]
```

(The exact shortcode for each slider is shown in the editor sidebar — click to copy.)

**Block:** add the **AuroraHero Slider** block in the editor and pick your slider from the dropdown.

**In a template:**

```php
<?php echo do_shortcode( '[aurora_hero id="123"]' ); ?>
```

If you render a slider outside the main content (e.g. in a theme header), tell the plugin to load its assets:

```php
add_filter( 'aurora_hero_force_assets', '__return_true' );
```

---

## Theming & customization

### CSS variables

Every meaningful value is exposed as a custom property, prefixed `--aurora-`. Override them anywhere your theme's CSS loads after the plugin:

```css
.aurora-hero {
    --aurora-ink: #f5f5f0;          /* text color */
    --aurora-accent: #e4b363;       /* CTA / active color */
    --aurora-accent-ink: #14110f;   /* text on the accent */
    --aurora-maxw: 48rem;           /* content max width */
    --aurora-radius: 0px;           /* CTA corner radius */
    --aurora-font-display: "Your Display Font", serif;
    --aurora-font-body: "Your Body Font", sans-serif;
}
```

### Template overrides

Copy any layout partial into your theme to fully control its markup:

```
your-theme/aurora-hero/layouts/split.php
your-theme/aurora-hero/layouts/centered.php
... etc.
```

The plugin looks for a theme override first and falls back to its own template.

---

## Architecture

AuroraHero is organized as a small, PSR-4 autoloaded set of single-responsibility classes under the `AuroraHero\` namespace.

| Area | Responsibility |
|---|---|
| `PostTypes\SliderPostType` | Registers the `aurora_slider` CPT (each slider is a post; slides live in post meta) |
| `Security\Crypto` | Encrypts API keys at rest (libsodium `secretbox`, OpenSSL AES-256-CBC fallback; key derived from `wp_salt()`) |
| `Security\Sanitizer` | Single source of truth for input cleaning, with hard whitelists for layouts, animations, media types, effects, and pagination |
| `Api\KeyManager` + `Api\Providers\UnsplashProvider` | Server-side Unsplash fetching with transient caching and download tracking; pluggable via `ProviderInterface` |
| `Admin\SettingsPage` | Global settings + encryption-aware key save + connection test |
| `Admin\SliderEditor` | The slide-builder metaboxes; serializes slides to a single JSON field on save |
| `Rest\PreviewController` | Authenticated `aurora-hero/v1/preview-image` endpoint powering the builder's live preview |
| `Frontend\Renderer` + `Frontend\SlideView` | Resolves each slide and renders escaped, layout-specific markup |
| `Frontend\Shortcode` + `Frontend\Block` | Delivery surfaces — both reuse the same `Renderer` |
| `Frontend\Assets` | Conditional enqueue (only when a slider is present, with a footer fallback) |

### Data model

Each slider is a Custom Post Type entry (unlimited sliders, revision history). Slides are stored in `_aurora_slides` (an array of sanitized slide objects) and per-slider config in `_aurora_settings`.

### Project structure

```
aurora-hero/
├── aurora-hero.php            # Bootstrap: header, constants, PSR-4 autoloader, hooks
├── uninstall.php              # Gated data cleanup (opt-in)
├── readme.txt                 # WordPress.org readme
├── includes/
│   ├── Plugin.php             # Orchestrator (wires all components)
│   ├── Activator.php / Deactivator.php
│   ├── PostTypes/
│   ├── Admin/
│   ├── Api/Providers/
│   ├── Frontend/
│   ├── Rest/
│   └── Security/
├── assets/
│   ├── admin/                 # Builder JS/CSS, block editor script
│   ├── frontend/              # hero.js (Swiper + GSAP), hero.css
│   └── vendor/                # Swiper + GSAP core
└── templates/layouts/         # Six overridable layout partials
```

---

## Security

- **Encryption at rest** for API keys, using a per-site key derived from WordPress salts. Keys are never rendered into the page (the settings fields show only a masked placeholder).
- **All external calls are server-side.** The browser only ever receives a resolved image URL. The Unsplash download-tracking ping is constrained to `api.unsplash.com` so the key can never be sent to another host.
- **Whitelist sanitization** on input, consistent escaping on output; JSON embedded in the page is hex-encoded so it cannot break out of its `<script>` tag.
- **Nonce verification and capability checks** on every write path (`edit_post` / `manage_options`), plus autosave/revision guards on the metabox save.
- **Unsplash attribution and download tracking** implemented per the Unsplash API guidelines.

---

## Credits

- [Swiper](https://swiperjs.com/) — MIT
- [GSAP](https://gsap.com/) (core) — [standard "no charge" license](https://gsap.com/community/standard-license)
- Images (optional) via the [Unsplash API](https://unsplash.com/developers)

## License

GPL-2.0-or-later. See [`LICENSE`](LICENSE) or <https://www.gnu.org/licenses/gpl-2.0.html>.

Built by **Surge Global**.
