# AuroraHero — Build Log

**Challenge:** AI Capability Sprint — build a production-grade WordPress hero slider plugin, guiding the AI through discrete steps rather than one-shotting it.
**Builder:** Dileepa / Surge Global
**Engine:** Claude (agentic build, file-by-file)
**Result:** `aurora-hero.zip` — a complete plugin (68 files) that installs via Plugins → Add New → Upload with zero manual steps.

---

## 1. Objective

The brief asked for a WordPress hero slider plugin using SwiperJS, controlled entirely from a backend settings screen, with at least one feature that consumes an external API key, packaged as an installable `.zip`. The grading is less about the finished artifact and more about *how* the AI was steered to get there — so my approach was to plan and lock the architecture first, then drive the build in ordered layers, and verify each layer before moving on.

I deliberately did **not** dump the full requirement into a single prompt. I set the direction, then made a decision at each fork, then let the model build against a fixed spec.

---

## 2. How I Scoped It (the steering approach)

I ran the build in two distinct modes:

**Mode A — Architecture first (no code).** I spent the opening rounds refining the plan before a single file was written. This is where most of the steering value sits. I expanded the brief three times:

1. Baseline: WP hero slider, Swiper engine, backend-controlled, API-key feature, installable zip.
2. Added requirement: *everything* editable from the backend, plus premium entrance animations (GSAP + fades) and an intentional aesthetic — not a stock slider.
3. Added requirement: the API feature should be **Unsplash with per-slide keyword flexibility** — type "dogs" on one slide, "mountains" on another.
4. Added requirement: **multiple per-slide layout types** (half content / half image, full image + centered text, full image no text…), each slide independently choosing its own layout.

Each addition changed the data model, so locking these *before* building saved a rewrite. By the time code started, the slide schema, the settings schema, and the render pipeline were all fixed.

**Mode B — Ordered build.** Once the spec was frozen, I had the model build in dependency order: scaffold → data/security → API → admin → frontend → verification → polish. Lower layers were tested before the layers that depend on them.

---

## 3. Key Decisions (and why)

| Decision | Choice | Rationale |
|---|---|---|
| Data model | Each slider is a **Custom Post Type** (`aurora_slider`) | Unlimited sliders, free revision history, clean querying — vs. cramming everything into one options blob |
| Slide storage | Post meta (`_aurora_slides` array + `_aurora_settings`) | Keeps each slider self-contained and revisionable |
| Slider engine | **Swiper 11** | Required by the brief; battle-tested, handles transitions + parallax |
| Entrance animation | **GSAP 3 core** on top of Swiper | Swiper moves slides; GSAP choreographs heading/subheading/CTA per slide |
| Text-reveal effect | **Custom character splitter (~40 lines)** | GSAP's SplitText is a paid Club plugin — I built my own so the plugin is safe to distribute under GPL |
| Layouts | **Six per-slide types**, independently selectable | Split, centered, full-bare, content-left, content-right, full-lower |
| API feature | **Unsplash**, server-side, per-slide query | Free tier, high-quality imagery; keyword-per-slide was the flexibility I wanted |
| Key storage | **Encrypted at rest** (libsodium, OpenSSL fallback) | "Production-grade secure code" — keys never sit in plaintext and never reach the browser |
| Admin builder | **Vanilla JS + jQuery UI Sortable** | No React build step; keeps the zip installable with no compile |
| No-build install | **PSR-4 autoloader in the bootstrap** | Installs without `composer install` |
| Delivery | **Shortcode + Gutenberg block** sharing one Renderer | One source of truth for markup |

---

## 4. Build Phases

**Phase 1 — Scaffold.** Created the directory tree, wrote the plugin bootstrap (header, constants, PSR-4 autoloader, activation/deactivation hooks), and the `Plugin` orchestrator that wires every component and only loads admin classes when `is_admin()`.

*Steering note:* the build environment blocked CDN domains, so I couldn't pull Swiper/GSAP from a CDN at build time. I had the model `npm install swiper@11 gsap@3` and copy only the three files actually needed — `swiper-bundle.min.js/css` and `gsap.min.js` core — explicitly **not** the paid GSAP Club plugins that ship in the npm package.

**Phase 2 — Data & security.** Registered the CPT with custom admin columns (slide count + click-to-copy shortcode). Built the two security primitives up front because everything downstream depends on them:
- `Crypto` — encrypt/decrypt with a `aurenc::` marker, libsodium `secretbox` preferred, OpenSSL AES-256-CBC fallback, key derived from `wp_salt()` (unique per site, never stored beside the ciphertext).
- `Sanitizer` — one field-keyed map that is the single source of truth for cleaning every input, with hard whitelists for layouts, animations, media types, effects, and pagination styles.

**Phase 3 — API layer.** `KeyManager` (reads/decrypts keys), a `ProviderInterface` so other sources can be added later, and `UnsplashProvider` — all fetching server-side via the WP HTTP API, transient caching to respect the free-tier rate limit, and a non-blocking download-tracking ping as required by Unsplash's API terms.

