# Процесс проектирования и нормализации базы данных

Проект: текстовая RPG «Хроники подземелья».

## 1. Исходная (денормализованная) структура

Для демонстрации процесса нормализации возьмём таблицу, в которой всё хранится в одном месте:

`Characters_Flat (character_id, character_name, username, user_email, class_name, base_hp, items)`

Пример данных:

| character_id | character_name | username | user_email | class_name | base_hp | items |
|---|---|---|---|---|---|---|
| 1 | Артур | alex_ivanov | alex@example.com | Воин | 120 | Зелье лечения, Деревянный щит |
| 2 | Мерлин | maria_petrova | maria@example.com | Маг | 80 | Зелье лечения |
| 3 | Тень | alex_ivanov | alex@example.com | Разбойник | 90 | |

**Проблемы исходной структуры:**
- **Избыточность:** `username` и `user_email` повторяются для каждого персонажа одного игрока, а `base_hp` повторяется для каждого персонажа одного класса.
- **Аномалия обновления:** при смене email игрока нужно править все строки его персонажей. Если поправить не все, данные станут противоречивыми.
- **Аномалия удаления:** при удалении последнего персонажа игрока пропадёт информация о самом игроке и о классе.
- **Аномалия вставки:** нельзя добавить новый класс, пока нет ни одного персонажа этого класса.

## 2. Нормализация до 1NF (Первая нормальная форма)

**Цель:** все атрибуты атомарны, нет повторяющихся групп.

- **Что было не так:** в столбце `items` хранится список предметов через запятую («Зелье лечения, Деревянный щит»). Это нарушает атомарность.
- **Наши действия:** вынесли предметы в отдельную таблицу `Items` и создали связующую таблицу `Character_Items (character_id, item_id, quantity)`, где одна строка соответствует одному предмету одного персонажа.
- **Результат:** в каждой ячейке одно значение, повторяющихся групп нет.

## 3. Нормализация до 2NF (Вторая нормальная форма)

**Цель:** устранить частичные зависимости неключевых атрибутов от части составного ключа.

- **Что было не так:** после выноса предметов получилась таблица `Character_Items_Flat (character_id, item_id, character_name, item_name, quantity)` с составным ключом `(character_id, item_id)`. Атрибут `character_name` зависит только от `character_id`, а `item_name` только от `item_id`. Это частичные зависимости.
- **Наши действия:** `character_name` оставили в таблице `Characters`, `item_name` в таблице `Items`. В `Character_Items` остались только ключи и `quantity`, потому что количество зависит от пары (персонаж, предмет) целиком.
- **Результат:** каждый неключевой атрибут зависит от всего первичного ключа своей таблицы.

Дополнительно данные игроков вынесены в `Users (user_id, username, email, created_at)`, а в `Characters` осталась ссылка `user_id` (внешний ключ).

## 4. Нормализация до 3NF (Третья нормальная форма)

**Цель:** устранить транзитивные зависимости (неключевой атрибут зависит от другого неключевого).

- **Что было не так:** в таблице `Characters (character_id, name, class_id, class_name, base_hp)` атрибуты `class_name` и `base_hp` зависят от `class_id`, а не напрямую от `character_id`. Цепочка: `character_id → class_id → class_name, base_hp`. Это транзитивная зависимость.
- **Наши действия:** создали таблицу `Character_Classes (class_id, name, base_hp, base_strength, base_agility)`. В `Characters` оставили только `class_id` как внешний ключ.
- **Результат:** все неключевые атрибуты каждой таблицы зависят только от её первичного ключа.

## 5. Реализация связей «многие-ко-многим» (M:N)

В реляционной БД связь M:N напрямую не выражается, поэтому используются связующие таблицы с составным первичным ключом:

- **Персонаж ↔ Предмет:** у персонажа может быть много предметов, предмет может быть у многих персонажей. Таблица `Character_Items (character_id, item_id, quantity)`.
- **Сцена ↔ Предмет:** в сцене может лежать несколько предметов, предмет может встречаться в разных сценах. Таблица `Scene_Items (scene_id, item_id)`.

Остальные связи типа «один-ко-многим» реализованы внешними ключами:
- `Users → Characters`
- `Character_Classes → Characters`
- `Scenes → Characters` (текущая сцена, это и есть точка сохранения)
- `Scenes → Scene_Actions` (действия в сцене) и `Scene_Actions → Scenes` (следующая сцена)
- `Enemies → Scene_Actions` (необязательная связь: действие запускает бой)
- `Characters → Battles`, `Enemies → Battles`

## 6. Финальная схема

- `Users (user_id PK, username, email, created_at)`
- `Character_Classes (class_id PK, name, base_hp, base_strength, base_agility)`
- `Characters (character_id PK, name, level, exp, hp, max_hp, strength, agility, created_at, user_id FK, class_id FK, current_scene_id FK)`
- `Items (item_id PK, name, description, item_type, effect_value)`
- `Character_Items (character_id FK, item_id FK, quantity)`, составной PK
- `Scenes (scene_id PK, code, description)`
- `Scene_Items (scene_id FK, item_id FK)`, составной PK
- `Scene_Actions (action_id PK, scene_id FK, text, next_scene_id FK, enemy_id FK)`
- `Enemies (enemy_id PK, name, hp, damage, exp_reward)`
- `Battles (battle_id PK, character_id FK, enemy_id FK, result, exp_gained, started_at)`

В `schema.sql` для ускорения запросов созданы индексы по внешним ключам (`Characters.user_id`, `Characters.class_id`, `Scene_Actions.scene_id`, `Battles.character_id`, `Battles.enemy_id` и др.). Корректность данных защищают ограничения `NOT NULL`, `UNIQUE`, `CHECK` и внешние ключи с правилами `ON DELETE`.

![ER-диаграмма](https://raw.githubusercontent.com/andmirnovv/smart-todo-srs/main/docs/database/er_diagram.png)
