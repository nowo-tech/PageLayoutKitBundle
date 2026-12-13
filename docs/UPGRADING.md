# Upgrading

## Table of contents

- [Unreleased](#unreleased)
- [To 2.4.2](#to-242)
- [To 2.4.1](#to-241)
- [To 2.4.0](#to-240)
- [To 2.3.0](#to-230)
  - [Concurrency (REQ-RUNTIME-003)](#concurrency-req-runtime-003)
- [To 2.2.1](#to-221)
- [To 2.2.0](#to-220)
- [To 2.1.1](#to-211)
- [To 2.1.0](#to-210)
- [To 2.0.0](#to-200)
- [To 1.9.0](#to-190)
- [To 1.8.1](#to-181)
- [To 1.8.0](#to-180)
- [To 1.7.0](#to-170)
- [To 1.6.1](#to-161)
- [To 1.6.0](#to-160)
- [To 1.5.1](#to-151)
- [To 1.5.0](#to-150)
- [To 1.4.0](#to-140)
- [To 1.3.0](#to-130)
- [To 1.2.1](#to-121)
- [To 1.2.0](#to-120)
- [To 1.1.1](#to-111)
- [From 1.0.6 to 1.1.0](#from-106-to-110)
- [From 1.0.5 to 1.0.6](#from-105-to-106)
- [From 1.0.4 to 1.0.5](#from-104-to-105)
- [1.0.4](#104)
- [1.0.2](#102)
- [1.0.1](#101)
- [1.0.0](#100)

## Unreleased

## To 2.4.2

From **2.4.1**:

```bash
composer update nowo-tech/page-layout-kit-bundle
```

## To 2.4.1

From **2.4.0**:

```bash
composer update nowo-tech/page-layout-kit-bundle
```

## To 2.4.0

From **2.3.0**:

```bash
composer update nowo-tech/page-layout-kit-bundle
```

## To 2.3.0

From **2.2.1**:

```bash
composer update nowo-tech/page-layout-kit-bundle
```

### Concurrency (REQ-RUNTIME-003)

```bash
composer update nowo-tech/page-layout-kit-bundle
```

This also installs `nowo-tech/transaction-doctrine` `^1.6` and `nowo-tech/transaction-contract` `^1.0`. Registering
transaction-doctrine's Symfony bundle is optional; when it is registered, the bundle follows its
`conflict_response` and its request commit mark. No schema change.

- **Lock conflicts answer 409.** A deadlock, lock wait timeout or serialization failure on the admin routes answered a
  500; it now answers 409 with `X-Conflict-Code: CONFLICT_001` and `Retry-After` (nothing committed, retry is safe), or
  409 with `CONFLICT_002` and no `Retry-After` (part of the request may be committed: reload first). Keep 503 if your
  proxy or monitor expects it:

  ```yaml
  nowo_page_layout_kit:
      conflict_response:
          status: 503
  ```

- **Duplicate block translation.** Two editors adding the same missing translation of one block at once answered a
  500; the second one now gets 409 with `X-Error-Code: PAGE_LAYOUT_CONCURRENT_EDIT` (no `X-Conflict-Code`).
- **Unflushed changes of yours (host entity manager).** Without `doctrine.entity_manager` the reorder and each page of
  the migration run through `DoctrineTransactionRunner::forHostEntityManager()` on your manager. It now throws a
  `LogicException` before opening the transaction when your manager holds unflushed changes (it would otherwise carry
  them into the bundle's transaction). The admin routes start clean; if you call `PageBlockMigrator::migrate()` from
  your own code, flush or clear your manager first.
- **`--force` scope.** `nowo:page-layout:migrate --force` replaces `home` and `contact` (their layout entries and the
  blocks they reference) and keeps every other page. Before it deleted every layout entry and every block. If you
  relied on that to empty other pages, delete them yourself.
- **Resume without `--force`.** The migration builds each page that has no layout yet, so running it again completes a
  run that stopped between two pages. `PageBlocksMigratedEvent::$pageKeys` now lists the pages actually built.
- **Command exit code.** A lock conflict, or another migration running, ends the command with exit code 1 and an
  error message (nothing of the failed page is stored) instead of an uncaught exception.
- See [CONCURRENCY.md](CONCURRENCY.md).

## To 2.2.1

From **2.2.0**:

```bash
composer update nowo-tech/page-layout-kit-bundle
```

## To 2.2.0

Standard hosts: **no configuration change**. The admin keeps flushing its writes on the entity manager that maps the
bundle entities, your default one with `auto_mapping` or the bundle mapping on it.

- Behaviour change for kept-alive workers (FrankenPHP without kernel reset, no services resetter): the bundle no
  longer resets your default entity manager when a failed flush closed it. Keep Symfony's services resetter (default)
  or reset your managers yourself; or move the bundle to its own manager with `doctrine.entity_manager`, which the
  bundle then recovers and clears itself.
- New optional `doctrine.entity_manager: <name>`: declare that manager under `doctrine.orm.entity_managers` (no
  `mappings` needed: the bundle adds its own), keep `default_entity_manager` on your own default, and create or migrate
  the bundle tables on that manager's connection. An unknown name fails the container build.
- New ID-only events (`Nowo\PageLayoutKitBundle\Event\*`) and `PageLayoutProviderInterface`: nothing to migrate.
- If you construct the admin controllers or `PageBlockMigrator` yourself, they accept a new optional last argument
  `?PageLayoutTransaction $transaction`; without it they flush as before and dispatch no events.

## To 2.1.1

From **2.1.0**:

```bash
composer update nowo-tech/page-layout-kit-bundle
```

No action needed when you import `@NowoPageLayoutKitBundle/Resources/config/routing.yaml` (the documented setup). If on Symfony >= 7.3 the layout admin routes appeared without that import (through the default `controllers: { resource: routing.controllers }` of `config/routes.yaml`), they are gone now: import the bundle routes explicitly (see [INSTALLATION](INSTALLATION.md)).

## To 2.1.0

From **2.0.0**:

```bash
composer update nowo-tech/page-layout-kit-bundle
```

From **2.0.0**:

```bash
composer update nowo-tech/page-layout-kit-bundle
```

Requires **nowo-tech/ui-kit-bundle ^2.17.2** (installed by Composer). The admin pages follow the UiKit page contract
(REQ-UI-003); nothing is removed, the 2.0 surfaces are deprecated (removed in 3.0).

**Template contract** (see [TEMPLATES.md](TEMPLATES.md)):

- The reorder screen (`admin/layout/index.html.twig`) extends `@NowoUiKit/page/form.html.twig` and the block page
  (`admin/blocks/edit_stub.html.twig`) `@NowoUiKit/page/show.html.twig`. They no longer fill `title` / `page_title` /
  `admin`; they receive the view models `page` (`FormPage` / `ShowPage`), `layout_table` (`Table`) and `layout_empty`
  (`EmptyState`) plus the 2.0 variables. Overrides of these two files keep rendering (they are frozen copies that
  extend `nowo_page_layout_kit_layout`); to pick up the new pages, delete them and use `nowo_ui_kit.theme` or
  `web_ui.templates.<page>` (new) with a thin `{% extends '@!NowoPageLayoutKitBundle/...' %}`.
- **Layout:** `web_ui.layout_template` defaults to `null` = `nowo_ui_kit.layouts.admin`. Set your admin layout once in
  UiKit (`nowo_ui_kit.layouts.admin`, a layout or one-file bridge that renders the UiKit canonical blocks — see
  `@NowoUiKit/layout/_bridge.html.twig`). Without it the pages render in UiKit's own admin layout
  (`@NowoUiKit/layout/admin.html.twig`, UiKit CSS only) instead of the 2.0 bundle shell. The 2.0 default value
  `@NowoPageLayoutKitBundle/admin/layout.html.twig` is treated as `null`.
- **No more CDN:** `admin/layout.html.twig` no longer loads Bootstrap from `cdn.jsdelivr.net` nor prints its own
  `<html>`: it extends the UiKit admin layout (deprecated, kept for copies of 2.0 pages). Load Bootstrap (or your CSS
  framework) in your own layout.
- **Custom 2.0 layouts** (`web_ui.layout_template` rendering `{% block admin %}`) keep working through the deprecated
  bridge `admin/_legacy_layout.html.twig` (a deprecation is logged). Migrate them to the UiKit canonical blocks
  (`nowo_ui_document_title`, `nowo_ui_styles`, `nowo_ui_page_header`, `nowo_ui_flashes`, `nowo_ui_content`,
  `nowo_ui_modals`, `nowo_ui_scripts`) or extend `@NowoUiKit/layout/admin.html.twig`.
- **`web_ui.css_framework` is deprecated** (the pages take the stack from `nowo_ui_kit.css_framework`); its default is
  `null`. Remove it from your configuration. The Twig globals `nowo_page_layout_kit_layout` and
  `nowo_page_layout_kit_css_framework` are deprecated too (same values as in 2.0 when unset).
- **Inline CMS modal:** `cms/modal_shell.html.twig` is now the UiKit `dialog` partial (`<dialog id="cms-modal">` with the
  same `cms-modal` targets and labels) and loads UiKit's `nowo-ui-dialog.js` / `nowo-ui-tabs.js`. If you register the
  shipped `cms_modal_controller.js` / `.iife.js` (or import the vendor source), run `assets:install` — nothing else to
  do. If you **copied** the controller source into your app, re-copy it (a 2.0 copy toggles `hidden` and cannot open a
  `<dialog>`), or keep a 2.0 copy of `cms/modal_shell.html.twig` as an override (the 2.1 controller still drives it).
- **FormKit profile:** the default `page_layout_kit` profile (when your app does not define one) sets
  `attr.class: nowo-ui-input` and no `row_attr` (was `nowo-ui-input form-control` / `mb-2`), and the reorder position
  input renders the UiKit `input` slot class. Bootstrap styling of those fields now comes from your UiKit theme
  (`nowo_ui_kit.css_framework` / `theme.classes.input`) or a host profile.
- New translation key `admin.blocks.edit.page` (all bundled locales); app overrides of the bundle domain may add it.

## To 2.0.0

From **1.9.1**:

```bash
composer update nowo-tech/page-layout-kit-bundle
```

From **1.9.0** (or 1.9.1). This release removes APIs deprecated since 1.1.0 (next major) and ships the security
fixes of the 2026-10-30 review (see [CHANGELOG](CHANGELOG.md#unreleased)).

```bash
composer update nowo-tech/page-layout-kit-bundle
```

**Security fixes (also in 1.9.1).**

- **New dependency `symfony/html-sanitizer`** (`^7.4.12 || ^8.0.12`, versions with the CVE-2026-45066 fix), installed
  by Composer. The `allowlist` strategy
  keeps the same elements and attributes, but its output is canonical HTML (`<br />`, attribute values and text
  entity-encoded, e.g. `mailto:a&#64;b.test`); browsers render it the same. Content that relied on the bypasses
  (event handlers, comments, `<style>`, `javascript:` / non-allowlisted iframes, protocol-relative links) is removed.
  Stored content is re-sanitized at render; it is rewritten in the database the next time each block is saved.
  Children of unknown or custom elements are dropped (structural elements such as `section`, `article`, `font`,
  `h1`, `small` are still unwrapped). Iframes need `https://` on an allowlisted video host; their `allow`
  attribute is reduced to player permissions.
- **Field contracts:** `body` / compare texts are sanitized HTML (print `|raw`; this includes the CTA `text` the
  starter `blocks/cta.html.twig` passes to your `components/cta.html.twig`). Card / list item bodies are plain text
  and are no longer HTML-sanitized: print them escaped (`{{ item.body }}`), never `|raw`. `pageMeta()['description']`
  falls back to the plain text of the contact header body (print escaped).
- **`strip` strategy:** the result is HTML-escaped text (`Tom & Jerry` → `Tom &amp; Jerry`, rendered identically
  through `|raw`). Code that read the stored value as plain text must decode it.
- **`html.sanitize.strategy: service` requires `html.sanitize.service`:** the container refuses to compile
  without it (it used to sanitize nothing).
- **Post-save redirect:** a `Referer` from another host is ignored (redirect to the first public page instead).
- **CMS buttons:** `cms/faq_*`, `cms/item_*` and `cms/seo_edit_button.html.twig` are shown to users allowed by
  `security.access_roles` / `security.access_checker` (as `cms/edit_button.html.twig`), no longer to every
  `ROLE_EDITOR`. Add `ROLE_EDITOR` to `access_roles` (it is the default) if your editors relied on it.
- **`admin_page_layout`** only accepts GET and POST.

**Static `PageLocales` accessors removed.** `PageLocales::bind()`, `PageLocales::default()` and `PageLocales::all()`
no longer exist and the bundle no longer binds an instance in `boot()`. Inject the service:

```php
public function __construct(private readonly PageLocales $pageLocales) {}

$default = $this->pageLocales->getDefault(); // was PageLocales::default()
$locales = $this->pageLocales->getAll();     // was PageLocales::all()
```

**`PageLocales` is now required where it was optional:**

| API | 1.x | Now |
| --- | --- | --- |
| Block entities / items `toArray()` | `toArray($locale, ?PageLocales = null)` | `toArray($locale, $pageLocales)` |
| `TranslatableBlockTrait::getTranslationOrFallback()` | `($locale, ?PageLocales = null)` | `($locale, $pageLocales)` |
| `TranslatableBlockTrait::ensureTranslations()` | `(?PageLocales = null)` | `($pageLocales)` |
| `PageBlockSqlRepository`, `PageBlockEditController`, `PageCardsBlockInlineModalType`, `PageListBlockInlineModalType` | trailing `?PageLocales $pageLocales = null` | `PageLocales $pageLocales` (same position) |
| `PageBlockMigrator` | `($em, $repo, ?$legacy = null, ?PageLocales = null)` | `($em, $repo, PageLocales $pageLocales, ?$legacy = null)` |

Nothing changes when these services come from the bundle's container definitions (named arguments). Code that
constructs them manually (tests, custom factories) or calls the entity methods must pass the `PageLocales` instance;
tests that only called `PageLocales::bind()` can build `new PageLocales('es', ['es', 'en'])` and pass it.

**Copied `cms_modal_controller.ts`.** The source moved from `src/Resources/assets/cms_modal_controller.ts` to
`src/Resources/assets/src/cms_modal_controller.ts`; update the path if your build imports it from `vendor/`. You can
stop copying it and use the built files instead (`php bin/console assets:install` publishes them under
`public/bundles/nowopagelayoutkit/js/`), see [USAGE.md — Inline CMS modals](USAGE.md#inline-cms-modals). If you
subclassed the controller, a successful save now calls the overridable `reloadPage()` method.

## To 1.9.0

From **1.8.1**:

```bash
composer update nowo-tech/page-layout-kit-bundle
```

## To 1.8.1

From **1.8.0**:

```bash
composer update nowo-tech/page-layout-kit-bundle
```

## To 1.8.0

From **1.7.0**:

```bash
composer update nowo-tech/page-layout-kit-bundle
```

```bash
composer update nowo-tech/page-layout-kit-bundle
```

**Behaviour changes (security):**

- `nowo_page_layout_kit.security.access_roles: []` used to allow everyone; it now fails container compilation (and
  an empty list denies). Configure a role, set `security.access_checker`, or — trusted demos only —
  `security.allow_unauthenticated: true`.
- The container no longer compiles without form CSRF protection. Keep `framework.csrf_protection` and
  `framework.form.csrf_protection` enabled; `symfony/security-csrf` is now a required dependency.
- Default configuration (`[ROLE_EDITOR]`, CSRF on) is unaffected.

## To 1.7.0

From **1.6.1**:

```bash
composer update nowo-tech/page-layout-kit-bundle
```

- New runtime requirement `psr/log` (interfaces only); the migration command autowires your logger.

## To 1.6.1

From **1.6.0**:

```bash
composer update nowo-tech/page-layout-kit-bundle
```

## To 1.6.0

From **1.5.1**:

```bash
composer update nowo-tech/page-layout-kit-bundle
```

From **1.5.1**:

```bash
composer update nowo-tech/page-layout-kit-bundle nowo-tech/form-kit-bundle nowo-tech/ui-kit-bundle -W
```

Requires **FormKit ^2.13** and **UiKit ^2.5.1** (UiKit 1.x dropped).

What hosts must do / may notice:

- **Delete your `locale-tabs` Stimulus controller** if it only served this modal (e.g. `assets/controllers/locale_tabs_controller.js`
  and its registration): the modal no longer emits `data-controller="locale-tabs"`. The tabs are driven by UiKit's
  `nowo-ui-tabs.js`, loaded by `cms/modal_shell.html.twig` (and `admin/layout.html.twig`); a host that loads it too is
  fine (idempotent). Load UiKit's `nowo-ui.css` on pages with the modal for the tab styling.
- **Copied `cms_modal_controller.ts`:** re-copy it. CKEditor now remounts on `nowo-ui:tabs:change`
  (`event.detail.panel`), not `locale-tabs:changed`; panels are `[data-nowo-ui-tabs-panel]` with `data-active` instead
  of `[data-locale-panel].is-active`.
- **Removed partial:** `admin/_locale_tabs.html.twig`. Delete `templates/bundles/NowoPageLayoutKitBundle/admin/_locale_tabs.html.twig`
  overrides; customise the look with UiKit theme slots (`tabs`, `tab`, `tab_active`, `tab_panel`) or
  `nowo_ui_kit.theme.partials.locale_tabs`, or override `admin/_modal_form.html.twig` (see [TEMPLATES](TEMPLATES.md)).
- **Changed DOM ids / classes:** `cms-locale-tab-<locale>` → `tab-cms-locale-<locale>`, `cms-locale-panel-<locale>` →
  `tab-cms-locale-<locale>-panel`, root `#cms-locale` (`[data-nowo-ui-locale-tabs]`); `admin-locale-tabs*`, `is-active`,
  `data-locale-panel`, `data-locale-tabs-*` are gone.
- **Translation key removed:** `admin.locale_tabs.label` (the tab list label comes from UiKit `locale_tabs.label`).

## To 1.5.1

From **1.5.0**:

```bash
composer update nowo-tech/page-layout-kit-bundle
```

## To 1.5.0

From **1.4.0** — self-contained admin modal templates and translated block forms

```bash
composer update nowo-tech/page-layout-kit-bundle
```

- Page layout kit form types no longer render FormKit's convention `{form}.{field}.help` / `.placeholder` keys implicitly. If your app translated any of those keys in its own `NowoPageLayoutKitBundle` catalogue, pass `help` / `placeholder` explicitly through a form type extension. The block edit field labels are now shipped by the bundle; app overrides of the same keys keep working.
- The block edit modal no longer includes your app's `components/admin/_locale_tabs.html.twig` or applies `form/auth_theme.html.twig`. To keep a custom look, override `templates/bundles/NowoPageLayoutKitBundle/admin/_locale_tabs.html.twig` (or `admin/_modal_form.html.twig`), or register your form theme globally in `twig.form_themes`.

## To 1.4.0

From **1.3.0** — translated block edit stub with resolved links; real translations for all locales.

```bash
composer update nowo-tech/page-layout-kit-bundle
```

- The block edit page now extends `web_ui.layout_template` instead of a host `admin/layout.html.twig`; if you overrode `@NowoPageLayoutKitBundle/admin/blocks/edit_stub.html.twig`, note the new variables `page_key`, `back_url` and `view_page_url` (both URLs may be null).

## To 1.3.0

From **1.2.1** — fixes - table_prefix honoured in native SQL, no hard-coded host route, 404 for unknown block types.

```bash
composer update nowo-tech/page-layout-kit-bundle
```

- Hosts using `doctrine.table_prefix` now get block content (the native queries used to fail).
- The admin "View page" link uses the new `web_ui.page_routes` map (or a route named like the page key) and is hidden when no route exists, instead of requiring a host route named `home`.

## To 1.2.1

From **1.2.0** — internal fix and dependency refresh.

```bash
composer update nowo-tech/page-layout-kit-bundle
```

- No breaking changes. No application upgrade steps.

## To 1.2.0

From **1.1.1** — default HTML sanitize allowlist; Doctrine `SortDirection`.

```bash
composer update nowo-tech/page-layout-kit-bundle
php bin/console cache:clear
```

- Default `html.sanitize.strategy` is **`allowlist`**. Hosts that need unsanitized `|raw` CMS HTML must set `strategy: none` explicitly.
- Ensure `doctrine/orm` is `^3.7` (SortDirection).

## To 1.1.1

From **1.1.0** — REQ-CS-008 Igor FrankenPHP worker audit (igor-php require-dev, igor.json, make igor).

```bash
composer update nowo-tech/page-layout-kit-bundle
php bin/console cache:clear
```

- No application upgrade steps for require-dev Igor tooling (REQ-CS-008). Consumers do not pull `igor-php/igor-php` transitively.

This document describes how to upgrade **Page Layout Kit Bundle** between released versions.

## From 1.0.6 to 1.1.0

No breaking changes. Recommended steps for FrankenPHP / RoadRunner workers that disable kernel reset / `services_resetter`:

```bash
composer update nowo-tech/page-layout-kit-bundle
```

- **Twig global `nowo_page_layout_kit_can_edit` is deprecated.** In template overrides replace `{% if nowo_page_layout_kit_can_edit %}` with `{% if nowo_page_layout_kit_can_edit() %}`. The global keeps the first user's value for the lifetime of a worker when `services_resetter` does not run.
- `PageBlockProvider::getLayout()` no longer memoizes outside an HTTP request (CLI commands query on every call).
- **Static `PageLocales` accessors are deprecated since 1.1.0** (`PageLocales::bind()`, `PageLocales::default()`, `PageLocales::all()`; removed in 2.0). They keep working because the bundle still binds the instance in `boot()`. Inject the service instead:

  ```php
  public function __construct(private readonly PageLocales $pageLocales) {}

  $default = $this->pageLocales->getDefault(); // was PageLocales::default()
  $locales = $this->pageLocales->getAll();     // was PageLocales::all()
  ```

  When calling `getTranslationOrFallback()`, `ensureTranslations()` or `toArray()` on block entities, pass the injected instance as the last argument (`$block->ensureTranslations($this->pageLocales)`, `$block->toArray($locale, $this->pageLocales)`) so no static lookup happens. If you instantiate `PageBlockSqlRepository`, `PageBlockMigrator`, `PageBlockEditController`, `PageCardsBlockInlineModalType` or `PageListBlockInlineModalType` manually (e.g. in tests), pass the `PageLocales` instance as the new last constructor argument; without it they fall back to the static binding. Tests that only called `PageLocales::bind()` for these classes can inject the instance instead.

See [FRANKENPHP-WORKER-AUDIT.md](FRANKENPHP-WORKER-AUDIT.md) for the full scenario A/B notes.

## From 1.0.5 to 1.0.6

No breaking changes. **No application upgrade steps.**

```bash
composer update nowo-tech/page-layout-kit-bundle
```

## From 1.0.4 to 1.0.5

No breaking changes. **No application upgrade steps.**

```bash
composer update nowo-tech/page-layout-kit-bundle
```

## 1.0.4

Security patch: HTML sanitization for rich-text CMS blocks. **Review production config** if you store editor HTML in `text` or `compare` blocks.

```bash
composer update nowo-tech/page-layout-kit-bundle
php bin/console cache:clear
```

Recommended production configuration (also shipped in the Flex recipe under `when@prod`):

```yaml
# config/packages/prod/nowo_page_layout_kit.yaml
nowo_page_layout_kit:
    html:
        sanitize:
            strategy: allowlist
```

If you already trust every editor and rely on Twig escaping elsewhere, you may keep `strategy: none` — see [SECURITY.md](SECURITY.md).

## 1.0.2

Patch release: fixes admin reorder forms when using FormKit collection fields. **No integrator upgrade steps.**

```bash
composer update nowo-tech/page-layout-kit-bundle
```

If admin reorder at `/admin/pages/{pageKey}/layout` failed with a FormKit type resolution error on **1.0.1**, upgrade to **1.0.2**.

## 1.0.1

Patch release: demo logout route fix and documentation corrections only. **No integrator upgrade steps.**

```bash
composer update nowo-tech/page-layout-kit-bundle
```

If you run the FrankenPHP demo from this repository, pull latest `main` and restart the demo stack.

## 1.0.0

This is the first public release of `nowo-tech/page-layout-kit-bundle`, so there is no earlier upgrade path.

Install it with:

```bash
composer require nowo-tech/page-layout-kit-bundle:^1.0
composer require twig/extra-bundle twig/string-extra
```

Then:

1. Register the bundle and its dependencies if Flex does not do it for you.
2. Import `config/routes/nowo_page_layout_kit.yaml`.
3. Apply the Doctrine schema changes.
4. Configure Security for `/admin/pages/*/layout` and `/admin/page-blocks/*`.
5. Override Twig block templates as needed for your own routes and design system.

When wiring logout in your host app, expose a route named `app_logout` (or point `security.firewalls.*.logout.path` at your route name). Symfony intercepts the controller; see the demo `DemoController::logout()` for the usual pattern.

See [INSTALLATION.md](INSTALLATION.md), [CONFIGURATION.md](CONFIGURATION.md), and [USAGE.md](USAGE.md).
