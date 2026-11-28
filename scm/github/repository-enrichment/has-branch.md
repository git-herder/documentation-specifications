# Обогащение `branches` (GitHub)

Дозагрузка поля `branches` после листинга. Смысл `--has-branch` —
[hub § has-branch][hub-has-branch]. Поле карточки —
[карточка § branches][card-branches].

## Когда включать

После резолва задан хотя бы один `--has-branch`. Иначе задание **не**
ставится в очередь, и в карточке остаётся `[]` из list.

## HTTP {#список-веток}

Для **каждой** карточки репозитория в текущем наборе:

1. Из `uid` карточки (`owner/repo`, [base-enumeration § uid][base-uid])
   выделить `owner` и `repo` (первый `/`). Битый `uid` → поведение
   [`--on-error`][cli-on-error] = `abort`.
2. Собрать все страницы `GET /repos/{owner}/{repo}/branches`
   ([list branches][github-list-branches]). В query только `per_page=100`
   и номер `page`.
3. Тело страницы — JSON-массив. Обход страниц:
   1. Первый запрос — `page=1`.
   2. Если в `Link` первой страницы есть `rel="last"`, из его URL берётся
      номер последней страницы. При номере больше `1` запрашиваются страницы
      `2 … last`.
   3. Если `rel="last"` нет, а `rel="next"` есть, запросы идут по URL
      `rel="next"`, пока такого URL нет.
   4. Если нет ни `last`, ни `next`, достаточно тела первой страницы.
4. Из страниц по порядку взять у элемента непустую строку `name`.
   Повтор того же имени не добавлять: остаётся первое. Элемент без такой
   строки пропустить.
5. Поле `branches` карточки **полностью** заменить этим массивом. Пустой
   перечень имён → `[]`.

Поле записывается один раз, когда собраны все страницы. Ошибка любой
страницы оставляет карточку без этой записи: частичный список не пишется.
Повтор — целое задание ([очередь][queue]), не отдельная страница.

Заголовок `Link` — тот же механизм, что у list GitHub
([base-enumeration § пагинация][base-pagination]). Тело страницы здесь —
массив, не объект с `items`.

## Ошибки списка веток

Повторы [`--retries-number`][cli-retries], затем [`--on-error`][cli-on-error]:

| `--on-error` | Действие |
| ------------ | -------- |
| `abort` | Стоп команды |
| `continue` | У репозитория `branches` не меняем (`[]`); дальше |

Код ответа не `200` или тело не JSON-массив — после повторов по таблице
выше. Такой ответ не подменяется пустым списком веток.

## Не в этом файле

- Разбор argv, набор имён и сравнение — hub.
- Проверка на карточке —
  [enumeration/has-branch.md](../repository-enumeration/has-branch.md).
- Кандидаты list и строка `q` —
  [listing](../repository-listing/index.md).
- Порядок фаз и прогресс очереди — [scm/index.md](../../index.md).
  Шаг прогресса — пара «карточка × задание», не страница веток.

<!-- LINKS -->
[hub-has-branch]: ../../../platform/scm-repository-selection.md#has-branch
[card-branches]: ../../../platform/scm-repository-card.md#branches
[base-uid]: ../base-enumeration.md#uid
[base-pagination]: ../base-enumeration.md#пагинация
[cli-retries]: ../../../cli/index.md#повторы-и---on-error
[cli-on-error]: ../../../cli/index.md#--on-error
[queue]: ../../../platform/retrying-queue.md
[github-list-branches]: https://docs.github.com/en/rest/branches/branches?apiVersion=2026-03-10#list-branches
