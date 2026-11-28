# Клиентская фильтрация SCM-отбора (GitLab)

[base-enumeration.md](../base-enumeration.md), [hub][scm-repository-selection],
[ADR-26102001][adr-local-eval].

## Реестр

| Параметр | Hub | Файл | Поля |
| -------- | --- | ---- | ---- |
| `qp` | [§ qp/qn][scm-repository-selection-qp-qn] | [qp.md](qp.md) | `path` |
| `qn` | [§ qp/qn][scm-repository-selection-qp-qn] | [qn.md](qn.md) | `name` |
| `qt` | [§ qt][scm-repository-selection-qt] | [qt.md](qt.md) | `labels` |
| `qa` | [§ qa][scm-repository-selection-qa] | [qa.md](qa.md) | `properties` |
| `has-branch` | [§ has-branch][scm-repository-selection-has-branch] | [has-branch.md](has-branch.md) | `branches` |
| `has-diff` | [§ has-diff][scm-repository-selection-has-diff] | [has-diff.md](has-diff.md) | `hasDiff` |

`scope`, `include-inactive`, `scm-search` — только listing.

Композиция условий между файлами каталога — **AND** ([hub][scm-repository-selection]).

<!-- LINKS -->
[scm-repository-selection]: ../../../platform/scm-repository-selection.md
[scm-repository-selection-qp-qn]: ../../../platform/scm-repository-selection.md#qp-и-qn
[scm-repository-selection-qt]: ../../../platform/scm-repository-selection.md#qt-теги
[scm-repository-selection-qa]: ../../../platform/scm-repository-selection.md#qa-атрибуты
[scm-repository-selection-has-branch]: ../../../platform/scm-repository-selection.md#has-branch
[scm-repository-selection-has-diff]: ../../../platform/scm-repository-selection.md#has-diff
[adr-local-eval]: ../../../../../ADR/ADR-26102001-scm-repository-selection-evaluation.md
