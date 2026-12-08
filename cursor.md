# Cursor

1. Settings → Models → API Keys.
2. В поле OpenAI API Key вставь ключ TeamToken.
3. Включи Override OpenAI Base URL и укажи `https://api.teamtoken.store/v1`.
4. Кнопкой «+ Add model» добавь модель по точному имени: `gpt-5.6-sol`.

Cursor не запрашивает список моделей у провайдера, имя вводится вручную. Переопределение занимает слот OpenAI целиком.

Что пойдёт через TeamToken: запросы чата, где выбрана `gpt-5.6-sol`. Tab-автодополнение всегда работает на моделях Cursor, ключ его не трогает. Режим Agent в разных версиях Cursor ведёт себя по-разному: отправь один запрос в Agent с выбранной `gpt-5.6-sol` и посмотри, появился ли расход в кабинете TeamToken по этому ключу.

Подробнее: [teamtoken.store/integrations/cursor](https://teamtoken.store/integrations/cursor?utm_source=github&utm_medium=repo&utm_campaign=repo-agent-configs&utm_content=20261208)
