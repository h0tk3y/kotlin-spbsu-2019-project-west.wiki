# Спецификация
Клиент и сервер общаются через WebSocket соединение сообщениями в формате JSON.
В данном протоколе запросы исполняются полностью на всем объеме данных (то есть, например, возвращается сразу весь список сообщений в чате; retrievers не имеют какой-то идейной логики).

Формат запроса клиент -> сервер:
```
{
  "method": <method name>,
   ... request specific data ...
}
```

Формат ответа сервер -> клиент:
```
{
  "status": "OK"|"FAIL",
   в случае status = FAIL присутствует поле "reason", содержащее сообщение об ошибке
   ... response specific data ...
}
```

Методы:
* Auth:
  * `auth.authenticate`

     Поля запроса: `username: String, password: String`

     Поля ответа: `result: AuthenticationResult`

  * `auth.register`

     Аналогично `auth.authenticate`. При успешной регистрации пользователь автоматически аутентифицируется. 

Все последующие методы требуют `token: AuthToken` для идентификации пользователя. При некорректных данных `reason="Invalid Token"`.

* Chat:
  * `chat.getAvailableChats`
     
     Поля запроса: `token: AuthToken`

     Поля ответа: `chats: Chat[]` 

  * `chats.getPersonalChatWith`

     Поля запроса: `token: AuthToken`, `user: UserId`

     Поля ответа: `chat: PersonalChat`. В случае если чата не существовало, чат создается.

  * `chats.createGroupChat`
    
     Поля запроса: `token: AuthToken`, `title: String`, `invitedMembers: UserId[]`

     Поля ответа: `chat: GroupChat` 

* Message:
  * `message.getChatMessages`

     Поля запроса: `token: AuthToken`, `chat: ChatId`

     Поля ответа: `messages: Message[]`

  * `message.sendTextMessage`

     Поля запроса: `token: AuthToken`, `text: String`, `chat: ChatId`

     Поля ответа: `message: TextMessage`

* User:
  * `user.searchByUsername`

     Поля запроса: `token: AuthToken`, `username: String`
    
     Поля ответа: `user: User` (поле присутствует, если пользователь был найден)