<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Процесс проектирования и нормализации базы данных</span></h1><p><strong><span>Проект:</span></strong><span> Планировщик встреч с друзьями</span><br><strong><span>Лабораторная работа № 4:</span></strong><span> Моделирование данных: проектирование и нормализация реляционной базы данных</span><br><strong><span>СУБД:</span></strong><span> SQLite</span><br><strong><span>Нормальная форма:</span></strong><span> 3NF (третья нормальная форма)</span></p><h2><span>1. Исходная (денормализованная) структура</span></h2><p><span>Для демонстрации процесса нормализации рассмотрим условную таблицу, в которой информация о встречах, пользователях, участниках и голосовании хранится совместно.</span></p><p><code><span>Meetings_Flat (meeting_id, title, location, created_by, username, participant_name, proposed_datetime, vote)</span></code></p><p><strong><span>Проблемы исходной структуры:</span></strong></p><ul><li><p><strong><span>Избыточность:</span></strong><span> названия встреч, места проведения и имена пользователей повторяются в нескольких записях.</span></p></li><li><p><strong><span>Аномалия обновления:</span></strong><span> при изменении имени пользователя необходимо изменять несколько строк.</span></p></li><li><p><strong><span>Аномалия удаления:</span></strong><span> при удалении последней записи голосования можно потерять сведения о встрече.</span></p></li><li><p><strong><span>Аномалия вставки:</span></strong><span> сложно сохранить информацию о встрече, когда ещё нет участников и голосов.</span></p></li></ul><p><span>Для устранения этих проблем выполнена нормализация базы данных.</span></p><h2><span>2. Нормализация до 1NF (первая нормальная форма)</span></h2><p><strong><span>Цель:</span></strong><span> обеспечить атомарность атрибутов и устранить повторяющиеся группы значений.</span></p><p><strong><span>Что было не так:</span></strong></p><p><span>В исходной ненормализованной структуре могли храниться списки участников и дат в отдельных полях:</span></p><ul><li><p><code><span>participants = "Анна, Иван, Мария"</span></code></p></li><li><p><code><span>dates = "10.11, 11.11"</span></code></p></li></ul><p><span>Такие списки нарушают принцип атомарности значений.</span></p><p><strong><span>Наши действия:</span></strong></p><ul><li><p><span>Выделили данные пользователей в таблицу </span><code><span>Users</span></code><span>.</span></p></li><li><p><span>Выделили участие пользователей во встречах в таблицу </span><code><span>Participants</span></code><span>.</span></p></li><li><p><span>Выделили варианты даты и времени в таблицу </span><code><span>DateOptions</span></code><span>.</span></p></li><li><p><span>Выделили голоса в таблицу </span><code><span>Votes</span></code><span>.</span></p></li><li><p><span>Каждая запись получила первичный ключ.</span></p></li><li><p><span>Каждый атрибут хранит одно значение.</span></p></li></ul><p><strong><span>Результат:</span></strong><span> повторяющиеся группы устранены, данные представлены атомарными значениями. Структура соответствует 1NF.</span></p><h2><span>3. Нормализация до 2NF (вторая нормальная форма)</span></h2><p><strong><span>Цель:</span></strong><span> устранить частичные функциональные зависимости неключевых атрибутов от составных кандидатных ключей.</span></p><p><strong><span>Что было не так:</span></strong></p><p><span>Рассмотрим условную таблицу участия с составным ключом </span><code><span>(meeting_id, user_id)</span></code><span> и дополнительными полями </span><code><span>username</span></code><span> и </span><code><span>meeting_title</span></code><span>.</span></p><p><span>В ней возникают частичные зависимости:</span></p><ul><li><p><code><span>username</span></code><span> зависит от </span><code><span>user_id</span></code><span>.</span></p></li><li><p><code><span>meeting_title</span></code><span> зависит от </span><code><span>meeting_id</span></code><span>.</span></p></li></ul><p><strong><span>Наши действия:</span></strong></p><ul><li><p><span>Создали таблицу </span><code><span>Users</span></code><span> для сведений о пользователях.</span></p></li><li><p><span>Создали таблицу </span><code><span>Meetings</span></code><span> для сведений о встречах.</span></p></li><li><p><span>В </span><code><span>Participants</span></code><span> оставили идентификатор участия </span><code><span>participant_id</span></code><span> и внешние ключи </span><code><span>meeting_id</span></code><span>, </span><code><span>user_id</span></code><span>.</span></p></li><li><p><span>Добавили ограничение </span><code><span>UNIQUE(meeting_id, user_id)</span></code><span>, запрещающее повторное участие одного пользователя в одной встрече.</span></p></li></ul><p><strong><span>Результат:</span></strong><span> сведения о пользователях и встречах не дублируются в </span><code><span>Participants</span></code><span>. Частичные зависимости устранены, таблицы соответствуют 2NF.</span></p><h2><span>4. Нормализация до 3NF (третья нормальная форма)</span></h2><p><strong><span>Цель:</span></strong><span> устранить недопустимые транзитивные функциональные зависимости.</span></p><p><strong><span>Что было не так:</span></strong></p><p><span>Предположим, что таблица </span><code><span>Votes</span></code><span> содержала бы не только </span><code><span>vote_id</span></code><span> и </span><code><span>participant_id</span></code><span>, но и продублированное имя пользователя </span><code><span>username</span></code><span>.</span></p><p><span>Имя пользователя можно определить через участника и связанную с ним запись в </span><code><span>Users</span></code><span>. Хранение </span><code><span>username</span></code><span> непосредственно в </span><code><span>Votes</span></code><span> создавало бы избыточность и зависимость неключевого атрибута от другого неключевого атрибута.</span></p><p><strong><span>Наши действия:</span></strong></p><ul><li><p><span>Данные пользователей хранятся в </span><code><span>Users</span></code><span>.</span></p></li><li><p><span>Сведения о встречах — в </span><code><span>Meetings</span></code><span>.</span></p></li><li><p><span>Таблица </span><code><span>Participants</span></code><span> связывает пользователей со встречами.</span></p></li><li><p><span>Таблица </span><code><span>DateOptions</span></code><span> хранит варианты даты и времени, включая признак итогового варианта </span><code><span>is_final</span></code><span>.</span></p></li><li><p><span>Таблица </span><code><span>Votes</span></code><span> содержит ссылки на участника и вариант даты без дублирования сведений о пользователе или встрече.</span></p></li></ul><p><strong><span>Результат:</span></strong><span> данные разделены по сущностям, а недопустимые транзитивные зависимости не включены в итоговую модель. Структура соответствует 3NF.</span></p><h2><span>5. Реализация связей «многие ко многим» (M</span><span>)</span></h2><p><span>В предметной области выделены две связи типа «многие ко многим».</span></p><h3><span>5.1. Users и Meetings</span></h3><p><span>Один пользователь может участвовать в нескольких встречах, а одна встреча может содержать нескольких пользователей.</span></p><p><span>Для реализации используется промежуточная таблица:</span></p><p><code><span>Participants (participant_id PK, meeting_id FK, user_id FK)</span></code></p><p><span>Ограничение </span><code><span>UNIQUE(meeting_id, user_id)</span></code><span> предотвращает повторное добавление пользователя в одну встречу.</span></p><p><span>Отдельная связь </span><code><span>Meetings.created_by → Users.user_id</span></code><span> определяет создателя встречи.</span></p><h3><span>5.2. Participants и DateOptions</span></h3><p><span>Один участник может голосовать за несколько предложенных дат, а один вариант может получить несколько голосов.</span></p><p><span>Для реализации используется таблица:</span></p><p><code><span>Votes (vote_id PK, participant_id FK, option_id FK, created_at)</span></code></p><p><span>Ограничение </span><code><span>UNIQUE(participant_id, option_id)</span></code><span> запрещает дублирование голоса одного участника за один вариант.</span></p><p><span>Дополнительные триггеры проверяют, что участник и выбранный вариант даты относятся к одной встрече.</span></p><h2><span>6. Финальная нормализованная схема</span></h2><p><span>В результате проектирования сформированы пять таблиц.</span></p><h3><span>Users</span></h3><ul><li><p><code><span>user_id</span></code><span> — INTEGER, PRIMARY KEY</span></p></li><li><p><code><span>username</span></code><span> — TEXT, NOT NULL, UNIQUE</span></p></li><li><p><code><span>email</span></code><span> — TEXT, NOT NULL, UNIQUE</span></p></li><li><p><code><span>created_at</span></code><span> — TEXT, NOT NULL, DEFAULT</span></p></li></ul><h3><span>Meetings</span></h3><ul><li><p><code><span>meeting_id</span></code><span> — INTEGER, PRIMARY KEY</span></p></li><li><p><code><span>title</span></code><span> — TEXT, NOT NULL, CHECK</span></p></li><li><p><code><span>description</span></code><span> — TEXT</span></p></li><li><p><code><span>location</span></code><span> — TEXT</span></p></li><li><p><code><span>created_at</span></code><span> — TEXT, NOT NULL, DEFAULT</span></p></li><li><p><code><span>created_by</span></code><span> — INTEGER, NOT NULL, FK → Users.user_id</span></p></li></ul><h3><span>Participants</span></h3><ul><li><p><code><span>participant_id</span></code><span> — INTEGER, PRIMARY KEY</span></p></li><li><p><code><span>meeting_id</span></code><span> — INTEGER, NOT NULL, FK → Meetings.meeting_id</span></p></li><li><p><code><span>user_id</span></code><span> — INTEGER, NOT NULL, FK → Users.user_id</span></p></li><li><p><code><span>UNIQUE(meeting_id, user_id)</span></code></p></li></ul><h3><span>DateOptions</span></h3><ul><li><p><code><span>option_id</span></code><span> — INTEGER, PRIMARY KEY</span></p></li><li><p><code><span>meeting_id</span></code><span> — INTEGER, NOT NULL, FK → Meetings.meeting_id</span></p></li><li><p><code><span>proposed_datetime</span></code><span> — TEXT, NOT NULL</span></p></li><li><p><code><span>created_at</span></code><span> — TEXT, NOT NULL, DEFAULT</span></p></li><li><p><code><span>is_final</span></code><span> — INTEGER, NOT NULL, DEFAULT 0, CHECK (0 или 1)</span></p></li><li><p><code><span>UNIQUE(meeting_id, proposed_datetime)</span></code></p></li></ul><p><span>Поле </span><code><span>is_final</span></code><span> используется для обозначения окончательно выбранного варианта.</span></p><p><span>Дополнительный уникальный частичный индекс позволяет установить </span><strong><span>не более одного</span></strong><span> итогового варианта для каждой встречи.</span></p><h3><span>Votes</span></h3><ul><li><p><code><span>vote_id</span></code><span> — INTEGER, PRIMARY KEY</span></p></li><li><p><code><span>participant_id</span></code><span> — INTEGER, NOT NULL, FK → Participants.participant_id</span></p></li><li><p><code><span>option_id</span></code><span> — INTEGER, NOT NULL, FK → DateOptions.option_id</span></p></li><li><p><code><span>created_at</span></code><span> — TEXT, NOT NULL, DEFAULT</span></p></li><li><p><code><span>UNIQUE(participant_id, option_id)</span></code></p></li></ul><h3><span>Связи между таблицами</span></h3><ol start="1"><li><p><span>Users → Meetings (1</span><span>)</span></p></li><li><p><span>Users → Participants (1</span><span>)</span></p></li><li><p><span>Meetings → Participants (1</span><span>)</span></p></li><li><p><span>Meetings → DateOptions (1</span><span>)</span></p></li><li><p><span>Participants → Votes (1</span><span>)</span></p></li><li><p><span>DateOptions → Votes (1</span><span>)</span></p></li></ol><p><span>Все шесть связей реализуются через внешние ключи.</span></p><h3><span>ER-диаграмма</span></h3><p><a href="https://github.com/lizcko/friends-meeting-planner-srs/blob/fix/lab4-compliance/docs/database/er_diagram.png"><span>Посмотреть ER-диаграмму (PNG)</span></a></p><p><a href="https://github.com/lizcko/friends-meeting-planner-srs/blob/fix/lab4-compliance/docs/database/er_diagram.svg"><span>Посмотреть ER-диаграмму (SVG)</span></a></p><h2><span>7. Реализация и проверка в SQLite</span></h2><p><span>Для реализации базы данных подготовлены следующие файлы:</span></p><ul><li><p><code><span>database/schema.sql</span></code><span> — создание таблиц, первичных и внешних ключей, ограничений, индексов и триггеров.</span></p></li><li><p><code><span>database/seed_data.sql</span></code><span> — тестовые данные.</span></p></li><li><p><code><span>database/normalization.md</span></code><span> — документация нормализации базы данных.</span></p></li></ul><h3><span>Тестовые данные</span></h3>
Таблица | Количество записей
-- | --
Users | 3
Meetings | 2
Participants | 5
DateOptions | 4
Votes | 7

