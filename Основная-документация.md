# ArizonaAPI Extended Documentation

## Содержание
1. [Введение](#введение)
2. [Установка](#установка)
3. [Базовое использование](#базовое-использование)
4. [Классы и методы](#классы-и-методы)
   - [ArizonaAPI](#arizonaapi)
   - [Member](#member)
   - [CurrentMember](#currentmember)
   - [Category](#category)
   - [Thread](#thread)
   - [Post](#post)
   - [ProfilePost](#profilepost)
   - [Statistic](#statistic)
5. [Исключения](#исключения)
6. [Примеры использования](#примеры-использования)

## Введение
Библиотека ArizonaAPI Extended предоставляет полный набор инструментов для взаимодействия с форумом Arizona RP через Python. Поддерживает авторизацию, управление профилем, работу с темами и сообщениями, реакции и многое другое.

## Установка
```bash
pip install arz-api-extended
```

## Базовое использование
```python
import arz_api_extended as arz

cookies = {
    "xf_user": "your_cookie",
    "xf_tfa_trust": "your_cookie", 
    "xf_session": "your_cookie"
}

api = arz.ArizonaAPI(
    user_agent="Your User Agent",
    cookie=cookies
)
```

## Классы и методы

### ArizonaAPI
Основной класс для работы с API

#### Основные методы:
```python
# Аутентификация
__init__(user_agent: str, cookie: dict, do_bypass: bool = True)

# Текущий пользователь
@property
current_member() -> CurrentMember

# Работа с разделами
get_category(category_id: int) -> Category
get_categories(category_id: int) -> list
get_parent_category_of_category(category_id: int) -> Category

# Работа с пользователями
get_member(user_id: int) -> Member
follow_member(member_id: int) -> Response
ignore_member(member_id: int) -> Response

# Работа с темами
get_thread(thread_id: int) -> Thread
create_thread(category_id: int, title: str, message_html: str) -> Response
get_thread_posts(thread_id: int, page: int = 1) -> list

# Работа с сообщениями
get_post(post_id: int) -> Post
react_post(post_id: int, reaction_id: int = 1) -> Response
edit_post(post_id: int, message_html: str) -> Response

# Статистика
get_forum_statistic() -> Statistic

# Уведомления
get_notifications() -> list
mark_notifications_read(alert_ids: list[int]) -> Response
```

### Member
Объект пользователя форума

#### Свойства:
```python
id: int           # ID пользователя
username: str      # Имя пользователя
user_title: str    # Звание
avatar: str        # URL аватарки
roles: list        # Список ролей
messages_count: int # Количество сообщений
reactions_count: int # Количество реакций
trophies_count: int # Количество баллов
```

#### Методы:
```python
follow() -> Response       # Подписаться/отписаться
ignore() -> Response      # Игнорировать/прекратить игнорировать
add_message(message_html: str) -> Response # Написать на стенку
```

### CurrentMember
Наследует Member, представляет текущего авторизованного пользователя

#### Дополнительные методы:
```python
edit_avatar(upload_photo: str) -> Response  # Изменить аватар
delete_avatar() -> Response                 # Удалить аватар
```

### Category
Объект раздела форума

#### Свойства:
```python
id: int            # ID раздела
title: str         # Название раздела
pages_count: int   # Количество страниц
```

#### Методы:
```python
create_thread(title: str, message_html: str) -> Response
get_threads(page: int = 1) -> dict
watch(notify: str, send_alert=True) -> Response
```

### Thread
Объект темы форума

#### Свойства:
```python
id: int            # ID темы
title: str         # Заголовок темы
creator: Member    # Автор темы
is_closed: bool    # Закрыта ли тема
pages_count: int   # Количество страниц
```

#### Методы:
```python
answer(message_html: str) -> Response    # Ответить в теме
watch(email_subscribe=False) -> Response # Следить за темой
edit_info(title: str, prefix_id: int) -> Response # Изменить параметры
```

### Post
Объект сообщения в теме

#### Свойства:
```python
id: int            # ID сообщения
creator: Member    # Автор сообщения
text_content: str  # Текст сообщения
bb_content: str    # Сырое содержимое (HTML)
```

#### Методы:
```python
react(reaction_id=1) -> Response  # Поставить реакцию
edit(message_html: str) -> Response # Редактировать сообщение
delete(reason: str) -> Response    # Удалить сообщение
```

### ProfilePost
Объект сообщения на стене профиля

#### Методы:
```python
comment(message_html: str) -> Response # Оставить комментарий
delete(reason: str) -> Response        # Удалить сообщение
```

### Statistic
Статистика форума

#### Свойства:
```python
threads_count: int       # Всего тем
posts_count: int         # Всего сообщений
users_count: int         # Всего пользователей
last_register_member: Member # Последний зарегистрированный
```

## Исключения
```python
IncorrectLoginData     # Неверные данные для входа
ThisIsYouError         # Попытка действия с самим собой
```

## Примеры использования

### Получение информации о пользователе
```python
member = api.get_member(12345)
print(f"Username: {member.username}, Messages: {member.messages_count}")
```

### Создание темы
```python
response = api.create_thread(
    category_id=1865,
    title="Новая тема",
    message_html="<p>Содержание темы</p>"
)
```

### Работа с уведомлениями
```python
# Получить все уведомления
notifications = api.get_notifications()

# Пометить первое как прочитанное
if notifications:
    api.mark_notifications_read([notifications[0]['id']])
```

### Изменение аватара
```python
current = api.current_member
response = current.edit_avatar("path/to/avatar.jpg")
```

⚠️ **Примечание:** Все методы возвращают объект Response из библиотеки requests, что позволяет проверять статус выполнения операций.

📘 Полный список методов и их параметров доступен в исходном коде библиотеки. Для сложных операций рекомендуется обрабатывать исключения.
