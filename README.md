# teamtoken-agent-configs

Готовые конфиги, чтобы подключить Codex CLI, Cline, OpenCode и Cursor к GPT через TeamToken. Конфиг агента остаётся прежним, меняются base_url и ключ.

**Нужен ли /v1?** Для Codex CLI, Cline, OpenCode и Cursor да: `https://api.teamtoken.store/v1`. Для клиентов с Anthropic-протоколом нет: `ANTHROPIC_BASE_URL=https://api.teamtoken.store`, путь `/v1/messages` клиент допишет сам.

## Быстрый старт

1. Войди на [app.teamtoken.store](https://app.teamtoken.store/keys?utm_source=github&utm_medium=repo&utm_campaign=repo-agent-configs&utm_content=20261208) через GitHub, Google или Telegram и создай ключ на странице /keys.
2. Положи ключ в переменную окружения. В файлы он не попадает, конфиги ниже читают его из окружения:

   ```bash
   export TEAMTOKEN_KEY="твой_ключ"
   ```

   Чтобы переменная была в каждой новой вкладке терминала, допиши эту строку в `~/.zshrc` или `~/.bashrc`.

3. Скопировать config.toml и проверить ключ curl-командой: оба шага ниже.

| Агент | Файл | base_url |
|---|---|---|
| Codex CLI | [codex/](codex/) | `https://api.teamtoken.store/v1` |
| Cline | [cline.md](cline.md) | `https://api.teamtoken.store/v1` |
| OpenCode | [opencode/opencode.json](opencode/opencode.json) | `https://api.teamtoken.store/v1` |
| Cursor | [cursor.md](cursor.md) | `https://api.teamtoken.store/v1` |
| Anthropic-протокол | ниже | `https://api.teamtoken.store` |

## Codex CLI

Провайдер описывается только в домашнем `~/.codex/config.toml`. Проектный `.codex/config.toml` ключи `model_provider` и `model_providers` игнорирует.

### У тебя уже есть свой config.toml

Затирать его не нужно. Допиши в любое место файла одну секцию, остальное не трогай:

```toml
[model_providers.teamtoken]
name = "TeamToken"
base_url = "https://api.teamtoken.store/v1"
env_key = "TEAMTOKEN_KEY"      # имя переменной, а не сам ключ
wire_api = "responses"         # единственное допустимое значение
```

Дальше выбери, как включать.

**Профилем (удобно переключаться).** Codex 0.134.0 и новее: создай файл `~/.codex/teamtoken.config.toml`:

```toml
model = "gpt-5.6-sol"
model_provider = "teamtoken"
```

Запуск: `codex --profile teamtoken`. Профиль ложится поверх основного конфига, твои `approval_policy`, `sandbox_mode` и прочее остаются. Обычный `codex` работает как раньше. Версию покажет `codex --version`. Если она старше 0.134.0, те же две строки идут в `config.toml` под секцией `[profiles.teamtoken]`.

**По умолчанию для всех запусков.** Допиши две строки в начало `config.toml`, до первой секции в квадратных скобках:

```toml
model = "gpt-5.6-sol"
model_provider = "teamtoken"
```

Если `model` или `model_provider` в корне уже есть, поменяй их значения, а не добавляй вторую строку: TOML не допускает повторов ключей.

### Файла ещё нет

Возьми [codex/config.toml](codex/config.toml) целиком и положи в `~/.codex/config.toml`:

```toml
model = "gpt-5.6-sol"
model_provider = "teamtoken"   # в корне файла, до первой секции

[model_providers.teamtoken]
name = "TeamToken"
base_url = "https://api.teamtoken.store/v1"
env_key = "TEAMTOKEN_KEY"
wire_api = "responses"
```

Codex ходит через этого провайдера в `/v1/responses`, поэтому в base_url нужен `/v1`. Для длинных задач с кодом бери `gpt-6.1-sol`, модель меняется на лету флагом `--model`.

## Cline

Settings → API Provider:

- API Provider: `OpenAI Compatible` (с типом `OpenAI` запросы уйдут не туда)
- Base URL: `https://api.teamtoken.store/v1`
- API Key: твой ключ
- Model ID: `gpt-5.6-sol`

Cline читает файлы проекта и тратит много токенов. Заведи для него отдельный ключ и поставь лимит в USD в кабинете.

## OpenCode

`~/.config/opencode/opencode.json`. Если конфиг уже есть, вложи блок `teamtoken` в существующий `provider`, а не заменяй файл.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "teamtoken": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "TeamToken",
      "options": {
        "baseURL": "https://api.teamtoken.store/v1",
        "apiKey": "{env:TEAMTOKEN_KEY}"
      },
      "models": { "gpt-5.6-sol": {}, "gpt-6.1-sol": {} }
    }
  }
}
```

Модели сами не подтягиваются, перечисли их в `models`. Переключение внутри OpenCode командой `/models`.

## Cursor

1. Settings → Models → API Keys.
2. В поле OpenAI API Key вставь ключ TeamToken.
3. Включи Override OpenAI Base URL и укажи `https://api.teamtoken.store/v1`.
4. Кнопкой «+ Add model» добавь модель по точному имени: `gpt-5.6-sol`.

Cursor не запрашивает список моделей у провайдера, имя вводится вручную. Переопределение занимает слот OpenAI целиком.

Что пойдёт через TeamToken: запросы чата, где выбрана `gpt-5.6-sol`. Tab-автодополнение всегда работает на моделях Cursor, ключ его не трогает. Режим Agent в разных версиях Cursor ведёт себя по-разному: отправь один запрос в Agent с выбранной `gpt-5.6-sol` и посмотри, появился ли расход в кабинете TeamToken по этому ключу.

