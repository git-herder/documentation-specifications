# Обогащение `hasDiff` (GitHub)

Одна проверка пары `--has-diff` после листинга и ранней клиентской
фильтрации. Смысл флага и разбор пары — [hub § has-diff][hub-has-diff].
Поле карточки — [карточка § hasDiff][card-has-diff].

## Когда включать

После резолва задан `--has-diff`. Иначе задание **не** ставится в очередь,
и в карточке остаётся `false` из list.

## HTTP {#сравнение}

Для **каждой** карточки репозитория в наборе **после ранней фильтрации**:

1. Из `uid` карточки (`owner/repo`, [base-enumeration § uid][base-uid])
   выделить `owner` и `repo` (первый `/`). Битый `uid` — ошибка задания
   (см. [ошибки](#ошибки-сравнения-ошибки-сравнения)).
2. `GET /repos/{owner}/{repo}/compare/{basehead}`
   ([compare two commits][github-compare]). `{basehead}` — `source`, три
   точки, `target` (стороны после разбора в hub). Каждый реф —
   percent-encoding UTF-8; `/` в рефе кодируют как `%2F`. Три точки между
   рефами не кодируют: это разделитель API. Режимы `..` и `...` дают
   **один и тот же** запрос: у GitHub один режим сравнения. Query
   (`page`, `per_page`) не добавлять. Списки `commits` и `files` не
   читают.
3. Код `200` и JSON-объект со строкой `status`:
   - `identical` — различия **нет**, в поле пишут `false`;
   - `ahead`, `behind` или `diverged` — различие **есть**, в поле пишут
     `true`;
   - иное значение или нет строки `status` — ошибка задания.
4. Код `404` — рефа **нет**. В поле пишут `false`. Это не сбой объекта.
5. Иной код или тело не JSON-объект — ошибка задания.

Поле `hasDiff` **полностью** заменить этим значением. Частичную запись при
ошибке **не** делают: повтор — целое задание ([очередь][queue]).

## Ошибки сравнения {#ошибки-сравнения}

Повторы [`--retries-number`][cli-retries], затем
[`--on-error`][cli-on-error]:

| `--on-error` | Действие |
| ------------ | -------- |
| `abort` | Стоп команды |
| `continue` | Карточку **исключить из отбора** как ошибку объекта (не как «различия нет»); в поздний фильтр и в набор целей она не входит; дальше — остальные карточки |

Код `404` в таблицу не входит. Сбой учитывают в журнале и в коде выхода
команды при `continue` ([cli `--on-error`][cli-on-error],
[hub § has-diff][hub-has-diff]).

## Не в этом файле

- Разбор argv и режимы — hub.
- Проверка на карточке — [enumeration/has-diff.md][enumeration].
- Кандидаты list и строка `q` — [listing][listing-index].
- Порядок фаз и прогресс очереди — [scm/index.md][scm-index].
  Шаг прогресса — пара «карточка × задание».

<!-- LINKS -->
[hub-has-diff]: ../../../platform/scm-repository-selection.md#has-diff
[card-has-diff]: ../../../platform/scm-repository-card.md#hasdiff
[base-uid]: ../base-enumeration.md#uid
[cli-retries]: ../../../cli/index.md#повторы-и---on-error
[cli-on-error]: ../../../cli/index.md#--on-error
[queue]: ../../../platform/retrying-queue.md
[enumeration]: ../repository-enumeration/has-diff.md
[listing-index]: ../repository-listing/index.md
[scm-index]: ../../index.md
[github-compare]: https://docs.github.com/en/rest/commits/commits?apiVersion=2026-03-10#compare-two-commits
