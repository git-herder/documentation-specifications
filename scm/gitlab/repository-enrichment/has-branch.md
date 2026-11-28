# Обогащение `branches` (GitLab)

Дозагрузка поля `branches` после листинга. Смысл `--has-branch` —
[hub § has-branch][hub-has-branch]. Поле карточки —
[карточка § branches][card-branches].

## Когда включать

После резолва задан хотя бы один `--has-branch`. Иначе задание **не**
ставится в очередь, и в карточке остаётся `[]` из list.

## HTTP

Для **каждой** карточки проекта в текущем наборе:

1. `GET /api/v4/projects/:id/repository/branches`
   ([list repository branches][gitlab-branches]). В `:id` — числовой `uid`
   карточки. В query только `per_page=100` и `page`.
2. Обход страниц — [base-enumeration § пагинация][base-pagination]
   (`page`, `X-Total`, `X-Total-Pages`) при `per_page=100`. Шкала прогресса
   по `X-Total` из того раздела относится к list проектов. Шаг прогресса
   этого задания — пара «карточка × задание» ([scm/index.md][scm-index]).
3. Тело страницы — JSON-массив. Страницы склеиваются по порядку номеров.
4. У элемента взять непустую строку `name`. Повтор того же имени не
   добавлять: остаётся первое. Элемент без такой строки пропустить.
5. Поле `branches` **полностью** заменить этим массивом. Пустой перечень
   имён → `[]`.

Поле записывается один раз, когда собраны все страницы. Ошибка любой
страницы оставляет карточку без этой записи: частичный список не пишется.
Повтор — целое задание ([очередь][queue]), не отдельная страница.

## Ошибки `GET …/repository/branches`

Повторы — [`--retries-number`][cli-retries], затем
[`--on-error`][cli-on-error]:

| `--on-error` | Действие |
| ------------ | -------- |
| `abort` | Стоп команды |
| `continue` | У этого проекта `branches` не меняем (остаётся `[]`); идём дальше |

Код ответа не `200` или тело не JSON-массив — после повторов по таблице
выше. Пустой перечень веток записывается только при коде `200` и пустом
массиве имён.

## Не здесь

- Разбор argv, набор имён и сравнение — hub.
- Проверка на карточке —
  [enumeration/has-branch.md](../repository-enumeration/has-branch.md).
- Query list проектов — [listing](../repository-listing/index.md).
- Порядок фаз — [scm/index.md][scm-index].

<!-- LINKS -->
[hub-has-branch]: ../../../platform/scm-repository-selection.md#has-branch
[card-branches]: ../../../platform/scm-repository-card.md#branches
[base-pagination]: ../base-enumeration.md#пагинация
[scm-index]: ../../index.md
[cli-retries]: ../../../cli/index.md#повторы-и---on-error
[cli-on-error]: ../../../cli/index.md#--on-error
[queue]: ../../../platform/retrying-queue.md
[gitlab-branches]: https://docs.gitlab.com/api/branches/#list-repository-branches