<p><span>В тестовых данных указаны места проведения встреч и отмечены итоговые варианты даты.</span></p><h3><span>Обеспечение целостности</span></h3><p><span>Для целостности данных используются:</span></p><ul><li><p><code><span>PRIMARY KEY</span></code><span> — уникальная идентификация записей.</span></p></li><li><p><code><span>FOREIGN KEY</span></code><span> — обеспечение ссылочной целостности.</span></p></li><li><p><code><span>NOT NULL</span></code><span> — обязательность заполнения атрибутов.</span></p></li><li><p><code><span>UNIQUE</span></code><span> — предотвращение дублирования.</span></p></li><li><p><code><span>CHECK</span></code><span> — контроль допустимых значений.</span></p></li><li><p><code><span>ON DELETE CASCADE</span></code><span> — удаление зависимых записей.</span></p></li><li><p><code><span>CREATE INDEX</span></code><span> — оптимизация запросов.</span></p></li><li><p><code><span>CREATE TRIGGER</span></code><span> — контроль дополнительных бизнес-правил.</span></p></li></ul><p><span>Созданы четыре триггера:</span></p><ol start="1"><li><p><span>Проверка принадлежности участника и даты одной встрече при добавлении голоса.</span></p></li><li><p><span>Аналогичная проверка при изменении голоса.</span></p></li><li><p><span>Запрет переноса участника с уже существующими голосами в другую встречу.</span></p></li><li><p><span>Запрет переноса варианта даты с голосами в другую встречу.</span></p></li></ol><h3><span>Проверка базы данных</span></h3><p><span>Для тестирования необходимо последовательно выполнить </span><code><span>schema.sql</span></code><span> и </span><code><span>seed_data.sql</span></code><span> в SQLite с включённой проверкой внешних ключей.</span></p><p><span>Основные проверки:</span></p><ul><li><p><code><span>PRAGMA foreign_key_check;</span></code><span> — выявление нарушений ссылочной целостности.</span></p></li><li><p><span>Попытка добавить повторного участника.</span></p></li><li><p><span>Попытка добавить повторную дату одной встречи.</span></p></li><li><p><span>Попытка повторно проголосовать за один вариант.</span></p></li><li><p><span>Попытка проголосовать за дату другой встречи.</span></p></li><li><p><span>Попытка установить два итоговых варианта одной встречи.</span></p></li></ul><p><span>Корректная схема должна отклонять такие недопустимые операции.</span></p><h2><span>8. Заключение</span></h2><p><span>В результате лабораторной работы спроектирована реляционная база данных SQLite для приложения «Планировщик встреч с друзьями».</span></p><p><span>Проведён анализ предметной области, определены пять основных сущностей, построена ER-диаграмма и выполнена нормализация до третьей нормальной формы (3NF).</span></p><p><span>Созданы SQL-скрипты для формирования структуры базы данных и заполнения тестовыми записями. Применены первичные и внешние ключи, ограничения уникальности, индексы и триггеры.</span></p><p><span>Разработанная структура уменьшает избыточность данных, повышает их целостность и служит основой для дальнейшего развития приложения.</span></p><p><span>Текущее веб-приложение использует </span><code><span>localStorage</span></code><span>. Подключение спроектированной SQLite-базы к веб-приложению не входит в реализованную часть лабораторной работы № 4.</span></p></body></html><!--EndFragment-->
</body>
</html># Процесс проектирования и нормализации базы данных

