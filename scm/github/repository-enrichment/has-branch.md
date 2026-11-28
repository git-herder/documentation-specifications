# Обогащение `branches` (GitHub)

Точечная проверка имён `--has-branch` после листинга и ранней клиентской
фильтрации. Смысл флага — [hub § has-branch][hub-has-branch]. Поле карточки —
[карточка § branches][card-branches].

## Когда включать

После резолва задан хотя бы один `--has-branch`. Иначе задание **не**
ставится в очередь, и в карточке остаётся `[]` из list.

## HTTP {#проверка-ветки}

Для **каждой** карточки репозитория в наборе **после ранней фильтрации**
и для **каждого** имени набора `--has-branch` (после разбора в hub):

1. Из `uid` карточки (`owner/repo`, [base-enumeration § uid][base-uid])
   выделить `owner` и `repo` (первый `/`). Битый `uid` — ошибка задания
   (см. [ошибки](#ошибки-проверки-ветки-ошибки-проверки-ветки)).
2. `GET /repos/{owner}/{repo}/branches/{branch}`
   ([get a branch][github-get-branch]). `{branch}` — имя после
   percent-encoding UTF-8; `/` в имени кодируют как `%2F`. Query не
   добавлять.
3. Код `200` и JSON-объект с непустой строкой `name` — имя **есть**. В
   поле пишут это `name` (как в ответе). Нет такой строки — ошибка
   задания.
4. Код `404` — имени **нет**. В поле не пишут. Это не сбой объекта.
5. Иной код или тело не JSON-объект — ошибка задания.

Полный список веток репозитория (`GET …/branches` без `{branch}`) **не**
запрашивают.

Поле `branches` карточки **полностью** заменить массивом подтверждённых
имён, когда проверены **все** имена набора. Ни одного `200` → `[]`.
Повтор того же имени в наборе — одна проверка. Частичный массив при
ошибке **не** пишут: повтор — целое задание ([очередь][queue]), не одно
имя.

## Ошибки проверки ветки {#ошибки-проверки-ветки}

Повторы [`--retries-number`][cli-retries], затем
[`--on-error`][cli-on-error]:

| `--on-error` | Действие |
| ------------ | -------- |
| `abort` | Стоп команды |
| `continue` | Карточку **исключить из отбора** как ошибку объекта (не как «ветки нет»); в поздний фильтр и в набор целей она не входит; дальше — остальные карточки |

Код `404` в таблицу не входит. Сбой учитывают в журнале и в коде выхода
команды при `continue` ([cli `--on-error`][cli-on-error],
[hub § has-branch][hub-has-branch]).

## Не в этом файле

- Разбор argv, набор имён и сравнение — hub.
- Проверка на карточке —
  [enumeration/has-branch.md][enumeration].
- Кандидаты list и строка `q` —
  [listing][listing-index].
- Порядок фаз и прогресс очереди — [scm/index.md][scm-index].
  Шаг прогресса — пара «карточка × задание», не одно имя ветки.

<!-- LINKS -->
[hub-has-branch]: ../../../platform/scm-repository-selection.md#has-branch
[card-branches]: ../../../platform/scm-repository-card.md#branches
[base-uid]: ../base-enumeration.md#uid
[cli-retries]: ../../../cli/index.md#повторы-и---on-error
[cli-on-error]: ../../../cli/index.md#--on-error
[queue]: ../../../platform/retrying-queue.md
[enumeration]: ../repository-enumeration/has-branch.md
[listing-index]: ../repository-listing/index.md
[scm-index]: ../../index.md
[github-get-branch]: https://docs.github.com/en/rest/branches/branches?apiVersion=2026-03-10#get-a-branch
