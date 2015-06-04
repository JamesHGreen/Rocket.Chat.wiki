# Rooms

```js
{
  "_id": "22nytdn4QqKvSk2Av",              // Random.id()
  "t": "p",                                // String           Room Type
  "ts": new Date(1432937851208),           // Date             Room Creation Timestamp
  "name": "general",                       // String           Room Name (t:d -> empty)
  "lm": new Date(1432937851208),           // Date             Last Message Timestamp
  "msgs": 2345,                            // Ineger           Messages Counter
  "cl": true,                              // Boolean          If users can leave room
  "usernames": [                           // Array(String)    Room Users
      "username1",                         // String           User Username
      "username2",
      "username3"
  ],
  "u": {                                   // Object           Owner User
    "_id": "CABrXSHpDqbZXGkYR",            // Random.id()      User Id
    "username": "john"                     // String           User Username
  }
}
```

TYPES: d = direct, p (change to g) = group, c = chanel, v = visitor

#### Indexes

| Fields        | Unique | Sparce |
| :------------ | :----- | :----- |
| name          | true   | true   |

# Subscriptions

```js
{
  "_id": "22nytdn4QqKvSk2Av",              // Random.id()
  "t": "p",                                // String           Subscription Type (copy from Room)
  "ts": new Date(1432937851208),           // Date             Subscription Creation Timestamp
  "ls": new Date(1432937851208),           // Date             Last Seen Timestamp
  "name": "my-cool-friends",               // String           Subscription Name (t:d -> target username)
  "rid": "25fkmHMDeFp57ZqYg",              // Random.id()      Room Id
  "f": true,                               // Boolean          Favorited
  "open": true,                            // Boolean          Is Room Opened
  "alert": true,                           // Boolean          Room has unread messages for this user
  "unread": 5,                             // Integer          Counter of unread messages with mentions or from direct messages
  "u": {                                   // Object           User
    "_id": "CABrXSHpDqbZXGkYR",            // Random.id()      User Id
    "username": "liam"                     // String           User Username
  },
  "v": {                                   // Object           Visitor
    "_id": "CABrXSHpDqbZXGkYR",            // Random.id()      Visitor Id
    "username": "anonymous"                // String           Visitor Username
  }
}
```

#### Indexes

| Fields          | Unique | Sparce |
| :-------------- | :----- | :----- |
| rid, u._id      | true   |        |
| u._id, name, t  | true   |        |
| open            |        |        |
| alert           |        |        |
| unread          |        |        |

Open

    ChatSubscription._ensureIndex({ 'ts': 1 })
    ChatSubscription._ensureIndex({ 'rid': 1, 'u._id': 1 }, {unique: true})


```js
update({"rid": "SALA"}, { $inc: { "unread": 1 } } );
```

# Messages

```js
{
  "_id": "22nytdn4QqKvSk2Av",              // Random.id()
  "t": "p",                                // String           Message Type
  "ts": new Date(1432937851208),           // Date             Message Creation Timestamp
  "rid": "25fkmHMDeFp57ZqYg",              // Random.id()      Room Id
  "msg": "Yeah, doesn't seem to like it",  // String           Message Body
  "url": ["http://google.com/"],           // Array(String)    Message URLs
  "expireAt": new Date(1432937951208),     // Date             Message auto-delete trigger
  "mentions": ["username1"],               // Array(String)    Mentioned Usernames
  "u": {                                   // Object           User
    "_id": "CABrXSHpDqbZXGkYR",            // Random.id()      User Id
    "username": "john"                     // String           User Username
  },
  "v": {                                   // Object           Visitor
    "_id": "CABrXSHpDqbZXGkYR",            // Random.id()      Visitor Id
    "username": "anonymous"                // String           Visitor Username
  }
}
```

#### Indexes

| Fields        | Unique | Sparce |
| :------------ | :----- | :----- |
| name          | true   | true   |

    ChatMessage._ensureIndex({ 'expireAt': 1 }, { expireAfterSeconds: 0 })
    ChatMessage._ensureIndex({ 'rid': 1 })
    ChatMessage._ensureIndex({ 'rid': 1, 'ts': 1 })


# Visitors

```js
{
  "_id": "22nytdn4QqKvSk2Av",              // Random.id()
  "name": "John",                          // String           Name
  "email": "a@d.com",                      // String           Email
  "phone": "555 876333443",                // String           Phone
  "token": "token"                         // String           Token
}
```

#### Indexes