**Проект:** Планировщик встреч с друзьями  
**Лабораторная работа № 4:** Моделирование данных: проектирование и нормализация реляционной базы данных  
**СУБД:** SQLite  
**Нормальная форма:** 3NF (третья нормальная форма)

## 1. Исходная (денормализованная) структура

Для демонстрации процесса нормализации рассмотрим условную таблицу, в которой информация о встречах, пользователях, участниках и голосовании хранится совместно.

`Meetings_Flat (meeting_id, title, location, created_by, username, participant_name, proposed_datetime, vote)`

**Проблемы исходной структуры:**

- **Избыточность:** названия встреч, места проведения и имена пользователей повторяются в нескольких записях.
- **Аномалия обновления:** при изменении имени пользователя необходимо изменять несколько строк.
- **Аномалия удаления:** при удалении последней записи голосования можно потерять сведения о встрече.
- **Аномалия вставки:** сложно сохранить информацию о встрече, когда ещё нет участников и голосов.

Для устранения этих проблем выполнена нормализация базы данных.

## 2. Нормализация до 1NF (первая нормальная форма)

**Цель:** обеспечить атомарность атрибутов и устранить повторяющиеся группы значений.

**Что было не так:**

В исходной ненормализованной структуре могли храниться списки участников и дат в отдельных полях:

