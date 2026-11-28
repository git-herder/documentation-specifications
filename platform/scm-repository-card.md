# Обобщённая карточка репозитория (SCM)

Cross-SCM **нормализованная запись** одного репозитория после ответа [SCM API][SCM-PLATFORM-TERM]
и обогащения адаптера. Единственный SSOT имён полей и типов карточки для всех
`upstream`.

Замысел: [единый отбор для массовых операций][repository-selection-capability].
Перечисление и локальная фильтрация: [ADR-26102001][adr-local-eval],
[SCM-отбор (hub)][scm-repository-selection]. Раскладка hub / base-enumeration /
listing / enrichment / enumeration: [ADR-26102201][adr-hub-extension].

## Трассировка вверх

- [Единый отбор для массовых операций][repository-selection-capability]
- [ADR-26102001: локальная оценка критериев SCM-отбора][adr-local-eval]
- [ADR-26102201: hub и extension-спеки SCM-отбора][adr-hub-extension]

## Назначение

SCM-адаптер **наполняет** карточку для каждого репозитория в выборке. Карточка —
вход для клиентской фильтрации `--qp`, `--qn`, `--qt`, `--qa`, `--has-branch`,
`--has-diff` и для JSON-вывода
команд, которые явно ссылаются на эту спеку (например [report](../cli/report/index.md)).

Правила native API → поля карточки из list — **только** в
`scm/<upstream>/base-enumeration.md` (дозагрузки — `repository-enrichment/`).
Здесь — **только** обобщённая форма.

## Поля

