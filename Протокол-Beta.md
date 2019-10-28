REST, все дела. Вебсокеты временно выкинем.
Ответы имеют вид:

```javascript
{
    "success": true /* false on error (duh) */,
    "result": /* resulting object */,
    "error": /* error if it occurred */
}
```

Методы:

 - `/users/authenticate`: POST запрос с JSON-payload'ом (как и везде).
   Данные запроса: `username` и `password`, оба строки.

 - `/users/register`: POST запрос, `username` и `password`, все дела

// Во всех последующих запросах передаём токен как HTTP-хэдер: `Authorization: Bearer <JWT TOKEN>`

 - `/chats`: GET запрос, список чатов, ответ - это список чатов
 
 - `/chats/personal/<username>`: GET запрос, возвращает (и создаёт если надо, что конечно немного нарушает GET, но идемпотентность же, так что пофиг) чат с человеком

 - `/chats/group`: POST запрос создаёт групповой чат, параметры: `title`, `members`

 - `/chats/<uuid>/messages`: GET запрос получает список сообщений

 - `/chats/<uuid>/messages`: POST запрос отправляет сообщение, параметр `text`

 - `/users/<username>`: GET запрос: информация о пользователе