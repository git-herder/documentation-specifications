# Обогащение `branches` (GitLab)

Точечная проверка имён `--has-branch` после листинга и ранней клиентской
фильтрации. Смысл флага — [hub § has-branch][hub-has-branch]. Поле карточки —
[карточка § branches][card-branches].

## Когда включать

После резолва задан хотя бы один `--has-branch`. Иначе задание **не**
ставится в очередь, и в карточке остаётся `[]` из list.

## HTTP

Для **каждой** карточки проекта в наборе **после ранней фильтрации** и
для **каждого** имени набора `--has-branch` (после разбора в hub):

1. `GET /api/v4/projects/:id/repository/branches/:branch`
   ([get a single repository branch][gitlab-get-branch]). В `:id` —
   числовой `uid` карточки. `:branch` — имя после percent-encoding UTF-8;
   `/` в имени кодируют как `%2F`. Query не добавлять.
2. Код `200` и JSON-объект с непустой строкой `name` — имя **есть**. В
   поле пишут это `name` (как в ответе). Нет такой строки — ошибка
   задания.
3. Код `404` — имени **нет**. В поле не пишут. Это не сбой объекта.
4. Иной код или тело не JSON-объект — ошибка задания.

Полный список веток проекта (`GET …/repository/branches` без `:branch`)
**не** запрашивают.

Поле `branches` **полностью** заменить массивом подтверждённых имён,
когда проверены **все** имена набора. Ни одного `200` → `[]`. Повтор
того же имени в наборе — одна проверка. Частичный массив при ошибке
**не** пишут: повтор — целое задание ([очередь][queue]), не одно имя.

Шкала прогресса по `X-Total` из [base-enumeration § пагинация][base-pagination]
относится к list проектов. Шаг прогресса этого задания — пара
«карточка × задание» ([scm/index.md][scm-index]).

## Ошибки `GET …/repository/branches/:branch`

Повторы — [`--retries-number`][cli-retries], затем
[`--on-error`][cli-on-error]:

| `--on-error` | Действие |
| ------------ | -------- |
| `abort` | Стоп команды |
| `continue` | Карточку **исключить из отбора** как ошибку объекта (не как «ветки нет»); в поздний фильтр и в набор целей она не входит; дальше — остальные проекты |

Код `404` в таблицу не входит. Сбой учитывают в журнале и в коде выхода
команды при `continue` ([cli `--on-error`][cli-on-error],
[hub § has-branch][hub-has-branch]).

## Не здесь

- Разбор argv, набор имён и сравнение — hub.
- Проверка на карточке —
  [enumeration/has-branch.md][enumeration].
- Query list проектов — [listing][listing-index].
- Порядок фаз — [scm/index.md][scm-index].

<!-- LINKS -->
[hub-has-branch]: ../../../platform/scm-repository-selection.md#has-branch
[card-branches]: ../../../platform/scm-repository-card.md#branches
[base-pagination]: ../base-enumeration.md#пагинация
[scm-index]: ../../index.md
[cli-retries]: ../../../cli/index.md#повторы-и---on-error
[cli-on-error]: ../../../cli/index.md#--on-error
[queue]: ../../../platform/retrying-queue.md
[enumeration]: ../repository-enumeration/has-branch.md
[listing-index]: ../repository-listing/index.md
[gitlab-get-branch]: https://docs.gitlab.com/api/branches/#get-a-single-repository-branch
