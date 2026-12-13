# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Table of contents

- [[Unreleased]](#unreleased)
- [[2.4.2] - 2026-12-13](#242---2026-12-13)
- [[2.4.1] - 2026-11-26](#241---2026-11-26)
- [[2.4.0] - 2026-11-23](#240---2026-11-23)
- [[2.3.0] - 2026-11-18](#230---2026-11-18)
- [[2.2.1] - 2026-11-13](#221---2026-11-13)
- [[2.2.0] - 2026-11-11](#220---2026-11-11)
- [[2.1.1] - 2026-10-30](#211---2026-10-30)
- [[2.1.0] - 2026-10-30](#210---2026-10-30)
- [[2.0.0] - 2026-10-30](#200---2026-10-30)
- [[1.9.0] - 2026-10-28](#190---2026-10-28)
- [[1.8.1] - 2026-10-28](#181---2026-10-28)
- [[1.8.0] - 2026-10-28](#180---2026-10-28)
- [[1.7.0] - 2026-10-22](#170---2026-10-22)
- [[1.6.1] - 2026-10-20](#161---2026-10-20)
- [[1.6.0] - 2026-10-19](#160---2026-10-19)
- [[1.5.1] - 2026-10-18](#151---2026-10-18)
- [[1.5.0] - 2026-10-13](#150---2026-10-13)
- [[1.4.0] - 2026-10-13](#140---2026-10-13)
- [[1.3.0] - 2026-10-13](#130---2026-10-13)
- [[1.2.1] - 2026-10-09](#121---2026-10-09)
- [[1.2.0] - 2026-09-28](#120---2026-09-28)
- [[1.1.1] - 2026-09-27](#111---2026-09-27)
- [[1.1.0] - 2026-09-24](#110---2026-09-24)
- [[1.0.6] - 2026-09-07](#106---2026-09-07)
- [[1.0.5] - 2026-08-24](#105---2026-08-24)
- [[1.0.4] - 2026-08-19](#104---2026-08-19)
- [[1.0.2] - 2026-08-19](#102---2026-08-19)
- [[1.0.1] - 2026-08-19](#101---2026-08-19)
- [[1.0.0] - 2026-08-19](#100---2026-08-19)

## [Unreleased]

## [2.4.2] - 2026-12-13

### Changed

- PHP 8.6 and Symfony 8.2 support in CI (both stable, no allowed failures): `composer.json` allows PHP below 8.7 (was below 8.6) and `.github/workflows/forward-compat.yml` runs PHP 8.6 / Symfony 8.1 and PHP 8.5 / Symfony 8.2 cells.
- Demo: Symfony 8.2.

## [2.4.1] - 2026-11-26

### Fixed

- The `📦 [name] script loaded` console banner now prints once per page, even when the script is loaded twice: per-name once-guard (a `Set` on `globalThis`) in `logger.ts`, with a Vitest test and rebuilt assets (REQ-ASSETS-005).

### Changed

- `cms_modal_controller.js` and `cms_modal_controller.iife.js` are now minified like the other bundle scripts: the logger doc block (about 4.5 KB per file) no longer ships (audit ZAI-4). Behaviour is unchanged.
- The 2.4.0 console line example below uses a generic build label.

## [2.4.0] - 2026-11-23

### Changed

- Demo: runs in UiKit's demo platform shell (`nowo-tech/ui-kit-bundle` ^2.60); the demo's own header is gone and the pages use the shell page headers and section cards. Demo only, no bundle change.
- Requires `nowo-tech/transaction-doctrine` ^1.8.1 (fixes GHSA-9wh3-m3m5-jffx and GHSA-65w2-9r4h-848g).

### Added

- **Console**: `cms_modal_controller.js` and `cms_modal_controller.iife.js` logs one line on load, `📦 [page-layout-kit] script loaded, build: <build date> <build time> UTC`, with the house `createBundleLogger`. The build time is read from the committed `build-info.json` (`{sourceHash, builtAt}`): it is reused while the sources are unchanged and renewed only when they change, so rebuilding unchanged sources never rewrites the committed assets (no wall-clock stamp, no user data). Quiet switch: `<html data-nowo-console="quiet">` or `globalThis.NOWO_CONSOLE = 'quiet'` prints nothing; the default is unchanged.

## [2.3.0] - 2026-11-18

### Added

- Concurrency (REQ-RUNTIME-003): `conflict_response.status` (409 default, or 503) and `conflict_response.retry_after`. A deadlock, lock wait timeout or serialization failure on the bundle's admin routes answers 409 with `X-Conflict-Code: CONFLICT_001` and `Retry-After` when nothing was committed, or `CONFLICT_002` without `Retry-After` when part of the request may be (transaction-doctrine's request mark, and a commit ledger of the bundle's connection). Unset, the options follow nowo-tech/transaction-doctrine's `conflict_response`.
- Two editors adding the same missing block translation at once answer 409 with `X-Error-Code: PAGE_LAYOUT_CONCURRENT_EDIT` (a domain code, never a `CONFLICT_*` code) instead of a 500.
- `docs/CONCURRENCY.md`: write paths, codes, host options, residual risks.
- CI job "Real databases (MySQL 8.4, MariaDB 11.4, PostgreSQL 16)" with two-connection race tests (admin reorder against the migrator both ways, two reorders, two migrations, `CONFLICT_002` after a committed unit, duplicate translation); `make test-with-db` runs them locally.

### Changed

- The layout reorder is one write unit of nowo-tech/transaction-doctrine's runner: the page's entries are locked `FOR UPDATE` in id order and read again, so the submitted order replaces the committed one whole (two admins never mix their orders).
- `nowo:page-layout:migrate --force` replaces the layout and the blocks of `home` and `contact` only; layouts of other pages are kept (it deleted every layout entry and every block before).
- Without `--force` the migration builds each page that has no layout yet, so a run stopped between two pages is completed by running it again (it did nothing as soon as `home` had a layout). `PageBlocksMigratedEvent::$pageKeys` lists the pages actually built.
- The migration command answers a lock conflict, or another migration running at the same time, with an error and exit code 1 instead of an exception.
- Requires `nowo-tech/transaction-doctrine` `^1.6` and `nowo-tech/transaction-contract` `^1.0`.

- Demo: the shell is UiKit's admin layout with the UiKit masthead and flashes (no Bootstrap or icon CDN, no global token overrides), the pages use UiKit classes, `demo/symfony8/composer.json` requires `nowo-tech/ui-kit-bundle` ^2.53 (REQ-DEMO-014).
- Demo: the login form is a FormKit form (profile `demo`) (REQ-DEMO-015).

### Fixed

- The page block migration flushed several times with no enclosing transaction: a failure left a half-built page (blocks without layout entries, or a layout wiped by `--force` with nothing in its place). Each page is now one write unit that commits whole or not at all.
- Two migrations started at once on empty pages both built them (duplicate layouts). A named lock of the bundle's connection (MySQL / MariaDB `GET_LOCK`, PostgreSQL advisory lock, never waiting) now refuses the second one with nothing changed.
- A lock conflict on the admin routes answered a 500.

### Documentation

- Spec Kit baseline: `code-inventory.md` maps all 139 `src/` files again (the 2.2 outbox, write events, entity-manager isolation, UI page contract and asset build outputs were missing; the stale `cms_modal_controller.ts` path is fixed) and `spec.md` gains `FR-ORM-003` and `FR-EVT-001` (REQ-SPECKIT-001/003).

## [2.2.1] - 2026-11-13

### Fixed

- DoctrineBundle 3.4: bundle entities resolved to the default manager when a dedicated manager is configured.
  DoctrineBundle 3.4 `auto_discover_entities` (on by default for a manager without `mappings` and `auto_mapping`, with
  `ContainerBuilder::findTaggedResourceIds()` and doctrine/orm 3.6+) gives that manager's metadata driver chain a
  default attribute driver, which claims every `#[ORM\Entity]` class. With `doctrine.entity_manager` set,
  `getManagerForClass()` then answered the host's default manager, and the bundle repositories (and any host
  `EntityType`, `UniqueEntity` or `MapEntity` on the entities) queried its database. `PageLayoutEntityManagerPass` now
  also registers a driver that maps nothing for the bundle entity namespace on every other manager
  (`ExcludedEntityNamespaceDriver`, first in the chain, only the public `addDriver()` of the
  `doctrine.orm.<manager>_metadata_driver` chain), so the entities resolve to the configured manager on DoctrineBundle
  2.x, 3.3 and 3.4+. Without the option nothing changes. Affected in practice: 2.2.0 to 2.2.0 (the only release with
  `doctrine.entity_manager`; it allows `doctrine/doctrine-bundle` `^3.0`) with DoctrineBundle 3.4.0 or later.

## [2.2.0] - 2026-11-11

Admin, migrator and loader use the manager that maps the bundle entities (or a dedicated doctrine.entity_manager); layout events with IDs only after the outermost commit; recovery never resets the host's default manager. See [UPGRADING](https://github.com/nowo-tech/PageLayoutKitBundle/blob/v2.2.0/docs/UPGRADING.md#to-220).

### Added

- `doctrine.entity_manager` (default `null`): the Doctrine entity manager that maps the bundle entities. When set, the
  entities are mapped on that manager ONLY (`PageLayoutEntityManagerPass` removes them from every other manager,
  including an `auto_mapping: true` default), every bundle read and write uses it (admin, migrator, batch SQL loader),
  and the build fails with a clear message when the manager does not exist or does not map the entities.
- ID-only write events in `Nowo\PageLayoutKitBundle\Event`, dispatched after the real commit (never inside a flush or
  an open transaction, never for a rolled-back write: `AfterCommitMiddleware` on the bundle connection and a
  per-transaction outbox drop the events of a rolled-back transaction or savepoint): `PageLayoutChangedEvent` (page key + entry IDs in the new order), `PageBlockUpdatedEvent`
  (block type, block ID, locale), `PageBlocksMigratedEvent` (page keys, forced).
- `PageLayoutProviderInterface` (implemented by `PageBlockProvider`, autowirable): `getLayout()`, `pageMeta()`,
  `hasLayout()`.
- `PageLayoutPendingEventsInterface` (`dispatchPending()`, `countPending()`) for hosts that wrap bundle writes in their
  own transaction.
- CI runs `composer igor` (worker-state audit, REQ-CS-008).

### Changed

- Rule 6: the admin controllers, `PageBlockMigrator` and `PageBlockSqlRepository` used the autowired *default* entity
  manager; they now use the manager that maps the bundle entities (`doctrine.entity_manager`, else
  `getManagerForClass()`), which is still the default one in a standard host.
- `PageLayoutKitEntityManagerRecoverySubscriber` resets and clears only the bundle's OWN manager
  (`doctrine.entity_manager` when it is not the host's `default_entity_manager`): reset at the next request / message when a failed write closed it, cleared at the end
  of every request, message and command. Without the option it no longer resets the host manager that maps
  `PageLayoutEntry` (the host default one); that is the host's job (DoctrineBundle `kernel.reset`).

## [2.1.1] - 2026-10-30

Security: Bundle routes are opt-in again: controllers are no longer autoconfigured, so a host's routing.controllers import does not expose them (REQ-SF-004 rule 7). See [UPGRADING](UPGRADING.md#to-211).

### Fixed

- **Bundle routes registered without being imported (REQ-SF-004 rule 7):** on Symfony >= 7.3 the `#[Route]` admin controllers were autoconfigured with the `routing.controller` tag, so a host whose `config/routes.yaml` has the default `controllers: { resource: routing.controllers }` got `admin_page_layout` and `admin_page_blocks_*` even when it never imported `@NowoPageLayoutKitBundle/Resources/config/routing.yaml` (still behind the admin access check). The controllers are no longer autoconfigured (`autoconfigure: false`, explicit `controller.service_arguments` + `container.service_subscriber`); the routes exist only where the host imports `routing.yaml`. Regression test with a kernel that only loads `routing.controllers`.

## [2.1.0] - 2026-10-30

PageLayoutKit: UiKit page contract for the admin pages (form/show scaffolds, UiKit dialog modal, no CDN); 2.0 layouts via a deprecated bridge See [UPGRADING](UPGRADING.md#to-210).

UiKit page contract (REQ-UI-003) for the admin pages, BC-safe: the 2.0 layout, globals and options are deprecated,
not removed. See [UPGRADING](UPGRADING.md#unreleased).

### Added

- `Nowo\PageLayoutKitBundle\Ui\PageLayoutKitPages`: builds the UiKit view models of the admin pages, resolves their
  layout (`web_ui.layout_template`, null = `nowo_ui_kit.layouts.admin`) and the per-page template overrides.
- `web_ui.templates` (`layout_index`, `block_edit`): per-page template overrides; unknown ids fail the compilation.
- `admin/_legacy_layout.html.twig`: deprecated bridge that wraps a 2.0 host layout (`{% block admin %}`).
- Page contract test (`tests/Integration/Contract/PageContractTest.php`, UiKit `PageContractTestCase`).
- Translation key `admin.blocks.edit.page` (de, en, es, fr, it, nl, pt).

### Changed

- **Template contract:** the reorder screen extends the UiKit form scaffold (entries table through the UiKit `table`
  partial, row action Edit, empty state through the `empty` partial, no form when the page has no entries) and the
  block page the show scaffold (type, id, page key; "View page" action and back link in the page header). Both read
  theme slots only (no framework utility classes) and their titles are translated (`admin.layout.title`).
- `web_ui.layout_template` defaults to `null` (= `nowo_ui_kit.layouts.admin`); the 2.0 default
  `@NowoPageLayoutKitBundle/admin/layout.html.twig` is normalised to `null`.
- `admin/layout.html.twig` no longer loads Bootstrap from a CDN nor prints its own `<html>`: it extends the UiKit admin
  layout and maps `title` / `page_title` / `admin` into the canonical blocks (for copies of 2.0 pages).
- `cms/modal_shell.html.twig` is the UiKit `dialog` partial (native `<dialog id="cms-modal">`, same `cms-modal`
  targets and labels) and loads UiKit's `dialog` and `tabs` runtimes; `cms_modal_controller.ts` opens it with
  `showModal()`, resets it on the dialog `close` event and still drives a 2.0 `<div hidden>` shell (rebuilt with Vite).
- The default FormKit profile `page_layout_kit` is theme-neutral (`attr.class: nowo-ui-input`, no `row_attr`).
- Requires `nowo-tech/ui-kit-bundle` `^2.17.2` (was `^2.5.1`).

### Deprecated

- `web_ui.css_framework` (the pages use `nowo_ui_kit.css_framework`; default now `null`), the Twig globals
  `nowo_page_layout_kit_layout` and `nowo_page_layout_kit_css_framework`, `admin/layout.html.twig` and 2.0 layouts
  without the UiKit canonical blocks (bridged with a deprecation). Removal planned for 3.0, together with the
  `nowo_page_layout_kit_can_edit` global (deprecated since 1.x).

## [2.0.0] - 2026-10-30

PageLayoutKit 2.0.0: UiKit page contract (BC break), SEC-004 BJ: html-sanitizer allowlist, strip no decode, same-host Referer redirect, service strategy fail-closed, export-ignore See [UPGRADING](UPGRADING.md#to-200).

Security: stored XSS bypasses of the `allowlist` and `strip` sanitizers fixed (M1, M2), same-host post-save redirect, `strategy: service` requires a service. Breaking: the deprecated static `PageLocales` binding is removed (inject the service); the inline CMS modal controller is built with pnpm + Vite into `src/Resources/public/js/`. See [UPGRADING](UPGRADING.md#unreleased).

### Security

Independent AI security review 2026-10-30 (monorepo `BUNDLES_SECURITY_ANALYSIS.md`, Appendix BJ).

- **M1 (Medium, CWE-79) — `allowlist` sanitizer bypasses (affects 1.0.3–1.9.0; opt-in in 1.0.3–1.1.1, default strategy since 1.2.0).**
  `AllowlistPageLayoutHtmlSanitizer` let through `<section><img src=x onerror=…></section>` (children of unwrapped
  elements were moved up but never sanitized, at any nesting depth), `<iframe src="javascript://www.youtube.com/%0a…">`
  (host-only check), `<!--><img … onerror=…>-->` (comments kept; libxml's HTML4 parser disagrees with browsers) and
  raw-text `<style>` content. It is now built on **symfony/html-sanitizer** (new dependency) with the HTML5 parser
  and the same allowlist: only element and text nodes survive, every text node and attribute is re-encoded,
  structural elements are unwrapped with sanitized children, `script` / `style` / `template` / `noscript` /
  `textarea` / `xmp` / `svg` / `math` / forms / unknown elements are dropped with their content, links stay
  `http(s)` / `mailto` / root-relative, images `http(s)` / root-relative, and iframes need `https://` on an
  allowlisted host with `allow` reduced to player permissions (`PageLayoutUrlAttributeSanitizer`). The output is
  canonical HTML (`<br />`, attribute values entity-encoded). Stored content is re-sanitized at render.
- **M2 (Medium, CWE-116) — `strip` strategy revived encoded markup (1.0.3+).** `StripPageLayoutHtmlSanitizer`
  decoded entities after `strip_tags()`, so `&amp;lt;img src=x onerror=…&amp;gt;` became a live tag after the
  render-time pass. It now returns `strip_tags()` output HTML-escaped (existing entities kept, never decoded).
- **N1 (Low) — URL parser differentials.** `symfony/html-sanitizer` is required at `^7.4.12 || ^8.0.12` (before
  CVE-2026-45066 `https://evil.tld\@www.youtube.com/` passed the iframe host check while browsers load `evil.tld`),
  and `PageLayoutUrlAttributeSanitizer` itself refuses URLs with `\`, ASCII control / whitespace characters or
  userinfo (`@`) in the authority.
- **N2 — double encoding in escaped contexts.** Card / list item bodies are plain text printed with Twig
  auto-escaping; `PageBlockProvider` no longer HTML-sanitizes them (they showed `Don&#039;t`). The `pageMeta()`
  description fallback (contact header body) is now plain text (tags stripped, entities decoded once) for an
  escaped `<meta>` attribute.
- **L1 — open redirect after saving a block.** `PageBlockEditController::update()` follows the `Referer` only when it
  is root-relative or has the request's scheme + host + port; otherwise it redirects to the first public page.
- **L2 — `html.sanitize.strategy: service` without `html.sanitize.service`** silently disabled sanitizing; the
  container now refuses to compile, and a hand-built `PageLayoutProtection` falls back to the allowlist sanitizer.
- **L3 — dist archives** shipped tests, demo (with demo credentials), specs and tooling: `.gitattributes` now
  `export-ignore`s them.
- **Info:** the `cms/faq_*`, `cms/item_*` and `cms/seo_edit_button` templates use the access checker
  (`nowo_page_layout_kit_can_edit()`) instead of `is_granted('ROLE_EDITOR')`; the CMS modal controller
  `encodeURIComponent`-encodes values interpolated into URL templates (rebuilt with Vite); `admin_page_layout` only
  accepts GET and POST; the demo binds `127.0.0.1` only.

### Removed

- **Static `PageLocales` accessors** (deprecated since 1.1.0): `PageLocales::bind()`, `PageLocales::default()`,
  `PageLocales::all()` and the binding in `NowoPageLayoutKitBundle::boot()` (the bundle no longer overrides `boot()`).
  `PageLocales` is now a `final readonly` service with only `getDefault()` / `getAll()`, so no locale state lives in a
  static property across FrankenPHP worker requests. PHPStan runs with `ignoreErrors: []` (the
  `frankenphp.worker.noMutableStaticProperty` exception is gone).

### Changed

- **`PageLocales` is a required argument** everywhere it used to be an optional fallback:
  `TranslatableBlockTrait::getTranslationOrFallback(string $locale, PageLocales $pageLocales)`,
  `ensureTranslations(PageLocales $pageLocales)`, every block entity / item `toArray(string $locale, PageLocales $pageLocales)`,
  and the constructors of `PageBlockSqlRepository`, `PageBlockEditController`, `PageCardsBlockInlineModalType` and
  `PageListBlockInlineModalType`. `PageBlockMigrator` now takes it as the third argument, before the optional legacy
  content provider. Service wiring is unchanged for hosts that use the bundle's container definitions.
- **Inline CMS modal controller build (REQ-ASSETS-001):** the TypeScript source moved to
  `src/Resources/assets/src/cms_modal_controller.ts` and is built with pnpm + Vite (`make assets`) into
  `src/Resources/public/js/cms_modal_controller.js` (ES module, `@hotwired/stimulus` external) and
  `cms_modal_controller.iife.js` (IIFE over the Stimulus UMD global, exposes `window.NowoPageLayoutKitCmsModalController`).
  The successful-save reload moved to a `reloadPage()` method; behaviour is unchanged.

### Added

- Vitest suite for the controller (jsdom, 100% statements / branches / functions / lines gate), `make test-ts`
  printing the global TS percentage (`.scripts/ts-coverage-percent.sh`), a CI `frontend` job (typecheck, coverage,
  build, committed build up to date) and Node + pnpm in the development image.

### Documentation

- `docs/SECURITY.md`: threat model (XSS, open redirect), guard by controller class, allowlist policy table and the
  2026-10-30 REQ-SEC-004 record (Pass (good) / Low, Appendix BJ).
- `docs/USAGE.md` Twig overrides (REQ-TWIG-001): freeze rule, upgrade-safe alternatives, recovery after a freeze,
  override procedure and the full table of overridable `<subpath>` values.

## [1.9.0] - 2026-10-28

Security: allow_unauthenticated is refused in production (prod or non-debug kernels). See [UPGRADING](UPGRADING.md#to-190).

### Security

- **`allow_unauthenticated` refused in production.** The switch opens the layout admin to anonymous users; the
  container now refuses to compile with it in the `prod` environment or in any non-debug kernel outside `test*`
  environments (as ContactFormBundle).

[1.9.0]: https://github.com/nowo-tech/PageLayoutKitBundle/releases/tag/v1.9.0

## [1.8.1] - 2026-10-28

Security: the admin controllers are guarded by class, so a route name_prefix no longer bypasses the access check. See [UPGRADING](UPGRADING.md#to-181).

### Security

- **Admin guard no longer depends on route names.** `PageLayoutKitAdminAccessSubscriber` only checked routes whose
  name starts with `admin_page_layout` / `admin_page_blocks`; importing the bundle routes with a `name_prefix:` (or
  renaming them) served the layout admin and block edit endpoints without the access check. The bundle's admin
  controllers are now guarded by class, and the route-name prefixes still apply.

[1.8.1]: https://github.com/nowo-tech/PageLayoutKitBundle/releases/tag/v1.8.1

## [1.8.0] - 2026-10-28

Security: empty access_roles deny instead of granting everyone; CSRF fails closed without form CSRF protection. See [UPGRADING](UPGRADING.md#to-180).

### Security

- **Empty role list denies (P1):** `ConfigurablePageLayoutKitAccessChecker` returned `true` for `security.access_roles: []`,
  opening the layout admin and block edit endpoints to every user reaching them. An empty list now grants nothing, and
  `NowoPageLayoutKitExtension` throws a `LogicException` at compile time when `access_roles` is empty while
  `allow_unauthenticated` is `false` and no `access_checker` is set.
- **CSRF fails closed (P2):** new `CsrfProtectionPass` refuses to compile without `security.csrf.token_manager` and
  `form.type_extension.csrf`, or with `framework.form.csrf_protection: false`. Before, block reorder and block edit
  accepted forged POSTs on such hosts. `symfony/security-csrf` is now a required dependency.
  See [UPGRADING](UPGRADING.md#unreleased).

[1.8.0]: https://github.com/nowo-tech/PageLayoutKitBundle/releases/tag/v1.8.0

## [1.7.0] - 2026-10-22

Dependency refresh, logged legacy page-block migration (psr/log), demo login via Symfony form and raw-form release gate. See [UPGRADING](UPGRADING.md#to-170).

### Changed

- Dependencies refreshed (Composer and pnpm/npm lock files of the bundle and its demos, campaign 2026-10-19).
- `.php-cs-fixer.dist.php`: `new ParallelConfig(2)` (REQ-CS-001).
- `nowo:page-layout:migrate` logs start, result and failure through an optional PSR-3 logger (`psr/log` is now required); `docs/SECURITY.md` documents what is and is not logged; PSR-3 adopted in `docs/PSR.md` (REQ-OBS-001, REQ-SEC-001).
- Demo login renders through a Symfony form (`_username` / `_password` / `_csrf_token` for `form_login`), and `release-check` now runs `check-no-raw-html-form` (REQ-TWIG-005, REQ-MAKE-002, REQ-DEMO-001).
- README publishes the measured coverage (REQ-TEST-007); the co-author check accepts git worktrees.

[1.7.0]: https://github.com/nowo-tech/PageLayoutKitBundle/releases/tag/v1.7.0

## [1.6.1] - 2026-10-20

Documentation: wave-1 REQ compliance (README, CONTRIBUTING, issue templates, Spec Kit inventory). See [UPGRADING](UPGRADING.md#to-161).

### Changed

- Documentation: wave-1 REQ compliance — README standard badges (Symfony 7.4 | 8.0 | 8.1+, stars image, Coverage) and documentation list order, canonical FrankenPHP claim line, CONTRIBUTING Cursor Agent settings and post-release-commit trailer check, canonical issue templates, tailored Spec Kit constitution, demo `.env.example` comments, SPEC-DRIVEN-DEVELOPMENT relationship to Engram, doc TOCs, Spec Kit inventory refresh (117/117).

[1.6.1]: https://github.com/nowo-tech/PageLayoutKitBundle/releases/tag/v1.6.1

## [1.6.0] - 2026-10-19

Block edit modal translations use FormKit 2.13 locale_tabs through the UiKit 2.5 partial; CKEditor remounts on nowo-ui:tabs:change and hosts no longer need a locale-tabs Stimulus controller; requires FormKit ^2.13 and UiKit ^2.5.1. See [UPGRADING](UPGRADING.md#to-160).

### Changed

- **Block edit modal translations** render through FormKit 2.13 `locale_tabs` (mode `entries`) and UiKit 2.5's
  `locale_tabs` partial instead of the bundle's own `admin/_locale_tabs.html.twig` and a host-provided Stimulus
  `locale-tabs` controller: default locale (`nowo_page_layout_kit.default_locale`) first and marked `★` / `*`, the
  locale child a hidden input, WAI-ARIA tabs with arrow / Home / End keys, invalid tabs marked `!` and opened first,
  `aria-invalid` on invalid widgets, theme slots `tabs` / `tab` / `tab_active` / `tab_panel`. Translation entries use
  `error_bubbling: false`. Tab names keep the bundle's `locale.<code>` labels.
- `cms_modal_controller.ts` remounts CKEditor in the panel a tab opens on `nowo-ui:tabs:change` (`detail.panel`)
  instead of `locale-tabs:changed`; the open panel is the one with `data-active`.
- `cms/modal_shell.html.twig` loads UiKit's tabs runtime (`nowo-ui-tabs.js`, through the UiKit `scripts` partial) and
  `admin/layout.html.twig` loads the UiKit runtimes, so hosts need no tabs controller.
- The default-locale panel no longer forces `required` on every field; each field keeps its own `required`.
- Requires `nowo-tech/form-kit-bundle ^2.13` and `nowo-tech/ui-kit-bundle ^2.5.1` (UiKit 1.x is no longer supported).

### Removed

- `@NowoPageLayoutKitBundle/admin/_locale_tabs.html.twig`, its `admin.locale_tabs.label` translation key and the
  dependency on a host Stimulus `locale-tabs` controller.

[1.6.0]: https://github.com/nowo-tech/PageLayoutKitBundle/releases/tag/v1.6.0

## [1.5.1] - 2026-10-18

Allows nowo-tech/ui-kit-bundle 2.x (^1.4 || ^2.2) so hosts can move to UiKit 2.2. See [UPGRADING](UPGRADING.md#to-151).

### Changed

- Allows nowo-tech/ui-kit-bundle 2.x (`^1.4 || ^2.2`); the dev lock and the demo lock use 2.2.0. Templates are unchanged (compatibility release). With UiKit 2.x `nowo-ui.css` ships in `@layer nowo-ui`, so unlayered host/framework CSS wins equal-specificity conflicts with kit rules in the admin pages; to keep the 1.x cascade, override the admin layout `stylesheets` block and link `css/nowo-ui.unlayered.css` (UiKit 2.x only).

[1.5.1]: https://github.com/nowo-tech/PageLayoutKitBundle/releases/tag/v1.5.1

## [1.5.0] - 2026-10-13

### Fixed

- **Translations:** the layout reorder form no longer shows the raw key `page_layout_reorder.rows.help` (visible when a page has no blocks), and the block edit modals (hero, text, CTA, compare, cards, list) no longer show raw `page_*_block_edit.*.label` / `.help` / `.placeholder` keys. `AbstractPageLayoutFormType` now renders help / placeholder only when a field passes them explicitly, translations collections render without a label (they are shown as locale tabs), and the field labels plus the cards/list items help ship in all seven locales. New regression test renders every bundle form and checks each label / help / placeholder key against every catalogue.
- **Block edit modal:** `admin/_modal_form.html.twig` (and `admin/blocks/_modal_form.html.twig`) included the host templates `components/admin/_locale_tabs.html.twig` and `form/auth_theme.html.twig`, so the modal failed with a Twig `LoaderError` in hosts that do not ship them, and it required the optional CKEditor 5 bundle's form theme. It now uses the bundle's own `@NowoPageLayoutKitBundle/admin/_locale_tabs.html.twig` (now in the `NowoPageLayoutKitBundle` domain, with `admin.locale_tabs.label` and `locale.<code>` names in all seven locales; unknown codes fall back to the bare code) and only the form themes of optional bundles that are installed (new Twig function `nowo_page_layout_kit_modal_form_themes()`), on top of the host's `twig.form_themes`. Hosts still customise both templates through `templates/bundles/NowoPageLayoutKitBundle/`. A regression test renders the modal with bundle templates only.

[1.5.0]: https://github.com/nowo-tech/PageLayoutKitBundle/releases/tag/v1.5.0

## [1.4.0] - 2026-10-13

### Fixed

- Block edit page (`admin/blocks/edit_stub.html.twig`): no more hard-coded Spanish strings or `pageKey: 'home'` link. The page now extends the configured `web_ui.layout_template` (it extended a host `admin/layout.html.twig`), uses the new `admin.blocks.edit.lead` / `admin.blocks.edit.back_to_layout` keys in all 7 locales, links back to the layout of the page that contains the block (first configured page as fallback) and shows a "View page" link through `PublicPageUrlResolver` when the host routes that page.
- Translations: de/fr/it/nl/pt had English placeholder values for most `admin.layout.*` / `admin.action.*` / `admin.flash.*` keys; they are now real translations. A key/placeholder parity test guards all locales.
- Admin templates passed the CSS framework as the `size` argument of the UI Kit `ui.btn()` macro; buttons now get the framework classes.

[1.4.0]: https://github.com/nowo-tech/PageLayoutKitBundle/releases/tag/v1.4.0

## [1.3.0] - 2026-10-13

### Added

- `web_ui.page_routes` (pageKey => route name) for the admin "View page" link and the post-save redirect; unmapped page keys try a route named like the key.

### Fixed

- Native SQL in `PageBlockSqlRepository` now reads table names from Doctrine metadata, so `doctrine.table_prefix` no longer breaks public page rendering ("no such table content_page_*").
- The layout admin and block save no longer require a host route named `home` (500 before): the "View page" link is hidden when no route resolves, and saving without a `Referer` redirects to the first resolvable public page or back to the layout admin.
- Unknown `{type}` in `/admin/page-blocks/{type}/{id}` routes returns 404 instead of a 500 (`PageBlockType::tryFrom`).
- Admin flash messages ("Block updated.", "Order updated.") and the block edit page title are translated (7 locales) instead of hard-coded Spanish/English.

[1.3.0]: https://github.com/nowo-tech/PageLayoutKitBundle/releases/tag/v1.3.0

## [1.2.1] - 2026-10-09

### Fixed

- `PageBlockMigrator`: block id lookups after `flush()` go through a guarded helper (PHPStan 2.3 `method.notFound`); behaviour unchanged.

### Dependencies

- Dependabot: `symfony/security-bundle` lockfile bump.
- Composer refresh: `nowo-tech/form-kit-bundle` 2.6.1, `nowo-tech/ui-kit-bundle` 1.9.1; dev tooling `phpstan/phpstan` 2.3.1, `phpstan/phpstan-symfony` 2.1.0, `rector/rector` 2.7.0.
- Demo: Symfony 8.1.8, `doctrine/orm` 3.7.4, `doctrine/dbal` 4.5.0, `twig/twig` 3.30.0; regenerated `config/reference.php`.

[1.2.1]: https://github.com/nowo-tech/PageLayoutKitBundle/releases/tag/v1.2.1

## [1.2.0] - 2026-09-28

### Security

- Default `html.sanitize.strategy` is **`allowlist`** (was `none`). Flex recipe ships allowlist at install time. Set `none` only for fully trusted staff editors.

### Changed

- **Doctrine ORM SortDirection:** replace string `'ASC'`/`'DESC'` in `#[ORM\OrderBy]` and QueryBuilder `orderBy`/`addOrderBy` with `SortDirection::Ascending`/`Descending` (doctrine/orm deprecation, https://github.com/doctrine/orm/issues/11313); require `doctrine/orm` `^3.7` where applicable.

## [1.1.1] - 2026-09-27

### Added

- **REQ-CS-008:** `igor-php/igor-php` (require-dev only), root `igor.json`, Composer/`Makefile` `igor` target, and `release-check` wiring for FrankenPHP worker-state audit.

### Changed

- **Worker safety (Igor):** justified `// @igor-ignore` annotations and/or `ResetInterface` / request-scoped fixes so `make igor` passes on package `src/`.

[1.2.0]: https://github.com/nowo-tech/PageLayoutKitBundle/releases/tag/v1.2.0
[1.1.1]: https://github.com/nowo-tech/PageLayoutKitBundle/releases/tag/v1.1.1

## [1.1.0] - 2026-09-24

FrankenPHP worker mode (kernel not reset / no `services_resetter`) compatibility.

### Added

- **Twig function `nowo_page_layout_kit_can_edit()`**, evaluated per call; `cms/edit_button.html.twig` uses it.
- **`PageLayoutKitEntityManagerRecoverySubscriber`:** resets the page layout entity manager at the start of a main request when a previous request closed it (FrankenPHP worker mode without `services_resetter`).
- **Docs:** `docs/FRANKENPHP-WORKER-AUDIT.md` (scenario A/B audit and remediation notes).
- **QA:** PHPStan FrankenPHP classic + worker rulesets in `phpstan.neon.dist` (`nowo-tech/phpstan-frankenphp`).

### Changed

- **`PageBlockProvider`:** the layout memo is keyed by the current main request (`WeakMap`), so it never outlives the request even when `reset()` is not called; nothing is memoized without a request (CLI).
- **`PageLayoutEntryRepository::findEnabledByPageKey()`** and admin block loaders (`findWithTranslations` / `findWithItemsAndTranslations`) refresh from the database (`HINT_REFRESH`), so a long-lived identity map cannot serve stale layout or block data.
- **Make:** `test-coverage` preserves PHPUnit exit status when teeing coverage output (avoids green `release-check` on failing tests).

### Deprecated

- Twig global `nowo_page_layout_kit_can_edit` (frozen per Twig environment in worker mode without reset, and on Twig < 3.14 even with reset).
- **`PageLocales::bind()`, `PageLocales::default()` and `PageLocales::all()`** are deprecated since 1.1.0 (static binding, removed in 2.0). Inject the `PageLocales` service and use `getDefault()` / `getAll()`. `PageBlockSqlRepository`, `PageBlockMigrator`, `PageBlockEditController`, `PageCardsBlockInlineModalType` and `PageListBlockInlineModalType` accept an optional trailing `?PageLocales $pageLocales` argument (wired by the bundle); `TranslatableBlockTrait::getTranslationOrFallback()` / `ensureTranslations()` and the block entities' `toArray()` accept an optional trailing `?PageLocales`. Without it they fall back to the static binding, which `NowoPageLayoutKitBundle::boot()` still sets for third-party callers; bundle code always passes the injected service.

### Fixed

- Worker-mode issues W-01…W-03 from `docs/FRANKENPHP-WORKER-AUDIT.md`.
- Fixed PHPStan findings in `src/` and `tests/` (level 8); the two `PageLocales` static-binding worker findings (`frankenphp.worker.noMutableStaticProperty`) remain by design until the static API is removed in 2.0.

[1.1.0]: https://github.com/nowo-tech/PageLayoutKitBundle/releases/tag/v1.1.0

## [1.0.6] - 2026-09-07

### Changed

- **Dependency:** bump `symfony/security-bundle` in the Symfony group (lock refresh).
- **Style:** PHP CS Fixer alignment.

### Notes

- **No API or configuration changes** for integrators.

[1.0.6]: https://github.com/nowo-tech/PageLayoutKitBundle/releases/tag/v1.0.6

## [1.0.5] - 2026-08-24

### Changed

- **Demos:** MySQL env policy in FrankenPHP stack (REQ-DEMO-011).
- **Docs:** PHP-FIG PSR evaluation (REQ-CS-007).
- **Style:** PHP CS Fixer alignment.

### Notes

- **No API or configuration changes** for integrators unless noted above.

[1.0.5]: https://github.com/nowo-tech/PageLayoutKitBundle/releases/tag/v1.0.5

## [1.0.4] - 2026-08-19

Security patch: HTML sanitization for CMS block content and CI hardening.

### Security

- **`html.sanitize`:** configurable strategy (`none`, `strip`, `allowlist`, `service`) with Doctrine subscriber on persist and sanitization at public render time via `PageBlockProvider`.
- **Flex recipe:** `when@prod` defaults to `allowlist` for production hosts.
- **CI:** run `composer audit --locked` after dependency install (REQ-SEC / P3).

### Changed

- **Tests:** 100% PHP coverage for the HTML sanitize stack (`AllowlistPageLayoutHtmlSanitizer`, subscriber, protection wiring).

## [1.0.2] - 2026-08-19

### Fixed

- **Admin reorder:** map `CollectionType::class` to the FormKit `collection` alias in `AbstractPageLayoutFormType::addWithDefaults`, so `PageLayoutReorderType` resolves correctly at runtime.

### Changed

- **CI:** workflow comments now describe the **≥99%** element-coverage gate (no threshold change).
- **Tests:** Rector-aligned class-name references in unit tests (`StringClassNameToClassConstantRector`).

## [1.0.1] - 2026-08-19

### Fixed

- **Demo:** register the `app_logout` route (`/logout`) required by `security.yaml` and `demo/symfony8/templates/base.html.twig`.

### Documentation

- [INSTALLATION.md](INSTALLATION.md) — PHP requirement aligned with `composer.json` (**8.4+**, not 8.2).
- [README.md](../README.md) — coverage badge and QA table reflect the CI gate (**≥99%**).
- [DEMO-FRANKENPHP.md](DEMO-FRANKENPHP.md) — correct demo routes, form login (`admin` / `admin`), and `/login` / `/logout`.
- [USAGE.md](USAGE.md) — document admin reorder as a Symfony Form collection (`PageLayoutReorderType`).
- [UPGRADING.md](UPGRADING.md) — add `1.0.1` notes.

## [1.0.0] - 2026-08-19

Initial public release of **Page Layout Kit Bundle** (`nowo-tech/page-layout-kit-bundle`).

### Added

- Reusable Symfony page compositor for ordered typed blocks: `hero`, `text`, `cards`, `list`, `cta`, `compare`
- Admin reorder UI for configured page keys such as `home` and `contact`
- Inline CMS modal editing endpoints for supported block types
- Doctrine entities, repositories, and SQL batch loading for public block rendering
- Locale-aware content fallback with default `es` and shipped `es` / `en` configuration defaults
- Public rendering services: `PageBlockProvider`, `PageBlockView`, `PageBlockRegistry`
- Legacy fallback plus `nowo:page-layout:migrate` to convert older page content into typed blocks
- Configurable security: `access_roles`, `access_checker`, `allow_unauthenticated`
- Configurable admin shell: `layout_template`, `css_framework`
- Optional Doctrine `table_prefix`
- Symfony Flex recipe and FrankenPHP demo (`demo/symfony8`, default port `8127`)
- Integrator documentation and Spec Kit baseline

### Changed

- Admin reorder uses `PageLayoutReorderType` and row form types with CSRF (REQ-TWIG-005); no raw HTML position inputs
- CI matrix: PHP **8.4** / **8.5**, Symfony **7.4** / **8.0** / **8.1**; coverage gate **≥99%**
- Removed inline `"version"` from `composer.json` (Packagist resolves versions from tags)

### Security

- Default editor role guard: `ROLE_EDITOR`
- Symfony Security required by default when `allow_unauthenticated` is `false`
- CSRF-protected reorder and update flows
- Inline CMS visibility tied to the access checker through Twig globals