- `participants = "Анна, Иван, Мария"`
- `dates = "10.11, 11.11"`

Такие списки нарушают принцип атомарности значений.

**Наши действия:**

- Выделили данные пользователей в таблицу `Users`.
- Выделили участие пользователей во встречах в таблицу `Participants`.
- Выделили варианты даты и времени в таблицу `DateOptions`.
- Выделили голоса в таблицу `Votes`.
- Каждая запись получила первичный ключ.
- Каждый атрибут хранит одно значение.

**Результат:** повторяющиеся группы устранены, данные представлены атомарными значениями. Структура соответствует 1NF.

## 3. Нормализация до 2NF (вторая нормальная форма)

**Цель:** устранить частичные функциональные зависимости неключевых атрибутов от составных кандидатных ключей.

**Что было не так:**

Рассмотрим условную таблицу участия с составным ключом `(meeting_id, user_id)` и дополнительными полями `username` и `meeting_title`.

В ней возникают частичные зависимости:

- `username` зависит от `user_id`.
- `meeting_title` зависит от `meeting_id`.

**Наши действия:**

- Создали таблицу `Users` для сведений о пользователях.
- Создали таблицу `Meetings` для сведений о встречах.
- В `Participants` оставили идентификатор участия `participant_id` и внешние ключи `meeting_id`, `user_id`.
- Добавили ограничение `UNIQUE(meeting_id, user_id)`, запрещающее повторное участие одного пользователя в одной встрече.

