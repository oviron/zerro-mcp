<div align="center">

<a href="https://github.com/oviron/zerro-mcp"><img src="https://raw.githubusercontent.com/oviron/oviron/main/brand/banner-zerro-mcp.jpg" alt="zerro-mcp: MCP-сервер для бюджета по конвертам Zerro поверх Дзен-мани" width="100%"></a>

[English](README.md) · **Русский**

<p>
  <a href="https://github.com/oviron/zerro-mcp/releases/latest"><img src="https://img.shields.io/github/v/release/oviron/zerro-mcp?style=flat-square&color=4ADE80&logo=github" alt="Последний релиз"></a>
  <a href="https://github.com/oviron/zerro-mcp/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/oviron/zerro-mcp/ci.yml?branch=main&style=flat-square&logo=githubactions&logoColor=white&label=CI" alt="Состояние CI"></a>
  <img src="https://img.shields.io/badge/Node.js-20%2B-162B3D?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js 20 или новее">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/oviron/zerro-mcp?style=flat-square&color=2B6CB0" alt="Лицензия GPL-2.0"></a>
</p>

</div>

# zerro-mcp

[MCP](https://modelcontextprotocol.io)-сервер для бюджета по конвертам в
[Zerro](https://zerro.app), открытом веб-клиенте [Дзен-мани](https://zenmoney.app). ИИ-агент
читает бюджет таким, каким его показывает Zerro (конверты, «Не распределено», перерасход,
цели), а с вашего разрешения и меняет его, без браузера. Сервер нужен тем, кто уже ведёт
бюджет в Zerro.

Цифры совпадают с Zerro, потому что сервер не повторяет его формулы, а запускает его
собственное расчётное ядро.

**Статус:** бета. Нужен Node.js 20 или новее; CI проверяет сервер на Linux с Node.js 20, 22
и 24.

## Пример

> **Вы:** У меня в ноябре перерасход на еду? Если да, покрой его.

Агент вызывает `get_envelopes`:

```text
Categories
  Food [tag#food] leftover 0 RUB · assigned 1,000 RUB · activity -1,200 RUB · available -200 RUB
  Home [tag#home] leftover 0 RUB · assigned 500 RUB · activity 0 RUB · available 500 RUB
```

затем `cover_overspend`, который сначала только показывает, что изменится:

```text
Budget changes (own assignment per envelope):
- 2026-11 Food [tag#food]: 1,000 RUB → 1,200 RUB
Envelopes in 2026-11 (with children):
- Food: assigned 1,000 RUB → 1,200 RUB, available -200 RUB → 0 RUB
To be assigned in 2026-11: 48,500 RUB → 48,300 RUB

To write, call again with the same arguments and confirm="7dd1f7dac5957734".
```

Второй вызов с этим кодом подтверждения записывает изменение и отвечает
`Written and confirmed on the server.` Это настоящий вывод сервера на вымышленном бюджете из
его тестов, с сокращениями. Сервер отвечает по-английски, агент пересказывает на вашем языке.

## Что сервер читает и что меняет

| | По умолчанию | С `ZERRO_MCP_WRITE=1` |
|---|---|---|
| Операции, категории | читает | читает |
| Счета | читает | читает; **может создать** служебный счёт Zerro |
| Конверты, цели, итоги месяца | читает | читает |
| Выделенные на конверты суммы | читает | **меняет** |
| Цели, настройки конвертов, операции | не меняет | не меняет |

- Запись включена, если `ZERRO_MCP_WRITE` равна `1`, `true` или `yes`. Без переменной или с
  любым другим значением инструментов записи для клиента просто нет.
- Zerro хранит бюджет в служебном счёте внутри Дзен-мани (см.
  [Как это устроено](#как-это-устроено)). Если такого счёта у вас ещё нет, первая запись создаст
  его, как это делает сам Zerro. Другие ваши счета сервер не меняет.
- Сам токен Дзен-мани бюджетом не ограничен: это токен, с которым работает Zerro, и он
  открывает весь аккаунт Дзен-мани. Храните его как пароль.
- При чтении данные Дзен-мани хранятся только в памяти. Каждая запись ещё и сохраняет на диск
  журнал с заменёнными и отправленными строками, в том числе суммами бюджета, в
  `ZERRO_MCP_STATE_DIR/journal`.
- Сервер обращается только к API Дзен-мани. Ответы инструментов получают ваш MCP-клиент и
  языковая модель, с которой он работает.

## Установка

1. Войдите на [zerro.app](https://zerro.app) и скопируйте токен со страницы
   <https://zerro.app/token>.
2. Добавьте сервер в свой MCP-клиент: Claude Code, Claude Desktop, Cursor или Codex. Клиент
   хранит токен в своём конфиге открытым текстом, поэтому не вписывайте его в файл проекта,
   который может попасть в репозиторий.

**Claude Code** (bash или zsh; после первой команды вставьте токен: он не отображается и не
попадает в историю команд)

```bash
read -rs ZENMONEY_TOKEN
```

```bash
claude mcp add --scope user --env ZENMONEY_TOKEN="$ZENMONEY_TOKEN" --transport stdio zerro -- \
  npx -y --allow-remote=root --package=https://github.com/oviron/zerro-mcp/releases/download/v0.1.2/zerro-mcp-0.1.2.tgz zerro-mcp
```

**Claude Desktop** (Settings → Developer → Edit Config, `claude_desktop_config.json`) и
**Cursor** (`~/.cursor/mcp.json`); вместо `your-token` подставьте токен

```json
{
  "mcpServers": {
    "zerro": {
      "command": "npx",
      "args": [
        "-y",
        "--allow-remote=root",
        "--package=https://github.com/oviron/zerro-mcp/releases/download/v0.1.2/zerro-mcp-0.1.2.tgz",
        "zerro-mcp"
      ],
      "env": { "ZENMONEY_TOKEN": "your-token" }
    }
  }
}
```

**Codex** (`~/.codex/config.toml`); вместо `your-token` подставьте токен

```toml
[mcp_servers.zerro]
command = "npx"
args = [
  "-y",
  "--allow-remote=root",
  "--package=https://github.com/oviron/zerro-mcp/releases/download/v0.1.2/zerro-mcp-0.1.2.tgz",
  "zerro-mcp",
]
env = { ZENMONEY_TOKEN = "your-token" }
```

3. Перезапустите клиент и попросите: «Покажи мой бюджет Zerro за этот месяц».

В реестре npm пакета нет: `npx` берёт его из релиза на GitHub. npm 12 не ставит пакеты по
ссылке без явного разрешения, поэтому нужен `--allow-remote=root`. Пакет состоит из одного
файла и не скачивает зависимостей.

Чтобы разрешить изменения, сначала прочитайте [Как работает запись](#как-работает-запись),
затем добавьте туда же, где задан токен, переменную `ZERRO_MCP_WRITE` со значением `1`.
Включайте запись только на одной машине.

<details>
<summary>Запуск из клона</summary>

```bash
git clone https://github.com/oviron/zerro-mcp
cd zerro-mcp
npm ci
npm run build
```

В конфиге клиента укажите `node` в `command` и `/path/to/zerro-mcp/build/index.js`
единственным аргументом в `args`.

</details>

## Инструменты

Чтение:

| Инструмент | Что даёт |
|---|---|
| `get_envelopes` | Конверты месяца по группам Zerro: остаток с прошлого месяца, выделено, движение и доступно, отдельно и вместе с вложенными, плюс цель |
| `get_month_summary` | Итоги месяца: деньги в бюджете, «Не распределено» и его состояние, перерасход, выделено на будущие месяцы |
| `get_envelope_activity` | Операции, из которых сложилось движение конверта, с разбивкой как в Zerro |
| `get_goals` | Действующие цели месяца, сколько ещё нужно каждому конверту, прогресс |
| `sync_data` | Получить данные из Дзен-мани сейчас |

Запись, только если её включает `ZERRO_MCP_WRITE`:

| Инструмент | Что делает |
|---|---|
| `set_envelope_budget` | Задаёт сумму, выделенную на конверт в этом месяце, как при вводе в Zerro |
| `move_envelope_funds` | Переносит сумму между конвертами, а также из «Не распределено» и обратно |
| `cover_overspend` | Покрывает перерасход одного конверта или всех сразу |

Конверт указывается по id (`tag#...`, `payee#...`, `merchant#...`, `account#...`) или по
точному названию; если название неоднозначно, сервер вернёт варианты. Месяц пишется как
`YYYY-MM` в пределах, которые есть в Zerro.

## Настройка

| Переменная | По умолчанию | Значение |
|---|---|---|
| `ZENMONEY_TOKEN` | нет, обязательна | Токен API Дзен-мани |
| `ZERRO_MCP_WRITE` | выключено | `1`, `true` или `yes` добавляет инструменты записи |
| `ZERRO_DISPLAY_CURRENCY` | валюта Дзен-мани | Валюта итогов месяца (свой выбор Zerro хранит в браузере) |
| `ZERRO_SYNC_TTL` | `30` | Если данные старше стольких секунд, инструменты сначала обновляют их |
| `ZENMONEY_API_URL` | `https://api.zenmoney.ru` | или `https://api.zenmoney.app` |
| `ZENMONEY_TIMEOUT` | `60` | Сколько секунд ждать Дзен-мани |
| `ZERRO_MCP_STATE_DIR` | `~/.local/state/zerro-mcp` | Блокировка записи и журналы |

## Как это устроено

Zerro хранит бюджет внутри Дзен-мани: выделенные суммы, цели и настройки конвертов лежат
JSON-документами в напоминаниях скрытого счёта `🤖 [Zerro Data]`. Всё остальное (остатки,
доступно, «Не распределено») вычисляется по операциям. Сервер получает те же данные и
запускает расчётное ядро Zerro, взятое из его репозитория без изменений; точный коммит указан
в [NOTICE.md](NOTICE.md).

### Как работает запись

В Дзен-мани нет условной записи: документ заменяется той копией, у которой новее метка
времени, а бюджет месяца Zerro пишет одним документом. Поэтому каждый инструмент записи
работает в два вызова:

1. Без `confirm` он получает данные, готовит изменение действием самого Zerro (тем же кодом,
   что и кнопки в Zerro), применяет его в памяти и возвращает результат: что меняется, какими
   станут конверты и «Не распределено», и код подтверждения.
2. С `confirm: <код>` он снова получает данные и пересчитывает. Если что-то сдвинулось
   (новые операции, курсы, чужая правка), код уже не подходит, и вместо записи придёт новый
   предпросмотр. Иначе сервер отправляет изменение, снова получает данные и проверяет, что
   каждая отправленная строка лежит на сервере в том же виде, а суммы всех месяцев точно
   такие, как в предпросмотре.

Чем всё закончилось, говорит `status` в ответе:

| `status` | Значение |
|---|---|
| `confirmed` | Записано, на сервере ровно то, что было в предпросмотре |
| `written_figures_changed` | Записано как задумано, но суммы тем временем изменились из-за других данных; в ответе текущие суммы |
| `unconfirmed` | На сервере не то состояние, которое ожидалось; смотрите журнал |
| `unverified` | Проверить состояние не удалось; смотрите журнал |

Каждая запись оставляет личный журнал в `ZERRO_MCP_STATE_DIR/journal`: какими строки были до
неё, что отправлено и чем закончилось. Если имя журнала так и осталось `*.open.json`, итог
записи не подтверждён. Если ответ потерялся, сервер ничего не повторяет сам:
он получает данные и сообщает, что видит.

## Ограничения

- Пока идёт запись, бюджет в Zerro никто не должен править, а в открытой вкладке Zerro не
  должно быть неотправленных изменений. Сервер не видит правок, которые вкладка ещё не
  отправила.
- Включайте запись только на одной машине и задайте всем процессам на ней один и тот же
  `ZERRO_MCP_STATE_DIR` (подходит значение по умолчанию, иначе укажите абсолютный путь).
  Блокировка записи лежит файлом в этой папке: пока пишет один процесс, запись из другого
  завершается ошибкой. Две машины или две разные папки ничто не согласует.
- Это не собственный бюджет Дзен-мани по категориям, который показывают его приложения.
  Исключение: если в Zerro выбраны бюджеты Дзен-мани, инструменты записи меняют именно их,
  как и сам Zerro.
- Для самих данных Дзен-мани (счета, операции, категории) нужен отдельный MCP-сервер
  Дзен-мани.
- Инструмента отмены нет. Прежние строки остаются в журнале.

## Обновление и удаление

**Обновление:** версия записана в ссылке, поэтому само ничего не обновляется. Возьмите новую
версию в [релизах](https://github.com/oviron/zerro-mcp/releases), замените её в обоих местах
ссылки и перезапустите клиент. Что изменилось, написано в [CHANGELOG.md](CHANGELOG.md).

**Удаление:** `claude mcp remove zerro`, `codex mcp remove zerro` или удалите запись `zerro`
из JSON клиента. Если вы включали запись, останется папка `~/.local/state/zerro-mcp` с
журналами, в них есть данные бюджета; удалите её, когда журналы станут не нужны. Сам бюджет
остаётся в Дзен-мани.

**Токен:** удаление сервера не отзывает токен, и команды для этого у сервера нет. В
[описании API Дзен-мани](https://github.com/zenmoney/ZenPlugins/wiki/ZenMoney-API) способ
отозвать токен тоже не назван, поэтому уберите его из всех конфигов, куда вставляли.

## Если что-то не работает

| Сообщение | Что делать |
|---|---|
| `EALLOWREMOTE`, `Fetching packages of type "remote" have been disabled` | npm 12 без `--allow-remote=root` в аргументах; добавьте его, как показано выше |
| `ZENMONEY_TOKEN is required` | Клиент не передал токен; проверьте `env` в его конфиге |
| `ZenMoney API refused the request (HTTP 401)` | Дзен-мани не принял токен; скопируйте текущий с <https://zerro.app/token> |
| `"..." matches several envelopes; pass the id` | Возьмите один из id, перечисленных в сообщении |
| `Another zerro-mcp process (pid ...) is writing` | Немного подождите и повторите |
| `A previous write (pid ...) ended without releasing the lock` | Процесс оборвался посреди записи. Проверьте бюджет и журналы `*.open.json`, затем удалите файл блокировки, названный в сообщении |
| `Refusing to write: Zerro's stored data looks damaged` | Один месяц сохранён дважды или документ испорчен; сначала исправьте это в Zerro |

## Разработка

```bash
npm ci
npm run typecheck
npm test        # фикстуры и поддельный сервер Дзен-мани, без сети
npm run build   # один самодостаточный build/index.js
```

Ядро лежит в `vendor/zerro-core` без изменений; импортирует его только `src/core.ts`. Чтобы
обновить ядро, скопируйте `src/zerro-core` из более нового коммита Zerro (без тестов),
обновите `NOTICE.md`, запустите проверки и сравните несколько конвертов и итоги месяца с
zerro.app на тех же данных.

[Участие в разработке](https://github.com/oviron/.github/blob/main/CONTRIBUTING.md) ·
[Безопасность](https://github.com/oviron/.github/blob/main/SECURITY.md)

## Связанные проекты

- [slack-personal-mcp](https://github.com/oviron/slack-personal-mcp): Slack с вашим личным токеном
- [yandex-station-mcp](https://github.com/oviron/yandex-station-mcp): речь и команды для Яндекс Станций
- [xiaomi-cloud-mcp](https://github.com/oviron/xiaomi-cloud-mcp): устройства Xiaomi Mi Home через облако
- [tuya-sharing-mcp](https://github.com/oviron/tuya-sharing-mcp): устройства Tuya из Smart Life и Tuya Smart

## Лицензия и авторы

GPL-2.0-only, как у [Zerro](https://github.com/ardov/zerro) Алексея Ардова, чьё ядро входит в
этот сервер. Подробности в [NOTICE.md](NOTICE.md). Это независимый проект, не связанный
с командами Zerro и Дзен-мани.