| Поле | Тип | Инварианты |
| ---- | --- | ---------- |
| `uid` | string **или** number (JSON) | Уникальный идентификатор репозитория **в пределах одного** подключения к SCM (резолв `upstream`, `host` и учётных данных профиля). **Не** используется в критериях `--q*`. JSON-тип и правило построения значения зависят от `upstream` — [ниже](#uid). |
| `name` | UTF-8 string | Имя репозитория **без** префикса пути; пример `specifications`. |
| `path` | UTF-8 string | Путь от **корня SCM-контекста** (иерархия namespace на платформе) до **родителя** `name`; сегменты через `/`. Пример: `snowbridge-projects/git-herder/documentation`. **`name` не повторяют** в конце `path`. |
| `url` | UTF-8 string | Абсолютный URL страницы репозитория в UI SCM (схема `http` или `https`), непустая строка. **Не** используется в критериях `--q*`. Заполняется из list, не заданиями обогащения. Native-поле — только `base-enumeration` per `upstream`. |
| `description` | UTF-8 string | Неограниченная длина. Если у SCM нет описания — **`""`**; поле **всегда** присутствует. |
| `labels` | массив string | Каждый элемент — один **тег** (или native-аналог, сведённый к строке тега) в UTF-8. Пустой массив `[]`, если тегов нет. Порядок **не** нормативен; повторы допустимы. Маппинг native → строки — `base-enumeration` per `upstream`. |
| `properties` | объект string → scalar | Ключ — UTF-8 string (имя property). Значение — ровно один scalar: string, number (JSON number), boolean или **date** (JSON string). **Date** в карточке — профиль **data-timestamp** ([ADR-26101704][adr-timestamp]). Пустой объект `{}`, если custom properties нет. |
| `branches` | массив string | Имена веток, UTF-8: те из `--has-branch`, чьё существование API подтвердил. Пустой массив `[]`, пока задание обогащения не записало поле или если ни одно запрошенное имя не подтверждено. Порядок **не** нормативен. Повтор одного имени в поле **не** хранится. Смысл `[]` — [ниже](#branches). |
| `hasDiff` | boolean | Признак различия пары `--has-diff`. `false`, пока задание обогащения не записало поле, если различия нет или реф не найден. Смысл — [ниже](#hasdiff). |

## JSON

Нормативная сериализация — один JSON-объект с **ровно** девятью ключами
верхнего уровня: `uid`, `name`, `path`, `url`, `description`, `labels`,
`properties`, `branches`, `hasDiff`.
Типы — как в таблице.

Пример (GitHub-подобный `uid` — строка):

```json
{
  "uid": "snowbridge-projects/git-herder/documentation/specifications",
  "name": "specifications",
  "path": "snowbridge-projects/git-herder/documentation",
  "url": "https://scm.example/snowbridge-projects/git-herder/documentation/specifications",
  "description": "Прикладные спецификации Git Herder",
  "labels": [
    "foo",
    "bar",
    "documentation"
  ],
  "properties": {
    "tier": "gold",
    "reviewers": 3,
    "archived": false,
    "review_by": "2026-12-31T23:59:59.000+00:00"
  },
  "branches": [
    "main",
    "feature/foo-bar"
  ],
  "hasDiff": false
}
```

## Связь с критериями SCM-отбора

Операторы и композиция условий — [hub][scm-repository-selection]; здесь — **какие
поля карточки** участвуют.

| Критерий | Поле карточки |
| -------- | ------------- |
| `--qp` | `path` |
| `--qn` | `name` |
| `--qt` | `labels` |
| `--qa` | `properties` |
| `--has-branch` | `branches` |
| `--has-diff` | `hasDiff` |

### `qt` и `labels`

Критерий `--qt` — [hub § qt][scm-repository-selection-qt] (строгое наличие / отсутствие
тега; разбор argv только в hub). Поле карточки — массив `labels`. Алгоритм
сопоставления после разбора условий — `scm/<upstream>/repository-enumeration/qt.md`
(без дублирования hub).

### `qa` и `properties`

Условия `--qa` оценивают значения в `properties` по правилам hub
([§ qa][scm-repository-selection-qa]). Для операторов `<`, `>`, `<=`, `>=` и для
равенства сравнивают **каноническое строковое представление** scalar (таблица ниже),
лексикографически.

| Тип в `properties` | Каноническая строка для сравнения |
| ------------------ | --------------------------------- |
| string | значение как есть (UTF-8) |
| number | десятичная запись без экспоненты; целые без `.0`; отрицательные с `-` |
| boolean | `true` или `false` (нижний регистр) |
| date (string) | строка **data-timestamp** после нормализации адаптером |

Per-SCM алгоритм — `scm/<upstream>/repository-enumeration/qa.md`.

### `has-branch` и `branches` {#branches}

Критерий `--has-branch` —
[hub § has-branch][scm-repository-selection-has-branch]
(набор имён, разбор argv, равенство строк — только в hub). Поле карточки —
массив `branches`.

Пока задание обогащения `branches` не записало поле, значение `[]` не
сообщает, есть ли у репозитория запрошенные ветки. После **успешной**
записи поле — только имена из `--has-branch`, которые API подтвердил как
существующие, не полный каталог веток репозитория. Успешная запись без
подтверждённых имён — `[]`.

Сбой задания не оставляет карточку в отборе с `[]`: её исключают как
ошибку объекта ([hub § has-branch][scm-repository-selection-has-branch]).

Порядок элементов не нормативен. Одно и то же имя в поле не повторяется.
Наполнение — `scm/<upstream>/repository-enrichment/has-branch.md`. Проверка
набора — `scm/<upstream>/repository-enumeration/has-branch.md`.

### `has-diff` и `hasDiff` {#hasdiff}

Критерий `--has-diff` —
[hub § has-diff][scm-repository-selection-has-diff]
(одна пара, разбор argv, режимы — только в hub). Поле карточки —
`hasDiff`.

Пока задание обогащения `hasDiff` не записало поле, значение `false` не
сообщает, различаются ли рефы. После **успешной** записи `true` — различие
есть, `false` — различия нет, в том числе когда реф не найден.

Сбой задания не оставляет карточку в отборе с `false`: её исключают как
ошибку объекта ([hub § has-diff][scm-repository-selection-has-diff]).

Наполнение — `scm/<upstream>/repository-enrichment/has-diff.md`. Проверка —
`scm/<upstream>/repository-enumeration/has-diff.md`.

### `uid`

Стабильный идентификатор для дедупликации, журнала и внутренних ссылок в процессе
Git Herder. Два репозитория с разными `uid` **не** считаются одним объектом; совпадение
`uid` в одной выборке — одна и та же сущность на SCM.

| `upstream` | JSON-тип `uid` | SSOT формы значения |
| ---------- | -------------- | ------------------- |
| `github` | string | [base-enumeration (GitHub)](../scm/github/base-enumeration.md#uid) |
| `gitlab` | number | [base-enumeration (GitLab)](../scm/gitlab/base-enumeration.md#uid) |
| иные | по спеке upstream | `scm/<upstream>/base-enumeration.md#uid` |

Форма `uid` для каждого `upstream` задаётся **только** в `base-enumeration`
(GitHub — строка из `path` и `name`; GitLab — id проекта из API).

### `url`

Абсолютный URL страницы репозитория в UI SCM. Какое native-поле копировать в
`url` — только `base-enumeration` выбранного `upstream` (ветка `--scm-search`
наполняет карточку по той же таблице).

Если в элементе list значение отсутствует, равно `null` или пустое после trim —
элемент **невалиден**. Задание страницы list завершается ошибкой; повторы и
итог — [`--retries-number` / `--on-error`][cli-on-error].

## Инварианты

- Все девять ключей верхнего уровня **обязательны** в каждой карточке.
- `url` непустой после list; задания обогащения его **не** заменяют.
- `labels` и `branches` — массивы (не `null`); минимум `[]`. `properties` —
  объект (не `null`); минимум `{}`. `hasDiff` — boolean (не `null`).
- Семантика полей карточки **не** дублируется в hub и в
  `repository-enumeration/*` — только ссылки на эту спеку.

## Не описывать здесь

- Базовый list, листинг, обогащение — `scm/<upstream>/base-enumeration.md`,
  `repository-listing/`, `repository-enrichment/`; оркестрация — [scm/index.md](../scm/index.md).
- Таблицы переносимых и extension-опций — [scm-repository-selection.md](scm-repository-selection.md).
- Реализацию в `application/`.

<!-- LINKS -->
[SCM-PLATFORM-TERM]: ../../../glossary/terms/scm-platform.md
[repository-selection-capability]: ../../product-intent/capability/platform/repository-selection.md
[adr-local-eval]: ../../../ADR/ADR-26102001-scm-repository-selection-evaluation.md
[adr-hub-extension]: ../../../ADR/ADR-26102201-scm-selection-hub-extension-specs.md
[adr-timestamp]: ../../../ADR/ADR-26101704-timestamp-formats.md
[scm-repository-selection]: scm-repository-selection.md
[scm-repository-selection-qt]: scm-repository-selection.md#qt-теги
[scm-repository-selection-qa]: scm-repository-selection.md#qa-атрибуты
[scm-repository-selection-has-branch]: scm-repository-selection.md#has-branch
[scm-repository-selection-has-diff]: scm-repository-selection.md#has-diff
[cli-on-error]: ../cli/index.md#повторы-и---on-error