**Результат:** сведения о пользователях и встречах не дублируются в `Participants`. Частичные зависимости устранены, таблицы соответствуют 2NF.

## 4. Нормализация до 3NF (третья нормальная форма)

**Цель:** устранить недопустимые транзитивные функциональные зависимости.

**Что было не так:**

Предположим, что таблица `Votes` содержала бы не только `vote_id` и `participant_id`, но и продублированное имя пользователя `username`.

Имя пользователя можно определить через участника и связанную с ним запись в `Users`. Хранение `username` непосредственно в `Votes` создавало бы избыточность и зависимость неключевого атрибута от другого неключевого атрибута.

**Наши действия:**

- Данные пользователей хранятся в `Users`.
- Сведения о встречах — в `Meetings`.
- Таблица `Participants` связывает пользователей со встречами.
- Таблица `DateOptions` хранит варианты даты и времени, включая признак итогового варианта `is_final`.
- Таблица `Votes` содержит ссылки на участника и вариант даты без дублирования сведений о пользователе или встрече.

**Результат:** данные разделены по сущностям, а недопустимые транзитивные зависимости не включены в итоговую модель. Структура соответствует 3NF.

## 5. Реализация связей «многие ко многим» (M:N)

В предметной области выделены две связи типа «многие ко многим».