**Phase 4 — Admin.** The settings page (encryption-aware save that preserves stored keys when the field is left blank, plus a "Save & test Unsplash" button that fetches a live test image). The slider editor metaboxes. A REST endpoint (`aurora-hero/v1/preview-image`) powering the builder's "Preview fetch" button so you can see an Unsplash result before saving. The whole slide repeater is serialized into one hidden JSON field on submit — far more robust than nested `name[]` arrays.

**Phase 5 — Frontend.** The `Renderer` resolves each slide's media (including live Unsplash with cache write-back), builds the Swiper markup, and dispatches to overridable layout partials. `SlideView` gives those partials fully-escaped building blocks so templates stay declarative. `hero.js` initializes Swiper and builds a GSAP timeline per slide, killing and resetting the previous timeline so animations replay correctly on loop. `hero.css` ships an editorial default look driven entirely by `--aurora-*` custom properties, with `prefers-reduced-motion` honored throughout.

**Phase 6 — Verification.** (See §6.)

**Phase 7 — Polish.** Added "Silence is golden" `index.php` guards to every directory, wrote the readme, and swapped branding to Surge Global.

---

## 5. Technical Challenges & How They Were Solved

- **GSAP SplitText is paid.** The split-text reveal is a signature effect, but the official plugin is licensed. Solution: a small custom splitter that wraps each character in a span (words kept intact for wrapping) so I could animate per-character with the free core only — legally clean for distribution.
- **Keys must never reach the frontend.** Every Unsplash call is server-side; the browser only ever receives a resolved image URL. Keys are encrypted at rest and decrypted only in PHP at request time.
- **CDN blocked in the build sandbox.** Vendored the libraries via npm instead of a CDN pull, copying only the free, needed files.
- **Nested repeater saves are fragile.** Instead of relying on deeply nested form arrays, the builder serializes all slides to a single JSON field, which PHP decodes and runs through the sanitizer.
- **Animations breaking on loop.** With Swiper's loop mode revisiting (cloned) slides, timelines were re-firing on stale state. Solution: reset the incoming slide's elements on `slideChangeTransitionStart` and kill/rebuild the timeline on each activation.
- **Assets loading on every page.** Swiper + GSAP + hero CSS/JS only enqueue when a slider is actually present (shortcode or block detection), with a footer fallback for sliders rendered late from a theme template.

---

## 6. Verification

Rather than trust that it "looks right," I had the model install PHP 8.3 in the environment and prove the build:

- **PHP lint:** all 26 `.php` files pass `php -l` with no syntax errors.
- **JS syntax:** all 4 custom scripts pass `node --check`.
- **Autoloader integrity:** wrote a script confirming every one of the 18 classes has a namespace that matches its file path (a single mismatch would fatal on activation).
- **Encryption round-trip:** unit-tested `Crypto` with stubbed WP salts across normal keys, a 200-char key, and unicode input — all round-trip correctly, and the test asserts plaintext never leaks into the ciphertext. Both sodium and OpenSSL paths confirmed available.
- **Sanitizer hardening:** tested that malicious/invalid values (`layout=evil<script>`, junk heights, out-of-range opacity, bad pagination) all fall back to safe defaults, and that non-array junk is dropped from the slides array.

---

## 7. Security Summary

Encryption at rest for API keys (salt-derived, per-site). All external calls server-side. Centralized whitelist sanitization on input, consistent escaping on output. Nonce verification and capability checks (`edit_post` / `manage_options`) on every write path. Autosave/revision guards on the metabox save. Directory-listing guards. Unsplash attribution and download-tracking implemented per their API guidelines.

---

## 8. Deliverables

- ✅ `aurora-hero.zip` — installable, no manual steps, plugin correctly nested in its own folder.
- ⬜ Live demo hero — to be built on the test site using the plugin.
- ⬜ GitHub repo — to be created, with `damitha@surge.global` invited.
- ✅ This build log.

---

## 9. What I'd Add With More Time

- A visual layout picker (thumbnails) instead of a dropdown.
- A second provider (Pexels) behind the existing `ProviderInterface` — the seam is already there.
- Import/export of a slider as JSON.
- Per-breakpoint height and slides-per-view overrides.
- PHPUnit + a lightweight Playwright pass on the front end.

---

## 10. Steering Reflections

The single biggest lever was **refusing to build until the data model was locked.** Because I pushed the layout system and the per-slide Unsplash flexibility into the plan *before* any code existed, the slide schema only had to be designed once. Everything after that was ordered execution: build the layer, test the layer, move up. The one moment that would have bitten a one-shot attempt — GSAP's paid SplitText — was caught at the planning stage and routed around with a custom splitter, not discovered late. Directing the model to *prove* the build (lint, autoloader map, crypto/sanitizer tests) rather than eyeball it is what makes me comfortable calling it production-grade.
