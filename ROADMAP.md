# Foliant — Roadmap (post-Alpha)

**Создан:** 2026-06-01, после merge PR #70–#96 (Phase 1 ≈ feature-complete).
**Базовый контракт:** один PR → draft → merge → следующий от свежего main.
**Параллелить можно только pure-application/engine/docs треки, не трогающие
`MainWindow.xaml(.cs)` и `Strings*.resx`.**

> Этот документ — **operational** roadmap для треков и PR'ов. Стратегические
> решения и фазы — в [`PROJECT_BOARD.md`](PROJECT_BOARD.md). Детальный план
> и контракт качества кода — в [`IMPLEMENTATION_PLAN.md`](IMPLEMENTATION_PLAN.md).
> Оставшиеся хвосты Phase 1 — в [`PHASE1_REMAINING.md`](PHASE1_REMAINING.md).

---

## Статус-снимок (после #143 на main, 2026-06-08)

- **Phase 1 (Alpha):** 12/13 спринтов ✅, 1/13 🟡 (S8 OCR golden-corpus — Windows-gated).
- **Q-F фичи:** 24 ✅ (Phase 1) **+ Phase-2 merged**: Q-F26 PAdES-B (#103), Q-F32 redaction (#102/#110), Q-F8 OCG layers (#119/#120), Q-F17 11/11 native annots (#111), **/Info metadata editing (#122/#124)**, **/Outlines writer + export (#123/#125)**, **open password-protected PDF (#126)**, **Print Ctrl+P (#128)**, **page labels /PageLabels (#129/#130)**, **Initial View /ViewerPreferences (#130)**, **embedded file attachments /EmbeddedFiles (#131)**, **insert pages from another PDF (#131)**, **XMP metadata /Metadata (#132)**, **JavaScript & actions sanitization (#132)**, **named destinations /Names/Dests (#133)**, **fonts listing (#133)**, **link annotations listing (#134)**, **custom /Info properties (#136)**, **OCG layer rename + delete (#136)**, **rich outline round-trip + viewer + rich export (#137)**, **output intents listing (#137)**. **+ Вектор 2 ЗАВЕРШЁН (визуальный рендер EPUB/FB2/MOBI):** фундамент `Foliant.Rendering.Html` (#138) → EPUB (#139) → FB2 + MOBI (#140) — все три рендерятся через общий `HtmlPaginator`; **+ EPUB/HTML linked-CSS author-каскад** (#144: `<style>` + `<link>` через `AngleSharp.Css`, селекторы/специфичность/`!important` поверх UA-defaults, `display:none`/`margin`/`rgb()`/`hsl()`). **+ Вектор 3 (quality):** preflight/структурный валидатор PDF (#141), malformed/hostile-PDF fuzz-корпус по всем read-сервисам (#142, 195 кейсов), fuzz-корпус EPUB/FB2/MOBI/Image + **фикс deep-DOM StackOverflow DoS** в `LayoutEngine` (#143). **+ hardening:** cycle-guard depth-limit на всех cos-обходчиках (`PdfCosLimits`, #134) + HTML-layout depth-guard (`LayoutEngine.MaxNestingDepth`, #143). **+ port+stub** (честный долг): Q-F-PdfA (#117), Q-F30/F31 write-side encryption (#118).
- **Тесты cross-platform layer** (CI-фильтр `Category!=Slow&!Integration&!E2E`, executed cases, реальный прогон `Foliant.CrossPlatform.slnf`):
  - Domain 285 / Application 407 / ViewModels 802 (target gates D90/A80/I70/V60 держатся).
  - Engines.Pdf 643 / Infrastructure 242 / Engines.Epub 51 / Fb2 55 / Mobi 32 / Image 23 / Ocr 25 / Rendering.Html 97.
  - Plugin.DjVu 23 / Tools.PerfCompare 6 / Tools.CheckCoverage 10.
  - **Итого (unit-фильтр): 2701 executed, 0 failed.**
- **Полный прогон вне unit-фильтра** (реально прогнан на Linux, не только в Windows-CI): Slow PDFium (Engines.Pdf 643→745, рендер/мутации через нативный `libpdfium.so` из nuget) + Slow DjVu (реальный DjVuLibre) + Integration (реальный SQLite FTS + disk-cache) + **новый E2E-набор `Foliant.E2E.Tests` (22, `Category=E2E`)** = **2850 executed, 0 failed, 1 skipped** (OCR golden — нужны модели). **E2E гоняет целые пайплайны через реальную композицию** (движки + use-cases + инфраструктура, без WPF): open→render→text-layer→index/search→edit(cos-roundtrip)→export(txt/docx)→annotate→reopen для PDF/EPUB/FB2/MOBI/Image/DjVu.
- **LOC:** ~38 000 в src/, 16 тестовых проектов.
- **Скрытых заглушек нет** — F-PdfA/F30 (write-side) stubs бросают `NotSupportedException` с явным маркером + документированным Phase 3 trajectory.

> **⚠️ Дрейф документов — рецидивирующий паттерн.** Планы систематически отстают
> от кода (выявлено 2026-06-02, повторно 2026-06-03 после #108–#120, и снова
> 2026-06-06 после #121–#128). **Правило:** перед планированием любой задачи —
> `grep`/чтение кода + `dotnet test` для цифр, не доверять статусу из планов
> (цифры выше — из реального прогона, не из памяти). `CHANGELOG.md` защищён
> `merge=union` (#107) — параллельные PR больше не конфликтуют по `[Unreleased]`
> (проверено многократным авто-rebase). Реальный остаток Phase 1 DoD — **только
> D1 (бинарные OCR-сканы) + E1 (Windows smoke/ISCC)**, оба не sandboxable.

---

## Trek 0 — Закрыть Phase 1 DoD (S14–S15)

**Цель:** тег `v0.1.0` с реальным perf-baseline и Windows smoke pass.

### S14 — «Alpha lock» (2 недели)

| # | Track | Файлы | Acceptance | Параллель |
|---|---|---|---|---|
| A5c | XFDF/FDF stamp-image-href round-trip | `XfdfAnnotationExporter`, `XfdfAnnotationImporter`, `FdfAnnotationExporter`, `FdfAnnotationImporter` + tests | Foliant → XFDF/FDF → Foliant сохраняет `Annotation.ImagePath` через `foliant:imagePath` custom-атрибут | ✅ pure Application |
| Honesty | Disclaimer EPUB/FB2/MOBI «text-only» | `README.md`, `docs/user-guide/ui-tour.md` | Пользователь понимает: 5 форматов open, но 3 из них read-only-через-text-layer (без визуального рендера) | ✅ pure docs |
| D1 | OCR golden-scan corpus | `tests/assets/ocr-scan-{ru,en}.png` + `.gt.txt` | `OcrCerIntegrationTests` на Windows — реальное assertion (CER рус ≤2 %, eng ≤1 %), не silent-skip | ⛔ требует Windows-стенд |
| Perf | S1/S3 baseline на Windows | `tests/Foliant.Performance/baseline.json` | Замеры p95 рендера, open 100-стр, search 10-docs, OCR-page, cold-start | ⛔ требует Windows-стенд |

### S15 — «Windows smoke + bugfix sweep» (2 недели)

| # | Track | Acceptance | Параллель |
|---|---|---|---|
| E1 | Manual smoke 11 annot tools + watermark/HF/crop/merge/form-fill/sig view + 5 форматов + RTL | По `tests/manual/RELEASE_SMOKE.md` ×2 машины (Win10 21H2 + Win11) | ⛔ Windows-only |
| Inst | ISCC × 3 tier + sign-binaries.ps1 end-to-end | Install/uninstall чистый на чистой VM | ⛔ Windows-only |
| BFix | Bugfix sweep всех находок smoke | Зелёный CI после правок | ⛔ зависит от smoke |
| Rel | Финализировать `v0.1.0` release-notes и GH Release | Tag pushed | ⛔ зависит от smoke |

---

## Trek 1 — Phase 2 (Beta), 3 параллельных потока

### Поток A — «Полнота альфы → почти-1.0» (4–5 спринтов)

| # | Что | Файлы | Сложность | Параллель |
|---|---|---|---|---|
| A2b | Line/Arrow/Polygon native `/Annots` embed | `PdfAnnotationSpec.cs`, `AnnotatedPdfExportService.cs` (PdfPig пост-процессинг) | Высокая | ✅ pure Engine |
| D6b | EPUB визуальный рендер (WebView2 → BGRA32 или AngleSharp+Skia) | `EpubDocument.RenderPageAsync`, новый renderer-компонент | Высокая | ✅ pure Engine |
| D8b | FB2/MOBI визуальный рендер (XML→HTML→bitmap) | `Fb2Document.RenderPageAsync`, `MobiDocument.RenderPageAsync` | Высокая | ✅ pure Engine |
| Sig-UX | Banner «требует ручной проверки» при `IsValid=false` | `SignaturesDialog.xaml`, `Strings*.resx` | Низкая | ⛔ MainWindow/Strings |
| Upd | E2E update notification через реальный GH Releases | `GitHubUpdateCheckService`, тесты | Низкая | ✅ pure Infrastructure |

### Поток B — Pro-фичи (6–8 спринтов, открывает монетизацию)

| # | Что | Файлы | Сложность | Параллель |
|---|---|---|---|---|
| F26 | Full PAdES B+T validation (cert chain + TSA + CRL/OCSP) | `PdfSignatureController.ValidateAsync`, новый `PadesValidator` | Очень высокая | ✅ pure Engine |
| F30 | AES-256 шифрование PDF + 8 permission-флагов | новый `PdfCryptoService`, через QPDF/raw cos-write | Высокая | ✅ pure Engine |
| F32 | Полное redaction (find-and-redact + physical removal) | новый `PdfRedactionService` | Высокая | ✅ pure Application/Engine |
| F-PdfA | PDF/A валидация через veraPDF | новый `PdfAValidationService` | Средняя | ✅ pure Application |

### Поток C — Inline-редактор (8–12 спринтов, **самый рискованный**)

| # | Что | Файлы | Сложность | Параллель |
|---|---|---|---|---|
| E1 | Простой text editor: замена одной строки on-the-spot | `PdfCommands`, `PdfCommandDispatcher`, `PdfDocumentEditor` + новые VM-команды | Очень высокая | ✅ pure Engine/VM (но конфликтует со старой Editing.cs) |
| E2 | Reflow в пределах одного абзаца (`/Tj` `/TJ` regen) | `Foliant.Pro.AdvancedEditor` (новый проект, закрытый) | Очень высокая | ✅ изолировано в Pro/ |
| F8 | OCG editing (layers add/remove/rename) | новый `PdfOcgService` | Средняя | ✅ pure Engine |

> ⚠️ Поток C съест все ресурсы соло-разработчика. Опции из reality-check
> (PROJECT_BOARD §0): либо изолировать в `pro/` с feature flag и feature-gate,
> либо найти 2-го разработчика, либо вычеркнуть до 2.0.

---

## Trek 2 — Стратегические решения (нужны до старта Phase 2)

| # | Решение | Срок | Кто |
|---|---|---|---|
| 1 | **XFA с JS — вычеркнуть или сохранить?** Висит «кандидат на veto». Вычеркивание = экономия 6–9 чел-мес. | До S14 | Владелец продукта |
| 2 | **EV-сертификат code signing** (50–500 тыс ₽/год). Без него SmartScreen = нет пользователей. | Critical-gate до v0.1.0 | Финансы |
| 3 | **EPUB/FB2/MOBI визуальный рендер — Phase 2 или вычеркнуть?** Если оставить read-only — disclaimer должен быть в UI и README (S14). | До S14 | Владелец продукта |
| 4 | **2-й разработчик для Потока C** (inline-editor). Без него Phase 3 = 30–40 месяцев. | До старта Phase 2 | Найм |
| 5 | **Brand check** — TM Роспатент / USPTO TESS / EUIPO eSearch. Коллизия с OSS-Foliant (foliant-docs) не разрешена. | До любого публичного релиза | Юристы |

---

## Trek 3 — Технический долг (фоном)

| # | Что | Где | Параллель |
|---|---|---|---|
| 1 | Расширенный perf-baseline (cold-start, OCR p95, search-10docs p95) | `tests/Foliant.Performance/baseline.json` | ⛔ требует Windows |
| 2 | ~~Cumulative perf-regression gate (15% p95) в CI~~ — **✅ уже в main** (`perf.yml` сравнивает с baseline, порог 15, auto-issue) | `.github/workflows/perf.yml`, `tools/perf-compare/` | ✅ done |
| 3 | Backwards-compat миграции `AppSettings`/`license.key`/`trial.dat` | `Foliant.Infrastructure/Settings/SettingsMigrator.cs` | ✅ pure Infrastructure |
| 4 | Crash reporter opt-in UI-toggle + upload-канал | `Foliant.Infrastructure/Diagnostics/`, `SettingsWindow.xaml` | ⛔ MainWindow/Strings |
| 5 | F1-справка in-app | новый `HelpService` + WebView2 over docs/ | ⛔ MainWindow/Strings |
| 6 | ~~CI-gate на `CS0535` (interface drift)~~ — **✅ merged #99** | `.github/workflows/verify.yml` | ✅ done |
| 7 | Pre-push checklist из DEV_RETROSPECTIVE §3 как Husky.Net hook | `tools/`, `.husky/` | ✅ pure tooling |
| 8 | **Known debt: ImageSharp CVE** — 3.1.12 держится как последняя версия без build-time лицензионного гейта SixLabors (3.2.0+ роняет Release без ключа); её 6 advisory (GHSA-j3p4/j9gm/jjfr/v76p/gwg2/wmxv) закрыты только в лицензируемых 3.2+/4.x и **временно/обратимо подавлены** через `NuGetAuditSuppress`. Решение владельца: (а) лицензия SixLabors 3.2+ (free-tier покрывает OSS/<$1M/частных лиц, нужен лишь ключ + CI-secret) ИЛИ (б) миграция с ImageSharp. Снять suppress по факту решения. | `Directory.Build.props`, `Directory.Packages.props` | ⚠️ требует решения владельца |

---

## Пул задач для параллельного выполнения

### Волна 1 — ✅ merged (2026-06-01)

| # | Track | PR | Статус |
|---|---|---|---|
| **P1** | A5c — `Annotation.ImagePath` round-trip в XFDF + FDF | #100 | ✅ (impl был в #95; #100 добавил edge-case тесты) |
| **P2** | Honesty disclaimer EPUB/FB2/MOBI «text-only» | #98 | ✅ |
| **P3** | CI-gate на `CS0535` (interface drift) | #99 | ✅ |

> P4 (OCR test-skeleton) и P5 (SettingsMigrator) сняты: проверка кода показала,
> что `OcrCerIntegrationTests` уже полнофункционален (нужны лишь бинарные
> ассеты — D1, Windows-gated), а спекулятивная v1→v2 миграция нарушает YAGNI.

### Волна 2 — ✅ merged (2026-06-02)

Крупные Phase-2 фичи, изолированные по файлам, верифицируемые на Linux
(PDFium + BouncyCastle 2.5.0 работают в sandbox; `Engines.Pdf.Tests` ∈ CrossPlatform slnf):

| # | Track | PR | Что закрылось |
|---|---|---|---|
| **F26** | PAdES-B валидация подписи (CMS verify + ByteRange integrity + cert chain) | #103 | `PadesValidator.cs` + `ByteRangeParser.cs`; `ValidateAsync` больше не stub. T-level (TSA) / revocation (CRL/OCSP) — отдельный follow-up (см. Волну 4). |
| **F32** | Physical redaction MVP (strip intersecting text + opaque box) | #102 | `IRedactionService` + `PdfiumRedactionService` (координатный MVP). Find-and-redact по тексту/regex — отдельный follow-up (Волна 3 — C2). |

### Волна 3 — ✅ merged (2026-06-02, late)

Параллельный пул дополнительных фич с нулевым пересечением файлов:

| # | Track | PR | Что закрылось |
|---|---|---|---|
| Split | `IPdfSplitService` / `PdfPigSplitService` — split-every-N + non-contiguous selection | #105 | 14 тестов, pure-managed PdfPig. DI/UI wiring — отдельный PR. |
| Bates | `IBatesNumberingService` / `PdfiumBatesNumberingService` — юридическая нумерация страниц | #106 | 13 тестов, PDFium. Монотонный счётчик по абсолютному индексу. DI/UI wiring — отдельный PR. |
| Git | `CHANGELOG.md merge=union` в `.gitattributes` | #107 | Профилактика: параллельные PR больше не конфликтуют по `[Unreleased]`. |

### Волна 4 — ✅ merged (2026-06-02): пачка 1 (параллельная) + C-треки

| # | Track | PR |
|---|---|---|
| **W0** | DI-only: Redaction/Split/Bates в `AppHostBuilder` + factory | #108 |
| **C1** | A2b native /Annots embed (Line/Arrow/Polygon, cos-write) — Q-F17 = 11/11 | #111 |
| **C2** | F32 follow-up — `SearchHit.Bbox` + `IFindAndRedactService` | #110 |
| **C3** | Husky.Net pre-push hook (format + build + fast tests) | #112 |
| docs | reconcile #1 + bad-xref fix | #109, #104 |

### Волна 5 — ✅ merged (2026-06-02/03): UI-серия (серийная) + Phase-2 фичи

UI-серия (серийно — общий `MainWindow.xaml`/`Strings`/`PdfEffects.cs`):

| # | Track | PR | Заметка |
|---|---|---|---|
| **W1** | Redaction UI (Find-and-Redact dialog) | #113 | |
| **W2** | Bates UI | #114 | + CS0108 fix (WPF reserved-name `FontSize`) |
| **W3** | Split UI | #115 | + CS1734 fix (paramref в class-doc) |
| **W4** | Sig-UX green-OK banner | #116 | colour-coded validation |
| **W5** | OCG layers panel + DI | #120 | |

Phase-2 фичи (параллельно, изолированы):

| # | Track | PR | Результат |
|---|---|---|---|
| **F8** | OCG layers read + visibility toggle | #119 | real engine (PdfPig cos-write; PDFium 146 без OCG API) |
| **F-PdfA** | PDF/A validation port | #117 | port + honest stub (managed wrapper AGPL — license block) |
| **F30** | AES-256 encryption + 8 permissions port | #118 | port + honest stub (PdfPig не пишет encrypted) |

> **Урок WPF blind-spot**: `Foliant.UI` (`net10.0-windows`) не компилируется на Linux →
> ни cross-platform build, ни pre-push hook не видят C#-диагностику code-behind.
> CS0108 (#114) и CS1734 (#115) поймал только Windows-CI. **Правило для WPF-PR:**
> избегать reserved-имён членов `Window`/`Control` (`FontSize`/`Width`/`Content`/…),
> `<paramref>` только в doc метода с этим параметром; перед коммитом — grep-self-check.

### Волна 6 — ✅ merged (2026-06-03/06): metadata + outlines + encrypted-open + print

| # | Track | PR | Результат |
|---|---|---|---|
| **Meta** | `/Info` metadata editing (Title/Author/Subject/Keywords/Creator/Producer) | #122 | PdfPig `PdfMerger` + `DocumentInformationBuilder`; `null`=«не менять», ""=«очистить»; pure-managed, 14 тестов. |
| **Meta-UI** | Document Properties dialog + DI | #124 | `DocumentPropertiesDialog`, empty-field = «не менять», 10 VM-тестов. |
| **Outline-W** | `/Outlines` writer — встраивание закладок обратно в PDF (симметрично reader) | #123 | `PdfPigOutlineWriter` (cos incremental write, nested по Depth, Unicode UTF-16BE), 12 тестов. |
| **Outline-UI** | Export Bookmarks to PDF + DI | #125 | `DocumentTabViewModel.OutlineExport`, nested round-trip с Import PDF Outline, 11 VM-тестов. |
| **Pwd-Open** | Open password-protected PDF — read-side decrypt + prompt/retry | #126 | `IPasswordAwareDocumentLoader` + `DocumentPasswordRequiredException` + `IPasswordPrompt`; PDFium decrypt (AES/RC4), 3 App + 4 VM + 4 Engine теста. |
| **Print** | Print (File → Print, Ctrl+P) document-neutral via `IDocument.RenderPageAsync` | #128 | `IPrintService` + `WpfPrintService` (WPF `PrintDialog` → `FixedDocument`), работает для всех форматов, 11 VM-тестов. |
| docs | reconcile #3 (#121) + EnableWindowsTargeting Linux compile-check (#127) | #121, #127 | ROADMAP/PHASE1 sync; WPF-compile-check на Linux задокументирован в `docs/BUILD.md`. |

### Волна 7 — ✅ merged: page labels UI + Initial View (#130)

- **Page labels (`/PageLabels`)** — движок (#129) + UI wiring (#130): `DocumentTabViewModel.PageLabels`
  + `PageLabelsDialog` («Number Pages») + меню + L10n.
- **Viewer Preferences / Initial View** (#130) — полный стек read+write (Domain + port + engine cos) +
  DI + VM + `ViewerPreferencesDialog` + меню **File → Initial View…** + L10n.

### Волна 8 — ✅ merged: attachments + insert pages (#131)

- **Embedded file attachments (`/EmbeddedFiles`)** (#131) — list/extract/add/remove полным стеком
  (первый stream-объект writer) + `AttachmentsDialog` + меню **File → Attachments…**.
- **Insert pages from another PDF** (#131) — `IPdfInsertPagesService` (PdfPig `PdfMerger`) +
  `InsertPagesDialog` + меню **File → Insert Pages from PDF…**.

### Волна 9 — ✅ merged: XMP metadata + sanitization (#132)

- **XMP metadata (`/Metadata`)** (#132) — read+write полным стеком + `XmpMetadataDialog` + меню
  **File → XMP Metadata…**. (Закрыт Wave-7-кандидат «Metadata XMP».)
- **JavaScript & actions sanitization** (#132) — scan + remove (`/OpenAction` JS / `/Names/JavaScript` /
  catalog `/AA`) + `SanitizationDialog` + меню **File → Remove JavaScript & Actions…**.

### Волна 10 — ✅ merged: named destinations + fonts (#133)

- **Named destinations (`/Names/Dests` + legacy `/Dests`)** (#133) — list/add/remove + `NamedDestinationsDialog`
  + меню **File → Named Destinations…**.
- **Document fonts listing** (#133) — read-only список шрифтов с embedding-статусом + `FontsDialog` + меню
  **File → Fonts…**.

### Волна 11 — ✅ merged: cycle-guard hardening + link listing (#134)

- **Cycle-guard hardening** (#134) — depth-limit (`PdfCosLimits.MaxTreeDepth=64`) на всех рекурсивных
  `/Kids`-обходчиках (page/name/number-tree, outline, annot page-leaves); malformed циклический PDF →
  частичный/пустой результат вместо неперехватываемого `StackOverflowException`. (Закрыло repo-wide-замечание ревью #133.)
- **Link annotations listing** (#134) — read-only список ссылок (страница → URI/страница) + `LinksDialog`
  + меню **File → Links…**.

### Волна 21 — 🚀 in-flight: headless E2E-набор + полный прогон Slow/Integration на Linux

По запросу владельца — «прогнать максимум тестов, особенно E2E, + предварительная сборка; чинить
найденное комплексно». **Прогон:** полная сборка `Foliant.sln` (вкл. `net10.0-windows` App/UI через
`EnableWindowsTargeting`) — **0/0**; весь набор **вне** unit-фильтра, реально на Linux: Slow PDFium
(нативный `libpdfium.so` из nuget — 102 теста, ранее не гонялись здесь), Slow DjVu (поставил
`djvulibre-bin`), Integration (реальный SQLite), publish App под win-x64 — **всё зелёное** (2841 на тот
момент, 1 skip = OCR-модели). **Багов в исполняемой поверхности не найдено** (дисциплина per-PR-гейтов
держит дерево чистым); единственная находка — `IDocument.GetTextLayerAsync` для изображений возвращает
`null` (легитимно по контракту `Task<TextLayer?>`; проверено — все 6 потребителей null-безопасны).

**Главный пробел — E2E-тестов не было вовсе** (`Category=E2E` фигурировал только в CI-фильтрах). Закрыт:
новый проект **`Foliant.E2E.Tests`** с `FoliantPipelineHost` (реальная DI-композиция пайплайна без WPF,
temp-dir) + `E2EFixtures` (PDF-ассет; EPUB/FB2/MOBI/PNG строятся инлайн) — **22 теста**, гоняющие целые
пайплайны через настоящие движки: cross-format open→render→text-layer; in-document search + FTS5
index/remove; PDF metadata cos-edit→reopen (round-trip через PDFium); annotations add/list/remove +
annotated-PDF export→reopen; export txt/docx; disk-cache put/get/evict/invalidate (реальный SQLite);
DjVu через plugin-loader. Добавлен шаг E2E в `verify.yml` (Linux job, после установки DjVuLibre).
Полный прогон **2850 executed, 0 failed, 1 skipped**.

### Волна 20 — 🚀 in-flight: EPUB/HTML linked-CSS author-каскад (PR-2d, #144)

Закрывает крупнейший пункт бэклога HTML-рендера (Вектор 2): книги, чья типографика жила во **внешнем
CSS**, рендерились только по UA-defaults. Теперь общий `Foliant.Rendering.Html` собирает author-CSS
главы (текст `<style>`-блоков из DOM + `<link rel="stylesheet">`, резолвится out-of-band через
`IResourceResolver.TryResolveCss`) и применяет **настоящий каскад**: новый `AuthorStylesheet` парсит
CSS через `AngleSharp.Css` и матчит селекторы движком AngleSharp (`ICssStyleRule.TryMatch` → специфичность
`Priority`); `StyleResolver` раскладывает каскад **UA-defaults < author-normal (по специфичности/порядку)
< inline-normal < author-`!important` < inline-`!important`**. Свойства: уже имевшиеся `color`/`font-*`/
`text-align` + новые `display` (`none` прячет элемент и поддерево; `block`/`inline` переключают поток),
`margin`/`margin-top`/`margin-bottom`. `CssColors` расширен на функциональные `rgb()`/`rgba()`/`hsl()`/
`hsla()` (AngleSharp нормализует даже именованные цвета в `rgba(...)`). Метадата-элементы
(`<style>`/`<script>`/`<head>`…) больше не утекают в body-текст. Битый CSS/селектор — деградирует
(skip), не бросает в layout.

Граница: только `IResourceResolver` получил новый метод — **default-метод интерфейса** (возвращает
`false`), так что FB2/MOBI (на `NullResourceResolver`) и стаб-резолверы не тронуты; реально
переопределяет его лишь `EpubResourceResolver` (тянет CSS из `EpubBook.Content.Css` той же
candidate-логикой path/Key/filename, что и картинки). `HtmlChapter`/`HtmlRenderRequest` не менялись —
рендерер сам собирает CSS из распарсенного DOM. **+32 теста** (28 cascade-кейсов через публичный API
рендера: селекторы/специфичность/порядок/inline/`!important`/`display:none`/`rgb`/`hsl`/malformed; 4
EPUB end-to-end через `<link>` + резолвер). Реальный прогон 2661→2701 (+40, 0 failed; auto-review
добавил 8 тестов: important-tie-break по специфичности, inline-`margin`-shorthand, `rgba()`/`hsla()`
alpha, `rem`/`%`-единицы). Сделано напрямую (single-assembly cascade-ядро на beta-API `AngleSharp.Css`
— инкрементальная компиляция надёжнее агентного сплита); auto-review-агент на финальном диффе
(вердикт: корректность подтверждена эмпирически, багов нет; свёрнут NIT — убран shared-mutable static).

### Волна 19 — ✅ merged: e-book/image fuzz-корпус + deep-DOM SOE-фикс (PR-3c, #143)

Расширяет robustness-корпус на EPUB/FB2/MOBI/Image и **чинит реальный DoS**. Solo-агент построил
hostile-input-фикстуры × открыватели (41 тест) — все открыватели уже деградируют «ручными»
исключениями. **Но агент нашёл (и по правилу «STOP на архитектурном» не трогал) реальный
StackOverflow:** взаимно-рекурсивный DOM-обход общего `LayoutEngine` падал на патологически глубоком HTML
(достижимо через `EpubDocument.Open` → eager-пагинация) — неперехватываемый SOE, краш процесса. Я
(владелец общего рендера) добавил `LayoutEngine.MaxNestingDepth = 256` (аналог `PdfCosLimits`) + 5
regression-тестов (8 000-глубина block/inline → без краша). Реальный прогон 2615→2661 (+46: +41 корпус,
+5 deep-nesting). Crash-reporter opt-in toggle оказался уже полностью реализован — не трогал.

### Волна 18 — ✅ merged: malformed/hostile-PDF fuzz-корпус (PR-3b, #142)

Robustness/security: общий корпус из 15 вредоносных/битых PDF-фикстур (пустой/мусор/обрезки/нет
trailer/битые xref/висячие refs/врущая `/Length`/циклы/глубина 200/чужой magic/ноль страниц) ×
12 best-effort read-сервисов = **матрица 195 кейсов**, каждый доказывает «недоверенный PDF → пусто/
частично, быстро, без throw'а и зависания». Обобщает cycle-guard-тесты (#134). **Движковых правок не
потребовалось** — depth-guard (`PdfCosLimits`) + best-effort try/catch вокруг `PdfDocument.Open` уже
покрывают всё; корпус это фиксирует как регрессионную гарантию. Test-only PR (2 файла, новый
`MalformedPdfCorpus` переиспользует `Assemble`-сериализатор seed-фикстур). Реальный прогон 2420→2615
(+195, 0 failed). Делегирован solo-агенту (engine+tests) полностью.

### Волна 17 — ✅ merged: preflight / структурный валидатор PDF (PR-3a, #141)

Старт **Вектора 3** (quality). Preflight — единая проверка «годен ли PDF», **композиция** уже
построенных инспекторов: `PdfPigPreflightService` собирает `IPdfFontService` (невстроенные шрифты),
`IPdfSanitizationService` (JS/действия), `IPdfOutputIntentService` (PDF/X-готовность), `IPdfLinkService`
+ структурный проход PdfPig (`NumberOfPages`/`Version`/`IsEncrypted`/извлекаемый текст) →
`PdfPreflightReport` (pure-data). UI: `PreflightDialog` (находки с severity ✓/⚠/•) + **File → Preflight…**.
Engine-агент (composition + 20 тестов) в worktree, retrieved по SHA; интеграция (VM-partial, диалог, DI,
меню, L10n, 6 VM-тестов) пред-собрана против контракта — совпала с поставленным API без правок. Реальный
прогон 2394→2420 (+26, 0 failed).

### Волна 16 — ✅ merged: FB2 + MOBI рендерятся; Вектор 2 завершён (PR-2c, #140)

Завершает Вектор 2 — FB2 и MOBI подключены к рендеру; все три формата делят один движок.

- **Рефакторинг:** пагинация EPUB вынесена в переиспользуемый `HtmlPaginator` (+ `HtmlChapter`) в
  `Foliant.Rendering.Html` (фикс reference-вьюпорт, scale-invariant eager-пагинация, `Map`/`Render`,
  blank-fallback). EPUB переведён на него (35/35 тестов без регресса) — больше нет триплицирования.
- **FB2 (#140):** `Fb2HtmlConverter` (XML→HTML: title→h2/subtitle→h3/p/epigraph→blockquote/emphasis/
  strong/empty-line→br, экранирование), секции flatten'ятся в главы → `HtmlPaginator`.
- **MOBI (#140):** текстовые записи склеиваются в один HTML и режутся на главы по `<mbp:pagebreak>`
  (case-insensitive `GeneratedRegex`; без mid-tag-артефактов; fallback — одна глава) → `HtmlPaginator`.
- Метод: `HtmlPaginator` + EPUB-рефактор — мои (закоммичены); FB2 и MOBI — два параллельных engine-агента
  в worktree'ах. Нюанс инфраструктуры: worktree-базы агентов отставали от непушнутого `b956c08`
  (`HtmlPaginator`) — MOBI-агент сам fast-forward'нулся и собрал на пагинаторе; FB2-агент собрал на
  inline-копии (#139-паттерн), я вручную перевёл FB2 на пагинатор после retrieval. **Урок: пушить
  shared-коммит до диспатча агентов.** Реальный прогон 2370→2394 (+24, 0 failed: +21 FB2, +3 MOBI).
- Отложено (доработки HTML-рендера): зум-reflow (refresh `PageCount`), попиксельный текст-слой
  (точная подсветка поиска для всех форматов), картинки FB2/MOBI. (EPUB linked-CSS — ✅ #144.)

### Волна 15 — ✅ merged: EPUB рендерится визуально (PR-2b, #139)

EPUB подключён к `Foliant.Rendering.Html` — реальный контент вместо белого холста.
`EpubDocument.Open(path, IHtmlRenderer)`: **eager scale-invariant пагинация** на reference-вьюпорте
(800×1200) — `PageCount` = Σ страниц-слайсов по главам (prefix-sum + binary-search `GlobalToLocal`),
корректен для read-once `PageCount`. `RenderPageAsync` берёт scale из `MaxWidthPx` (зум игнорируется —
для EPUB и так был no-op), зовёт `RenderPage`, оборачивает в `EpubPageRender`; blank fallback при сбое.
`EpubResourceResolver` достаёт `<img>` из `EpubBook.Content.Images` (нормализация пути; VersOne
`FilePath`/`Key`). `GetTextLayerAsync` — текст главы на page 0. Один engine-агент в worktree (правил
существующий `EpubDocument` — solo, без параллельных агентов), retrieved по SHA; App-DI (`FontStore` +
`IHtmlRenderer`) — мой. Реальный прогон 2363→2370 (+7 EPUB-тестов, 0 failed). Зум-reflow и попиксельный
текст-слой — отложены. **FB2/MOBI — следующий PR-2c.**

### Волна 14 — ✅ merged: HTML рендер-фундамент (PR-2a, #138)

Старт **Вектора 2** (визуальный рендер EPUB/FB2/MOBI). Architecture spike: новый pure-managed проект
`Foliant.Rendering.Html` — конвейер AngleSharp → layout (block+inline, word-wrap через `TextMeasurer`) →
SixLabors.ImageSharp.Drawing → BGRA32 → `RenderColorMap.ApplyTheme`. Дизайн спроектирован Plan-агентом
(`docs/HTML_RENDERER.md`), реализация — engine-агентом в worktree (retrieved по SHA). Ключевые решения:
**SixLabors вместо SkiaSharp** (pure-managed, без нативки → Linux/CI-verifiable — проверено растеризацией
на headless Linux); **фиксированная пагинация по вьюпорту** (весь стек кэш/миниатюры/печать завязан на
фикс-страницы); **встроенный Liberation** (12 faces, SIL OFL 1.1 — детерминизм; DejaVu отвергнут —
неполный набор italic-начертаний). Спайк: рендер доказан на синтетических HTML, движки **не подключены**
(EPUB — PR-2b, FB2/MOBI — PR-2c). Реальный прогон 2307→2363 (+56, 0 failed). Granular CPM: 3 пакета
(AngleSharp/AngleSharp.Css/ImageSharp.Drawing) добавлены централизованно.

### Волна 13 — ✅ merged: rich outline + output intents (PR-1b/1c, #137)

Завершает Вектор 1 одним крупным PR (две независимые фичи, два параллельных engine-агента):

- **Rich outline round-trip + viewer + rich export** (#137) — `/Outlines` получил полный набор
  атрибутов в обе стороны. Domain `DocumentOutlineEntry` расширен (dest-mode, bold/italic, colour,
  open/closed); `PdfOutlineCosWriter` эмитит их; новый cos-`PdfOutlineCosReader` +
  `IPdfOutlineInspector`/`PdfPigOutlineInspector` читают обратно (round-trip-verified). UI:
  read-only `OutlineViewDialog` (**File → Outline…**) + опции экспорта закладок
  (`OutlineExportOptionsDialog`: режим перехода / свернуть / жирные корни).
- **Output intents listing** (#137) — read-only `/OutputIntents` (PDF/X-готовность). Domain
  `PdfOutputIntent`, порт `IPdfOutputIntentService`, engine `PdfOutputIntentCosReader` +
  `PdfPigOutputIntentService`, `OutputIntentsDialog` (**File → Output Intents…**).

Метод: domain+writer закоммичены первыми (общие файлы — мои), затем два engine-агента в worktree'ах
(rich reader/inspector + output-intents) параллельно, retrieved по SHA; интеграция пред-собрана.
Реальный прогон 2241→2307 (+66, 0 failed: +48 engine [31 outline-inspector + 17 output-intents],
+18 VM). **Вектор 1 завершён.**

### Волна 12 — ✅ merged: custom /Info props + OCG rename/delete (PR-1a, #136)

Первый PR Вектора 1. **Pivot по результатам recon**: исходный замысел «page geometry» (`/MediaBox`·
`/CropBox`·`/Rotate` per-range) уже закрыт — crop/rotate реализованы ранее (`PageGeometry.cs`,
`IPdfCropService`, page-edit rotate). Поэтому PR-1a переориентирован на **достройку двух частичных
фич** (лучшая инженерная отдача за тот же объём):

- **Custom `/Info` properties** (#136) — read + write нестандартных пар ключ/значение в `/Info`
  (дополняет стандартные 9 полей из `IPdfMetadataEditService`). Domain `PdfCustomProperty`, порт
  `IPdfCustomPropertiesService`, engine `PdfPigCustomPropertiesService` + cos read/write, диалог
  `CustomPropertiesDialog` (key/value-грид) + меню **File → Custom Properties…**.
- **OCG layer rename + delete** (#136) — достроены недостающие операции редактирования слоёв поверх
  read + toggle (#119). Порт `IPdfOcgEditService`, engine `PdfPigOcgEditService` + `PdfOcgEditCosWriter`;
  `LayersDialog` получил per-row Rename…/Delete.

Обе фичи — двумя engine-суб-агентами в worktree'ах параллельно, retrieved по SHA; интеграция (VM/диалоги/
DI/меню/L10n/тесты) пред-собрана против контрактов. Реальный прогон тестов 2165→2241 (+76, 0 failed:
+50 engine [21 custom-props + 29 OCG-edit], +26 VM [12 + 14]).

### Дорожная карта вперёд (утверждена 2026-06-07 — план `happy-churning-marble`)

Порядок векторов выбран владельцем: **(1) PDF-breadth → (2) EPUB/FB2/MOBI рендер → (3) quality/release-prep → (4) Phase-3 движки.** Методология фиксирована: безлимит, крупные PR, параллельные суб-агенты в worktree'ах (retrieved по SHA), engine→UI, авто-ревью, сверка docs.

- **Вектор 1 — PDF parity breadth** — ✅ **ЗАВЕРШЁН** (#136 + #137): PR-1a custom `/Info`-props + OCG rename/delete (#136); PR-1b/1c rich outline round-trip + viewer + rich export **и** `/OutputIntents` listing (#137). Page-geometry оказался уже закрыт ранее (crop/rotate). Следующий — Вектор 2.
- **Вектор 2 — EPUB/FB2/MOBI визуальный рендер** — ✅ **ЗАВЕРШЁН** (#138–#140): pure-managed AngleSharp→layout→**SixLabors.ImageSharp.Drawing**→BGRA32 (Linux-verifiable; SkiaSharp отвергнут из-за нативки). PR-2a (#138) фундамент `Foliant.Rendering.Html`; PR-2b (#139) EPUB; PR-2c (#140) FB2 + MOBI — все три через общий `HtmlPaginator`, «белый холст» снят со всех форматов; PR-2d (#144) EPUB/HTML **linked-CSS author-каскад** (`<style>`+`<link>` через `AngleSharp.Css`, селекторы/специфичность/`!important`/`display:none`). Закрывает Trek-2 решение #3 (= GO). **Доработки HTML-рендера** (бэклог, не блокеры): зум-reflow (refresh `PageCount`), попиксельный текст-слой (точная подсветка поиска), картинки FB2/MOBI. Следующий — Вектор 3 / release-readiness.
- **Вектор 3 — quality & release-prep** (в работе): ✅ **PR-3a (#141)** preflight/структурный валидатор; ✅ **PR-3b (#142)** malformed/hostile-PDF fuzz-корпус (195 кейсов); ✅ **PR-3c (#143)** fuzz-корпус EPUB/FB2/MOBI/Image (41) + фикс deep-DOM SOE в `LayoutEngine`. Robustness всех читателей/открывателей доказана; crash-reporter opt-in toggle уже был реализован; SettingsMigrator V1→V2 + unknown→defaults уже есть. Осталось: perf-инструменты (опц.) и **surface'ить истинный gate `v0.1.0`** — Windows-gated блокеры (D1 OCR golden scans, E1 Windows smoke + ISCC-инсталлятор, EV-сертификат), не закрываемые из Linux-песочницы. Затем — Вектор 4 (Phase-3 движки).
- **Вектор 4 — Phase-3 движки**: реальная PDF/A-валидация (`plugins/Foliant.Plugin.VeraPdf`, veraPDF CLI) и AES-256 write-side (QPDF / raw cos + BouncyCastle).

> **Реальный gate `v0.1.0`** остаётся вне песочницы: D1 (бинарные OCR-сканы) + E1 (Windows smoke + ISCC) + EV-сертификат. Pure-managed поток наращивает ценность, но сам тег не разблокирует.

### Прочие кандидаты / backlog

- **OCG UI follow-up**: панель слоёв сейчас modal-dialog; live-toggle в sidebar — улучшение UX.
- **Sig-UX banner** (Trek 1 Поток A): «требует ручной проверки» при `IsValid=false` — ещё не сделан.
- **Print follow-up**: scale-to-fit / fit-to-margins, N-up, двусторонняя — сейчас 1 страница = 1 лист.

### Отложить (требуют стратегического решения / внешних runtime)

- **F-PdfA real impl** — `verapdf` CLI out-of-process plugin (`plugins/Foliant.Plugin.VeraPdf`, паттерн DjVu). Нужен JRE + jar в инсталляторе. Trajectory в #117.
- **F30 real impl** — QPDF embed (+5 MB nativka) **или** raw cos-write + BouncyCastle (1–2 спринта). Trajectory в #118.
- **F26 follow-up T-level/revocation** — TSA-сервер для тестов, OCSP/CRL HTTP-клиент.
- **D6b/D8b** EPUB/FB2/MOBI визуальный рендер — layout-движок; стратегическое решение (Trek 2 п.3).
- **E1 inline-editor** — стратегическое решение (Trek 2 п.4 — второй разработчик).

---

## Acceptance для S14 (Alpha lock)

- [x] `Annotation.ImagePath` сохраняется/читается через XFDF и FDF (Foliant ↔ Foliant) — #95 + #100.
- [x] README + ui-tour указывают: EPUB/FB2/MOBI открываются для поиска и навигации,
      но визуальный рендер — Phase 2 (D6b/D8b) — #98.
- [x] CI ломается при попытке смержить интерфейс без всех реализаций — #99.
- [x] `OcrCerIntegrationTests` готовы запуститься на Windows-стенде, как только
      будут добавлены `tests/assets/ocr-scan-{ru,en}.png` + `.gt.txt` — уже в main.
- [ ] **D1** — бинарные OCR-сканы + ground-truth (Windows-gated, единственный
      content-остаток S14).
- [ ] Тег `v0.1.0` — только после S15 (Windows smoke + sign + ISCC).

---

## История

| Дата | Изменения |
|---|---|
| 2026-06-01 | Файл создан. Roadmap фазы 2 разнесён на 3 потока (A/B/C). Определён пул P1–P5 для параллельного выполнения. |
| 2026-06-02 (день) | Reconcile с реальностью: волна 1 (P1–P3) merged #98/#99/#100; выявлен дрейф документов (perf-gate/Upd/OCR-runner уже в main); запущена волна 2 (F26 PAdES-B, F32 redaction). Реальный остаток Phase 1 = D1 + E1 (Windows-gated). |
| 2026-06-02 (вечер) | Волна 2 merged (#102 F32, #103 PAdES-B), волна 3 merged (#105 split, #106 Bates, #107 gitattributes union-merge), bad-xref fix (#104). Reconcile #2: повторный дрейф (Trek 3 пункт 2 perf-gate / пункт 6 CS0535 — оба уже в main). Запущена волна 4: W0 DI-only, C1 A2b native /Annots, C2 F32-follow-up find-and-redact, C3 Husky pre-push. |
| 2026-06-03 | Волна 4 merged (#108 W0, #110 C2, #111 C1, #112 C3). Волна 5 merged: UI-серия #113–#116 (W1 redaction / W2 bates +CS0108 / W3 split +CS1734 / W4 sig-banner), #120 W5 OCG UI; Phase-2 фичи #117 F-PdfA stub / #118 F30 stub / #119 F8 OCG real. Reconcile #3: цифры тестов 1685→1802, добавлен урок WPF blind-spot (CS0108/CS1734 ловит только Windows-CI). Запущена волна 6: metadata /Info editing. |
| 2026-06-06 | Волна 6 merged (#121–#128): /Info metadata editing + Document Properties UI (#122/#124), /Outlines writer + Export Bookmarks UI (#123/#125), open password-protected PDF read-side (#126), Print Ctrl+P document-neutral (#128), docs reconcile (#121) + EnableWindowsTargeting compile-check (#127). Reconcile #4: реальный прогон тестов 1802→1868 (0 failed), Волна 6 переведена in-flight→merged, заведена Волна 7 (OCG live-toggle, sig-UX banner, XMP, outline richness, print follow-up). DoD-остаток (D1+E1) не изменился. |
| 2026-06-06 (поздно) | Волна 6.x merged: page labels /PageLabels read+write движок (#129, 56 тестов). Запущен крупный PR Волны 7 «navigation & initial view»: page-labels UI wiring (DI + PageLabelsDialog + меню) **+** новая фича Viewer Preferences / Initial View полным стеком (Domain + port + cos engine + DI + VM + ViewerPreferencesDialog + меню + L10n). Engine Viewer Preferences собран суб-агентом в изолированном worktree, retrieved по SHA. Реальный прогон тестов 1924→1981 (0 failed). WPF верифицирован compile-check'ом EnableWindowsTargeting на Linux. |
| 2026-06-06 (ночь) | Волна 7 merged (#130): page-labels UI + Initial View. Запущен крупный PR Волны 8 «attachments & page assembly»: embedded file attachments (list/extract/add/remove, первый stream-объект writer) **+** insert pages from another PDF — обе фичи полным стеком (engine суб-агентами в worktree'ах, retrieved по SHA; DI/VM/dialogs/menu/L10n/тесты — в основном дереве). Реальный прогон тестов 1978→2050 (+72, 0 failed). 2 движковых агента + ревью-агент параллельно; usage без лимитов. Reconcile: #130-снимок завышал Engines.Pdf на 3 (207 vs 204) — исправлено. |
| 2026-06-07 | Волна 8 merged (#131): attachments + insert pages. Запущен крупный PR Волны 9 «documents of record: XMP & sanitization»: XMP metadata (/Metadata read+write) **+** document JavaScript & actions sanitization (scan + remove) — обе полным стеком (engine суб-агентами в worktree'ах, retrieved по SHA). Реальный прогон тестов 2050→2097 (+47, 0 failed). Закрыт Wave-7-кандидат «Metadata XMP»; sanitization закрывает /Names/Dests-gap из #131 (тест на сохранение sibling-ключей). |
| 2026-06-07 (поздно) | Волна 9 merged (#132): XMP + sanitization. Запущен крупный PR Волны 10 «navigation & inspection»: named destinations (/Names/Dests + legacy /Dests, list/add/remove) **+** document fonts listing (Document Properties → Fonts, read-only) — обе полным стеком (engine суб-агентами в worktree'ах, retrieved по SHA). Реальный прогон тестов 2097→2150 (+53, 0 failed). |
| 2026-06-07 (ночь) | Волна 10 merged (#133): named destinations + fonts. Запущен крупный PR Волны 11 «robustness & link inspection»: **cycle-guard hardening** (depth-limit на всех рекурсивных cos-обходчиках — закрывает repo-wide-замечание ревью #133 про незащищённые `/Kids`-walkers, DoS через StackOverflow на malformed PDF) **+** link annotations listing (read-only). Hardening + link engine собраны двумя суб-агентами в worktree'ах параллельно, retrieved по SHA; общий `PdfCosLimits` унифицирован. Реальный прогон тестов 2150→2165 (+15, 0 failed). |
| 2026-06-07 (поздняя ночь) | Волна 11 merged (#134). Reconcile #5: полная сверка документации (PHASE1_REMAINING #128/1868→#134/2165, ROADMAP-снимок #133→#134, DEV_RETROSPECTIVE §6 уроки мульти-агентных волн, ARCHITECTURE — cos-write инфраструктура). Утверждён forward-план (`happy-churning-marble`): 4 вектора по выбору владельца (PDF-breadth → EPUB/FB2/MOBI рендер → quality/release-prep → Phase-3 движки). Реальный прогон 2165 (0 failed). |
| 2026-06-07 (reconcile #5 merged, #135) | Старт Вектора 1. PR-1a (#136) «custom /Info props + OCG rename/delete»: после recon выяснилось, что page-geometry (crop/rotate) уже закрыт — pivot на достройку двух частичных фич. Два engine-суб-агента в worktree'ах параллельно (custom-props + OCG-edit), retrieved по SHA; интеграция (VM-partials, `CustomPropertiesDialog`, `LayersDialog` rename/delete, DI, меню, L10n EN/RU, тесты) пред-собрана против контрактов. Реальный прогон 2165→2241 (+76, 0 failed). |
| 2026-06-07 (#136 merged) | PR-1b/1c (#137) «rich outline + output intents» — завершает Вектор 1. Domain-расширение `DocumentOutlineEntry` + richness в `PdfOutlineCosWriter` закоммичены первыми (общие файлы), затем два engine-агента в worktree'ах (rich `PdfOutlineCosReader`+`IPdfOutlineInspector`; `/OutputIntents` reader+service) параллельно, retrieved по SHA. Интеграция: `OutlineViewDialog`, `OutlineExportOptionsDialog` (rich export), `OutputIntentsDialog`, 2 read-VM-partials, DI, меню, L10n EN/RU, тесты. Один агент стартовал со stale-базы и сам fast-forward'нулся к tip перед добавлением своих файлов (флагнул в отчёте). Реальный прогон 2241→2307 (+66, 0 failed). |
| 2026-06-07 (#137 merged) | Старт Вектора 2. PR-2a (#138) «HTML рендер-фундамент» — architecture spike. Сначала de-risk: проверена растеризация AngleSharp+SixLabors на headless Linux (1774 не-белых px) → выбор SixLabors вместо SkiaSharp (pure-managed). Plan-агент спроектировал архитектуру (`docs/HTML_RENDERER.md`), engine-агент построил `Foliant.Rendering.Html` (17 src + 12 встроенных Liberation-faces + 5 тест-файлов) в worktree, retrieved по SHA. Встроенный шрифт: Liberation (DejaVu отвергнут — на хосте неполный набор italic). Granular CPM-пакеты добавлены до диспатча. Реальный прогон 2307→2363 (+56, 0 failed). Движки EPUB/FB2/MOBI ещё не подключены (PR-2b/2c). |
| 2026-06-07 (#138 merged) | PR-2b (#139) «EPUB рендерится визуально». Перед диспатчем выработана развязка пагинации/`PageCount`/зума: фиксированный reference-вьюпорт + scale-invariant eager-пагинация (read-once `PageCount` валиден), зум отложен (для EPUB и так no-op), кэш-инвалидация не нужна (`MemoryPageCache` не в render-path). Один engine-агент правил `EpubDocument` в worktree (solo → можно менять существующие файлы), retrieved по SHA; App-DI (`FontStore`+`IHtmlRenderer`) + ProjectReference — мои (закоммичены до retrieval). `EpubResourceResolver` достаёт картинки из `EpubBook.Content.Images`. Реальный прогон 2363→2370 (+7 EPUB, 0 failed). FB2/MOBI остаются белым холстом до PR-2c. |
| 2026-06-07 (#139 merged) | PR-2c (#140) «FB2 + MOBI рендерятся» — **Вектор 2 завершён**. Сначала выделил общий `HtmlPaginator` (+ `HtmlChapter`) в `Foliant.Rendering.Html` и перевёл на него EPUB (35/35 без регресса) — устранил триплицирование. Затем два параллельных engine-агента: FB2 (`Fb2HtmlConverter` XML→HTML) и MOBI (склейка записей + split по `<mbp:pagebreak>`). Инфра-нюанс: worktree-базы агентов отставали от непушнутого `b956c08` — MOBI-агент сам fast-forward'нулся на пагинатор, FB2-агент собрал на inline-копии, я вручную перевёл FB2 на `HtmlPaginator` после retrieval (урок: пушить shared-коммит до диспатча). Реальный прогон 2370→2394 (+24, 0 failed: +21 FB2, +3 MOBI). Все форматы рендерятся; disclaimer снят. |
| 2026-06-07 (#140 merged) | Старт Вектора 3. PR-3a (#141) «preflight/структурный валидатор» — композиция уже построенных инспекторов (fonts/sanitization/output-intents/links) + PdfPig-структура → `PdfPreflightReport` + `PreflightDialog` (находки с severity). Урок прошлой волны применён: render-NIT'ы (#140 не попали в merge) + shared-работа запушены ДО диспатча. Engine-агент (20 тестов) в worktree, retrieved по SHA; интеграция (VM/диалог/DI/меню/L10n/6 тестов) пред-собрана, совпала с API без правок. Реальный прогон 2394→2420 (+26, 0 failed: +20 engine, +6 VM). |
| 2026-06-07 (#141 merged) | Перед стартом PR-3b устранён CodeQL-фейл из CI #141 (format-string false-positive: индексер `?? key` → литерал-ключ как format string; добавлен `LocalizationManager.Format(key, args)`, оба диалога переведены). PR-3b (#142) «malformed-PDF fuzz-корпус» — test-only robustness: 15 hostile-фикстур × 12 read-сервисов = 195 кейсов, доказана best-effort-деградация (нет throw/hang/краша). Движок не правился (depth-guard + try/catch уже покрывают). Полностью делегирован solo-агенту. Реальный прогон 2420→2615 (+195, 0 failed). |
| 2026-06-07 (#142 merged) | PR-3c (#143) «e-book/image fuzz-корпус + deep-DOM SOE-фикс». Solo-агент построил 41 hostile-input-тест для EPUB/FB2/MOBI/Image (все открыватели деградируют ручными исключениями) и — по правилу «STOP на архитектурном» — нашёл, но не трогал реальный StackOverflow в общем `LayoutEngine` (рекурсивный DOM-обход без предела, краш на глубоком HTML через `EpubDocument.Open`). Я добавил `LayoutEngine.MaxNestingDepth=256` + 5 regression-тестов. Проверил: crash-reporter opt-in toggle уже полностью реализован (не дублировал). Реальный прогон 2615→2661 (+46, 0 failed). |
| 2026-06-08 (#143 merged) | Возврат к Вектору 2 (выбор владельца «вариант 2 потом 4»). PR-2d (#144) «EPUB/HTML linked-CSS author-каскад» — крупнейший пункт бэклога HTML-рендера. Общий рендер теперь собирает author-CSS главы (`<style>` из DOM + `<link>` через новый `IResourceResolver.TryResolveCss`) и применяет настоящий каскад: `AuthorStylesheet` (`AngleSharp.Css` parse + `ICssStyleRule.TryMatch`/специфичность) → `StyleResolver` (UA < author-normal < inline < author-`!important` < inline-`!important`); +свойства `display`/`margin`, +функциональные `rgb()`/`hsl()` в `CssColors`. Граница минимальна: default-метод интерфейса (FB2/MOBI/стабы не тронуты), переопределяет только `EpubResourceResolver` (CSS из `EpubBook.Content.Css`). Сделано напрямую (single-assembly cascade-ядро на beta-API — инкрементальная компиляция надёжнее агентного сплита). Auto-review-агент: корректность каскада/цвета/margin подтверждена эмпирически (декомпиляция `Priority` + reflection), багов нет; свёрнуты NIT (убран shared-mutable static + 8 тестов на verified-by-hand поведение). Реальный прогон 2661→2701 (+40, 0 failed: +36 cascade, +4 EPUB e2e). |
| 2026-06-08 (та же сессия) | Запрос: «прогнать максимум тестов, особенно E2E, + предварительная сборка; чинить найденное комплексно». Прогнал ВСЁ исполнимое на Linux: full `Foliant.sln` build (вкл. Windows-TFM через `EnableWindowsTargeting`) 0/0; Slow PDFium (нативка из nuget) + Slow DjVu (поставил `djvulibre-bin`) + Integration (реальный SQLite) + publish win-x64 — всё зелёное (2841, 1 skip = OCR-модели). **Багов в исполнимой поверхности нет.** Главный пробел — E2E-тестов не существовало → построил `Foliant.E2E.Tests` (host реальной DI-композиции пайплайна без WPF + 22 теста: open→render→text→search/index→edit-roundtrip→export→annotate→reopen + disk-cache + DjVu-plugin); добавил E2E-шаг в `verify.yml`. Находка: image text-layer == null (легитимно, все потребители null-safe). Полный прогон 2850, 0 failed, 1 skip. |