### 5.1. Users и Meetings

Один пользователь может участвовать в нескольких встречах, а одна встреча может содержать нескольких пользователей.

Для реализации используется промежуточная таблица:

`Participants (participant_id PK, meeting_id FK, user_id FK)`

Ограничение `UNIQUE(meeting_id, user_id)` предотвращает повторное добавление пользователя в одну встречу.

Отдельная связь `Meetings.created_by → Users.user_id` определяет создателя встречи.

### 5.2. Participants и DateOptions

Один участник может голосовать за несколько предложенных дат, а один вариант может получить несколько голосов.

Для реализации используется таблица:

`Votes (vote_id PK, participant_id FK, option_id FK, created_at)`

Ограничение `UNIQUE(participant_id, option_id)` запрещает дублирование голоса одного участника за один вариант.

Дополнительные триггеры проверяют, что участник и выбранный вариант даты относятся к одной встрече.

## 6. Финальная нормализованная схема

В результате проектирования сформированы пять таблиц.

### Users

- `user_id` — INTEGER, PRIMARY KEY
- `username` — TEXT, NOT NULL, UNIQUE
- `email` — TEXT, NOT NULL, UNIQUE
- `created_at` — TEXT, NOT NULL, DEFAULT

### Meetings

- `meeting_id` — INTEGER, PRIMARY KEY
- `title` — TEXT, NOT NULL, CHECK
- `description` — TEXT
- `location` — TEXT
- `created_at` — TEXT, NOT NULL, DEFAULT
- `created_by` — INTEGER, NOT NULL, FK → Users.user_id

### Participants

- `participant_id` — INTEGER, PRIMARY KEY
- `meeting_id` — INTEGER, NOT NULL, FK → Meetings.meeting_id
- `user_id` — INTEGER, NOT NULL, FK → Users.user_id
- `UNIQUE(meeting_id, user_id)`

### DateOptions

- `option_id` — INTEGER, PRIMARY KEY
- `meeting_id` — INTEGER, NOT NULL, FK → Meetings.meeting_id
- `proposed_datetime` — TEXT, NOT NULL
- `created_at` — TEXT, NOT NULL, DEFAULT
- `is_final` — INTEGER, NOT NULL, DEFAULT 0, CHECK (0 или 1)
- `UNIQUE(meeting_id, proposed_datetime)`

Поле `is_final` используется для обозначения окончательно выбранного варианта.

Дополнительный уникальный частичный индекс позволяет установить **не более одного** итогового варианта для каждой встречи.

### Votes

- `vote_id` — INTEGER, PRIMARY KEY
- `participant_id` — INTEGER, NOT NULL, FK → Participants.participant_id
- `option_id` — INTEGER, NOT NULL, FK → DateOptions.option_id
- `created_at` — TEXT, NOT NULL, DEFAULT
- `UNIQUE(participant_id, option_id)`

