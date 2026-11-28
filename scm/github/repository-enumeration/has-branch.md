# Клиентская фильтрация `has-branch` (GitHub)

## Контракт

Разбор имён, набор и сравнение — [hub § has-branch][hub-has-branch].
Поле `branches` — [карточка § branches][card-branches].

На list критерий не добавляет фрагмент в `q`
([сборка q][listing-q]).

## Данные на карточке

Поле **`branches`**: при заданном `has-branch` после резолва его записывает
[enrichment/has-branch.md][enrichment] (только подтверждённые имена).
Иначе в карточке `[]` из [base-enumeration § карточка][base-card].
Карточка со сбоем этой дозагрузки в этот фильтр **не** попадает.

## Алгоритм

Оставить репозиторий, если каждое имя набора `--has-branch` есть в
`branches`. Иначе пропустить. Правило совпадения — hub. С остальными
критериями — AND (hub).

## Не здесь

- HTTP точечной проверки — [enrichment/has-branch.md][enrichment].
- Сборка `q` — [listing][listing-index].

<!-- LINKS -->
[hub-has-branch]: ../../../platform/scm-repository-selection.md#has-branch
[card-branches]: ../../../platform/scm-repository-card.md#branches
[listing-q]: ../repository-listing/index.md#сборка-q
[listing-index]: ../repository-listing/index.md
[enrichment]: ../repository-enrichment/has-branch.md
[base-card]: ../base-enumeration.md#карточка-репозитория
