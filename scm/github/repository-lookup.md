# Точечное чтение репозитория (GitHub)

Один репозиторий по полному пути для [закрытого перечня][hub-repo].
Поиска и страниц нет. Запрос идёт через [HTTP-транспорт][transport].
Когда повторять вызов и чем кончается промах — в [hub][hub-repo].

## Трассировка вверх

- [Единый отбор для массовых операций][repository-selection]
- [SCM-отбор (hub)][hub-repo]
- [Обобщённая карточка репозитория][card]
- [ADR-26101703][adr-http] — обёртка над `net/http`

## Запрос

|              |                             |
| ------------ | --------------------------- |
| Метод и путь | `GET /repos/{owner}/{repo}` |
| `{owner}`    | первый сегмент полного пути |
| `{repo}`     | второй сегмент              |

Сегментов всегда два: платформа плоская. Проверка пути — [hub][hub-repo].

`200` — тело ответа есть. `404` — репозитория нет. Прочий код — ошибка
чтения. Квота — [базовое перечисление][rate-limit].

## Карточка

Имена и типы полей — [карточка][card]. Откуда берётся каждое поле —
таблица [базового перечисления][card-map]. Колонка «Поле элемента
GitHub» читается из тела этого ответа, не из элемента массива `items`.
`properties` — `{}`, `branches` — `[]`, `hasDiff` — `false`: критерии
обогащения с `--repo` не задаются.

## Не здесь

- Проверка и создание при публикации —
  [управление репозиториями][management].
- Разбор пути, повторы и код выхода — [hub][hub-repo].
- Код в `application/`.

<!-- LINKS -->
[hub-repo]: ../../platform/scm-repository-selection.md#repo
[transport]: ../../platform/scm-http-transport.md
[repository-selection]: ../../../product-intent/capability/platform/repository-selection.md
[card]: ../../platform/scm-repository-card.md
[adr-http]: ../../../../ADR/ADR-26101703-scm-http-client-wrapper.md
[rate-limit]: base-enumeration.md#rate-limit
[card-map]: base-enumeration.md#карточка-репозитория
[management]: repository-management.md
