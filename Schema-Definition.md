Tipos de mensagem (data.ChatMessage)
-----------------

```json
{
	"_id": "asdfasdf",
	"rid": "SALA"
	"vid": "VISITANTE QUE ENVIOU"
	"ts": ISODate("2014-11-14T11:43:36.496Z")
	"msg": "MSD DO USUARIO"
}
```

```json
{
	"_id": "asdfasdf",
	"rid": "SALA"
	"uid": "USUARIO QUE ENVIOU"
	"ts": ISODate("2014-11-14T11:43:36.496Z")
	"msg": "MSD DO USUARIO"
}
```

```json
{
	"_id": "asdfasdf",
	"rid": "SALA"
	"vid": "ID DO VISITANTE"
	"ts": ISODate("2014-11-14T11:43:36.496Z")
	"t": "p", // page view
	"msg": "Perdigueiro - O primeiro site de liquidação de imóveis do Brasil",
	"url": "http://local-www.perdigueiro.com.br/"
}
```


```json
{
    "_id": "asdfasdf",
    "rid": "SALA"
    "vid": "ID DO VISITANTE" // ou "uid"
    "ts": ISODate("2014-11-14T11:43:36.496Z")
    "t": "t", // typing
    "msg": "...",
	"expireAt": ISODate("2014-11-14T11:43:36.496Z") // data que o mongo apagará a mensagem automaticamente
}
```

```json
{
    "_id": "asdfasdf",
    "rid": "SALA"
    "ts": ISODate("2014-11-14T11:43:36.496Z")
    "t": "s", // system
    "msg": "Alerta qualquer"
}
```

```json
{
    "_id": "asdfasdf",
    "rid": "SALA"
    "ts": ISODate("2014-11-14T11:43:36.496Z")
    "t": "r", // rename
    "msg": "NOVO NOME DA SALA"
    "by": "ID DO USUARIO QUE ALTEROU O NOME DA SALA"
}
```

```json
{
    "_id": "asdfasdf",
    "rid": "SALA"
    "ts": ISODate("2014-11-14T11:43:36.496Z")
    "t": "au", // add user
    "msg": "NOME DO USUÁRIO INCLUIDO"
    "by": "ID DO USUÁRIO QUE INCLUIU O OUTRO"
}
```

```json
{
    "_id": "asdfasdf",
    "rid": "SALA"
    "ts": ISODate("2014-11-14T11:43:36.496Z")
    "t": "ru", // removed user
    "msg": "NOME DO USUÁRIO INCLUIDO"
    "by": "ID DO USUÁRIO QUE INCLUIU O OUTRO"
}
```



Dados da sala (data.ChatRoom)
-------------

```json
{
    "_id": "oaisjfoaisdjf" // se sala direta, será a concatenação dos ids de ambos usuários (ordenando)
    "t": "d" // d = direct, g = group, v = visitor, p = public
    "name": "NOME DA SALA", // se sala direta será "USUARIO 1|USUARIO 2" e será feito um `transform` tirando o nome do usuário logado.
    "img": "",
    "ts": ISODate("2014-11-14T11:43:36.496Z"), // ts da criação da sala
    "lm": ISODate("2014-11-14T11:43:36.496Z"), // ts da última msg
    "ats": ISODate("2014-11-14T11:43:36.496Z"), // ts da primeira resposta do chat
    "uid": "", // Quando t == v, é o usuário que enviou a primeira mensagem na sala, senão, usuário que criou a sala
    "qid": "ID DA QUEUE",
	"cid": "ID DO CONTATO", // ID do contato no Konecty
    "msgs": 2345, // total de mensagens
    "nc": true, // TRUE se o nome da sala já foi alterado
	"cl": false, // CanLeave. Se o usuário que entrou na sala pode deixá-la
    "uids": [ // usuários que "entraram" na sala
        "ID DO CRIADOR",
        "ID DO OUTRO",
        "ID DO OUTRA"
    ]
}
```

Subscriptions da sala (data.ChatSubscription)
------------------

```json
update({"rid": "SALA"}, { $inc: { "unread": 1 } } );

{
    "_id": "sequence",
    "uid": "ID DO USUARIO",
    "rid": "ID SALA 1",
    "t": "d" // d = direct, g = group, v = visitor, p = public
    "f": true,
    "unread": 5,
    "ts": ISODate("2014-11-14T11:43:36.496Z")
},
{
    "_id": "sequence",
    "uid": "ID DO USUARIO",
    "rid": "ID SALA 2",
    "t": "d" // d = direct, g = group, v = visitor, p = public
    "unread": 10,
    "open": true,
    "ts": ISODate("2014-11-14T11:43:36.496Z")
},
{
    "_id": "sequence",
    "vid": "ID DO VISITANTE",
    "rid": "ID SALA 3",
    "t": "v" // d = direct, g = group, v = visitor, p = public
    "unread": 10,
    "ts": ISODate("2014-11-14T11:43:36.496Z")
},
{
    "_id": "sequence",
    "uid": "ID DO USUARIO",
    "rid": "ID SALA 3",
    "rvid": "ID DO VISITANTE DA SALA"
    "t": "v" // d = direct, g = group, v = visitor, p = public
    "unread": 10,
    "open": true,
    "ts": ISODate("2014-11-14T11:43:36.496Z")
}
```

Dados dos visitantes (data.ChatVisitor)
--------------------

```json
{
	"_id": "sequence",
	"n": "NOME DO VISITANTE",
	"m": "EMAIL DO VISITANTE",
	"p": "TELEFONE",
	"t": "token"
}
```
