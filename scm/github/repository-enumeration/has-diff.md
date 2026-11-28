# Клиентская фильтрация `has-diff` (GitHub)

## Контракт

Разбор пары и смысл режимов — [hub § has-diff][hub-has-diff].
Поле `hasDiff` — [карточка § hasDiff][card-has-diff].

На list критерий не добавляет фрагмент в `q`
([сборка q][listing-q]).

## Данные на карточке

Поле **`hasDiff`**: при заданном `has-diff` после резолва его записывает
[enrichment/has-diff.md][enrichment].
Иначе в карточке `false` из [base-enumeration § карточка][base-card].
Карточка со сбоем этой дозагрузки в этот фильтр **не** попадает.

## Алгоритм

Оставить репозиторий, если `hasDiff` равен `true`. Иначе пропустить.
С остальными критериями — AND (hub).

## Не здесь

- HTTP сравнения — [enrichment/has-diff.md][enrichment].
- Сборка `q` — [listing][listing-index].

<!-- LINKS -->
[hub-has-diff]: ../../../platform/scm-repository-selection.md#has-diff
[card-has-diff]: ../../../platform/scm-repository-card.md#hasdiff
[listing-q]: ../repository-listing/index.md#сборка-q
[listing-index]: ../repository-listing/index.md
[enrichment]: ../repository-enrichment/has-diff.md
[base-card]: ../base-enumeration.md#карточка-репозитория
