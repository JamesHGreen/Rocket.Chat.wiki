# Messages

```js
{
  "_id": "22nytdn4QqKvSk2Av",              // Random.id()
  "rid": "25fkmHMDeFp57ZqYg",              // Random.id()      Room Id
  "msg": "Yeah, doesn't seem to like it",  // String           Message Body
  "url": ["http://google.com/"],           // Array(String)    Message URLs
  "ts": new Date(1432937851208),           // Date             Message Timestamp
  "t": "p",                                // String           Message Type
  "u": {                                   // Object           User
    "_id": "CABrXSHpDqbZXGkYR",            // Random.id()      User Id
    "username": "liam"                     // String           User Username
  },
  "v": {                                   // Object           Visitor
    "_id": "CABrXSHpDqbZXGkYR",            // Random.id()      Visitor Id
    "username": "anonymous"                // String           Visitor Username
  },
  "expireAt": new Date(1432937951208)      // Date             Message auto-delete trigger
}
```

# Rooms

```js
{
  "_id": "22nytdn4QqKvSk2Av",              // Random.id()
  "t": "p",                                // String           Room Type
  "name": "NOME DA SALA",                  // String           Room Name (empty in direct messages)
  "ts": new Date(1432937851208),           // Date             Room Timestamp
  "lm": new Date(1432937851208),           // Date             Last Message Timestamp
  "msgs": 2345,                            // Ineger           Messages Counter
  "cl": true,                              // Boolean          If users can leave room
  "u": {                                   // Object           User
    "_id": "CABrXSHpDqbZXGkYR",            // Random.id()      User Id
    "username": "liam"                     // String           User Username
  },
  "username": [                            // Array(String)    Room Users
      "username1",                         // String           User Username
      "username2",
      "username3"
  ]
}
```

TYPES: d = direct, p (change to g) = group, c = chanel, v = visitor

# Subscriptions

```js
{
  "_id": "22nytdn4QqKvSk2Av",              // Random.id()
  "_id": "sequence",
  "uid": "ID DO USUARIO",
  "rid": "ID SALA 1",
  "vid": "ID DO VISITANTE",
  "t": "d" // d = direct, g = group, v = visitor, p = public
  "f": true,
  "unread": 5,
  "open": true,
  "ts": ISODate("2014-11-14T11:43:36.496Z")
},
```

```js
update({"rid": "SALA"}, { $inc: { "unread": 1 } } );
```

# Visitors

```js
{
	"_id": "sequence",
	"n": "NOME DO VISITANTE",
	"m": "EMAIL DO VISITANTE",
	"p": "TELEFONE",
	"t": "token"
}
```