## Клиенты с Anthropic-протоколом

```bash
export ANTHROPIC_BASE_URL="https://api.teamtoken.store"   # без /v1
export ANTHROPIC_AUTH_TOKEN="$TEAMTOKEN_KEY"
export ANTHROPIC_MODEL="gpt-5.6-sol"
```

Через этот протокол работают GPT и DeepSeek из каталога. Моделей Claude в каталоге TeamToken нет.

## Проверка ключа

**Для Codex CLI** проверяй маршрутом, которым ходит сам Codex:

```bash
curl -sS -i https://api.teamtoken.store/v1/responses \
  -H "Authorization: Bearer $TEAMTOKEN_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-5.6-sol","input":"ping","max_output_tokens":200}'
```

**Для Cline, OpenCode и Cursor:**

```bash
curl -sS -i https://api.teamtoken.store/v1/chat/completions \
  -H "Authorization: Bearer $TEAMTOKEN_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-5.6-sol","max_tokens":200,"messages":[{"role":"user","content":"ping"}]}'
```

В ответе ищи две вещи:

- заголовок `x-teamtoken-cost-usd`: стоимость запроса в долларах (в стриме заголовка нет);
- поле `usage.cost_usd`: та же сумма строкой, например `"0.0000924"`.

Только сумма, без заголовков: убери `-i` и допиши в конец `| jq -r .usage.cost_usd`.

Проверка стоит около $0.0001: ответ на `ping` обошёлся в $0.0000924. Лимит в 200 токенов не даёт ей выйти дороже $0.0002. gpt-5.6-sol сначала рассуждает, и рассуждение тоже входит в лимит. Если пришёл ответ 200 с `cost_usd`, а текст пустой, ключ и маршрут в порядке: модели просто не хватило токенов на текст.

Неуспешный запрос не тарифицируется. Если curl своего маршрута прошёл, а агент нет, ищи ошибку в настройках агента: таблица ниже.

## Если не работает

| Что видишь | Что проверить |
|---|---|
| 401 | Переменная `TEAMTOKEN_KEY` видна процессу агента: export в том же терминале или строка в `~/.zshrc` / `~/.bashrc`. Ключ не отозван в кабинете |
| 404 | В base_url есть `/v1` (для Codex, Cline, OpenCode, Cursor). Для Anthropic-клиентов наоборот, без `/v1` |
| Модель не найдена | Имя совпадает с каталогом без префикса провайдера: `curl -s https://api.teamtoken.store/v1/models -H "Authorization: Bearer $TEAMTOKEN_KEY"` |
| Codex запускается, ответа нет | base_url ведёт на `api.teamtoken.store`, `wire_api = "responses"`, секция провайдера лежит в `~/.codex/config.toml`, а не в проекте. Проверка `/v1/responses` выше проходит |

## Сколько это стоит

Цены на 08.12.2026, в долларах за миллион токенов:

| Модель | Вход, за 1M | Выход, за 1M | Кеш, за 1M |
|---|---|---|---|
| `gpt-5.6-luna` | $0.10 | $0.10 | $0.10 |
| `gpt-5.6-sol` | $0.30 | $0.30 | $0.30 |
| `gpt-5.6-terra` | $0.30 | $0.30 | $0.30 |
| `gpt-6-astra` | $1.00 | $2.00 | $0.50 |
| `gpt-6-luna` | $0.20 | $0.20 | $0.20 |
| `gpt-6-sol` | $1.00 | $2.00 | $0.50 |
| `gpt-6.1-sol` | $1.00 | $2.00 | $0.50 |
| `gpt-6.1-terra` | $1.00 | $2.00 | $0.50 |
| `gpt-6.2-astra` | $0.30 | $0.30 | $0.30 |
| `gpt-6.2-sol` | $0.30 | $0.30 | $0.30 |
| `codex-auto-review` | $0.50 | $0.50 | $0.10 |
| `deepseek-flash` | $0.30 | $1.20 | $0.006 |
| `deepseek-v4-pro` | $1.32 | $3.96 | $0.044 |

Цены всех моделей: [каталог](https://teamtoken.store/?utm_source=github&utm_medium=repo&utm_campaign=repo-agent-configs&utm_content=20261208). Success-rate каждой модели за 30 дней: [/status](https://teamtoken.store/status?utm_source=github&utm_medium=repo&utm_campaign=repo-agent-configs&utm_content=20261208). Документация и OpenAPI: [/docs](https://teamtoken.store/docs/getting-started?utm_source=github&utm_medium=repo&utm_campaign=repo-agent-configs&utm_content=20261208).

Баланс в USD пополняется от $1 картой Visa, Mastercard, Мир или через СБП, без подписки и договора. На каждый ключ ставится лимит в USD, больше лимита ключ не потратит.

## Вопросы

**Нужна ли подписка ChatGPT Plus или Pro?** Нет. Codex CLI работает с ключом TeamToken и предоплаченным балансом.

**Ключ попадёт в гит вместе с конфигом?** Нет. Все файлы читают ключ из переменной `TEAMTOKEN_KEY`, конфиги можно хранить в дотфайлах.

**Как узнать, сколько стоил прогон агента?** Каждый ответ несёт `usage.cost_usd`, расход по дням, моделям и ключам виден в кабинете.

**Есть Claude?** Нет, для текста в каталоге GPT и DeepSeek.

**Моего агента здесь нет.** Открой issue с рабочим конфигом, после проверки добавим его в README с указанием автора.

---
Конфиги обновляются, когда меняется каталог моделей или протокол агента.

Автор: [github.com/GoodSam911](https://github.com/GoodSam911). Я делаю TeamToken. Вопросы о 401, 404 и оплате: support@teamtoken.store.
