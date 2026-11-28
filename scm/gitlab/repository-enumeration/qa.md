# Клиентская фильтрация `qa` (GitLab)

## Контракт

Операторы и AND — [hub § qa][scm-repository-selection-qa]. Данные — поле
`properties` ([scm-repository-card][scm-repository-card]); как сравнивать строки —
[карточка § qa][scm-repository-card-qa].

Условия с **`=`** уже отфильтрованы на list
([listing/qa.md](../repository-listing/qa.md)); на клиенте их **не**
проверяем повторно.

## Данные на карточке

Поле **`properties`**: при резолве `qa` — [enrichment/qa.md](../repository-enrichment/qa.md);
иначе `{}` как в [base-enumeration § карточка](../base-enumeration.md#карточка-репозитория).

## Алгоритм

Для каждого `--qa` после резолва (key, оператор, value — hub):

| Оператор | Действие |
| -------- | -------- |
| `=` | Пропуск |
| `!=`, `<`, `>`, `<=`, `>=` | Оставить репо, только если условие выполняется (hub + канонические строки карточки) |

Нет ключа в `properties` → условие **не выполняется** (и для `!=` тоже: hub
требует, чтобы ключ был).

Все `--qa` — **AND** между собой и с `--qp`, `--qn`, `--qt`,
`--has-branch`, `--has-diff` (hub).

### Пример

```text
--qa team=Alpha --qa tier>=gold
```

На list уходит `custom_attributes[team]=Alpha` (urlencoded). **`properties`** для
проверки `tier>=gold` — по [enrichment/qa.md](../repository-enrichment/qa.md).
На клиенте остаётся только проверка `tier>=gold` в `properties`.

<!-- LINKS -->
[scm-repository-selection-qa]: ../../../platform/scm-repository-selection.md#qa-атрибуты
[scm-repository-card]: ../../../platform/scm-repository-card.md
[scm-repository-card-qa]: ../../../platform/scm-repository-card.md#qa-и-properties
