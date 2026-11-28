# Клиентская фильтрация SCM-отбора (GitHub)

[base-enumeration.md](../base-enumeration.md), [hub][scm-repository-selection],
[listing/](../repository-listing/index.md),
[enrichment/](../repository-enrichment/index.md), [ADR-26102001][adr-local-eval].

## Назначение каталога

Здесь лежат критерии, для которых проверка (или её часть) идёт **локально**
по карточке. Один параметр — один файл.

Если критерия **нет** в этом каталоге (и в реестре ниже), для GitHub он
отрабатывает **только на стороне Search** — см.
[repository-listing/](../repository-listing/index.md)
(`qp`, `qn`, равенства `qa` в `q`).

## Реестр

| Параметр | Hub | Файл | Поле карточки |
| -------- | --- | ---- | ------------- |
| `qt` | [§ qt][scm-repository-selection-qt] | [qt.md](qt.md) | `labels` |
| `qa` | [§ qa][scm-repository-selection-qa] | [qa.md](qa.md) | `properties` (операторы кроме `=`) |
| `has-branch` | [§ has-branch][scm-repository-selection-has-branch] | [has-branch.md](has-branch.md) | `branches` |
| `has-diff` | [§ has-diff][scm-repository-selection-has-diff] | [has-diff.md](has-diff.md) | `hasDiff` |

`qp`, `qn` — только [listing](../repository-listing/index.md#сборка-q), файлов
enumeration **нет**.

`scope`, `on-limit-exceeded`, `scm-search` — listing / options, не клиентская фильтрация.

Композиция условий между файлами каталога — **AND** ([hub][scm-repository-selection]).

<!-- LINKS -->
[scm-repository-selection]: ../../../platform/scm-repository-selection.md
[scm-repository-selection-qt]: ../../../platform/scm-repository-selection.md#qt-теги
[scm-repository-selection-qa]: ../../../platform/scm-repository-selection.md#qa-атрибуты
[scm-repository-selection-has-branch]: ../../../platform/scm-repository-selection.md#has-branch
[scm-repository-selection-has-diff]: ../../../platform/scm-repository-selection.md#has-diff
[adr-local-eval]: ../../../../../ADR/ADR-26102001-scm-repository-selection-evaluation.md