### Связи между таблицами

1. Users → Meetings (1:N)
2. Users → Participants (1:N)
3. Meetings → Participants (1:N)
4. Meetings → DateOptions (1:N)
5. Participants → Votes (1:N)
6. DateOptions → Votes (1:N)

Все шесть связей реализуются через внешние ключи.

### ER-диаграмма

[[Посмотреть ER-диаграмму (PNG)](https://github.com/lizcko/friends-meeting-planner-srs/blob/fix/lab4-compliance/docs/database/er_diagram.png)](https://github.com/lizcko/friends-meeting-planner-srs/blob/fix/lab4-compliance/docs/database/er_diagram.png)

[[Посмотреть ER-диаграмму (SVG)](https://github.com/lizcko/friends-meeting-planner-srs/blob/fix/lab4-compliance/docs/database/er_diagram.svg)](https://github.com/lizcko/friends-meeting-planner-srs/blob/fix/lab4-compliance/docs/database/er_diagram.svg)

## 7. Реализация и проверка в SQLite

Для реализации базы данных подготовлены следующие файлы:

- `database/schema.sql` — создание таблиц, первичных и внешних ключей, ограничений, индексов и триггеров.
- `database/seed_data.sql` — тестовые данные.
- `database/normalization.md` — документация нормализации базы данных.

### Тестовые данные

| Таблица | Количество записей |
|---|---:|
| Users | 3 |
| Meetings | 2 |
| Participants | 5 |
| DateOptions | 4 |
| Votes | 7 |

В тестовых данных указаны места проведения встреч и отмечены итоговые варианты даты.

### Обеспечение целостности

Для целостности данных используются:

- `PRIMARY KEY` — уникальная идентификация записей.
- `FOREIGN KEY` — обеспечение ссылочной целостности.
- `NOT NULL` — обязательность заполнения атрибутов.
- `UNIQUE` — предотвращение дублирования.
- `CHECK` — контроль допустимых значений.
- `ON DELETE CASCADE` — удаление зависимых записей.
- `CREATE INDEX` — оптимизация запросов.
- `CREATE TRIGGER` — контроль дополнительных бизнес-правил.

Созданы четыре триггера:

1. Проверка принадлежности участника и даты одной встрече при добавлении голоса.
2. Аналогичная проверка при изменении голоса.
3. Запрет переноса участника с уже существующими голосами в другую встречу.
4. Запрет переноса варианта даты с голосами в другую встречу.

### Проверка базы данных

Для тестирования необходимо последовательно выполнить `schema.sql` и `seed_data.sql` в SQLite с включённой проверкой внешних ключей.

Основные проверки:

- `PRAGMA foreign_key_check;` — выявление нарушений ссылочной целостности.
- Попытка добавить повторного участника.
- Попытка добавить повторную дату одной встречи.
- Попытка повторно проголосовать за один вариант.
- Попытка проголосовать за дату другой встречи.
- Попытка установить два итоговых варианта одной встречи.

Корректная схема должна отклонять такие недопустимые операции.

## 8. Заключение

В результате лабораторной работы спроектирована реляционная база данных SQLite для приложения «Планировщик встреч с друзьями».

Проведён анализ предметной области, определены пять основных сущностей, построена ER-диаграмма и выполнена нормализация до третьей нормальной формы (3NF).

Созданы SQL-скрипты для формирования структуры базы данных и заполнения тестовыми записями. Применены первичные и внешние ключи, ограничения уникальности, индексы и триггеры.

Разработанная структура уменьшает избыточность данных, повышает их целостность и служит основой для дальнейшего развития приложения.

Текущее веб-приложение использует `localStorage`. Подключение спроектированной SQLite-базы к веб-приложению не входит в реализованную часть лабораторной работы № 4.