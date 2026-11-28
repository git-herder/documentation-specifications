# Обогащение `hasDiff` (GitLab)

Одна проверка пары `--has-diff` после листинга и ранней клиентской
фильтрации. Смысл флага и разбор пары — [hub § has-diff][hub-has-diff].
Поле карточки — [карточка § hasDiff][card-has-diff].

## Когда включать

После резолва задан `--has-diff`. Иначе задание **не** ставится в очередь,
и в карточке остаётся `false` из list.

## HTTP

Для **каждой** карточки проекта в наборе **после ранней фильтрации**:

1. `GET /api/v4/projects/:id/repository/compare`
   ([compare branches, tags or commits][gitlab-compare]). В `:id` —
   числовой `uid` карточки. Query: `from` = `source`, `to` = `target`
   (стороны после разбора в hub; percent-encoding UTF-8; `/` в рефе
   кодируют как `%2F`). `from_project_id` и `unidiff` не передают.
   - Режим `...` — `straight=false`.
   - Режим `..` — `straight=true`.
2. Код `200` и JSON-объект. Признак зависит от режима hub:
   - Режим `...`: boolean `compare_same_ref`. Значение `false` — различие
     **есть**, в поле пишут `true`. Значение `true` — различия **нет**, в
     поле пишут `false`. `compare_timeout` не читают. Нет boolean
     `compare_same_ref` — ошибка задания.
   - Режим `..`: массив `diffs`. Непустой массив — различие **есть**, в
     поле пишут `true` (в том числе при `compare_timeout` = `true`).
     Пустой массив и `compare_timeout` не равен `true` — различия **нет**,
     в поле пишут `false`. Пустой массив и `compare_timeout` = `true` —
     ошибка задания. `diffs` не массив — ошибка задания.
3. Код `404` — рефа **нет**. В поле пишут `false`. Это не сбой объекта.
4. Иной код или тело не JSON-объект — ошибка задания.

Поле `hasDiff` **полностью** заменить этим значением. Частичную запись при
ошибке **не** делают: повтор — целое задание ([очередь][queue]).

Шкала прогресса по `X-Total` из [base-enumeration § пагинация][base-pagination]
относится к list проектов. Шаг прогресса этого задания — пара
«карточка × задание» ([scm/index.md][scm-index]).

## Ошибки `GET …/repository/compare`

Повторы — [`--retries-number`][cli-retries], затем
[`--on-error`][cli-on-error]:

| `--on-error` | Действие |
| ------------ | -------- |
| `abort` | Стоп команды |
| `continue` | Карточку **исключить из отбора** как ошибку объекта (не как «различия нет»); в поздний фильтр и в набор целей она не входит; дальше — остальные проекты |

Код `404` в таблицу не входит. Сбой учитывают в журнале и в коде выхода
команды при `continue` ([cli `--on-error`][cli-on-error],
[hub § has-diff][hub-has-diff]).

## Не здесь

- Разбор argv и режимы — hub.
- Проверка на карточке — [enumeration/has-diff.md][enumeration].
- Query list проектов — [listing][listing-index].
- Порядок фаз — [scm/index.md][scm-index].

<!-- LINKS -->
[hub-has-diff]: ../../../platform/scm-repository-selection.md#has-diff
[card-has-diff]: ../../../platform/scm-repository-card.md#hasdiff
[base-pagination]: ../base-enumeration.md#пагинация
[scm-index]: ../../index.md
[cli-retries]: ../../../cli/index.md#повторы-и---on-error
[cli-on-error]: ../../../cli/index.md#--on-error
[queue]: ../../../platform/retrying-queue.md
[enumeration]: ../repository-enumeration/has-diff.md
[listing-index]: ../repository-listing/index.md
[gitlab-compare]: https://docs.gitlab.com/api/repositories/#compare-branches-tags-or-commits
