### Adding REST-full API support


### Get all unread messages from a room via REST-ful API

     curl -H "X-Auth-Token: S5u0ZNNbc5W6Qqug5mu2dWOQ5v" 
          -H "X-User-Id: aobEdbYhXfu5hkeqG"
       http://localhost:3000/api/rooms/x4pRahjs5oYcTYu7i/messages -d "{}"
     
     
     {
        "status": "success",
        "messages": [
          {
            "_id": "apr5LTtj6ACYEFAJi",
            "rid": "x4pRahjs5oYcTYu7i",
            "msg": "why sometime sno show?",
            "ts": "2015-07-27T15:25:43.549Z",
             "u": {
             "_id": "GaRouhq7BFWz2tSJd",
             ... 

### Sending a message via REST-full API

    curl -H "X-Auth-Token: S5u0ZNNbc5W6Qqug90JdWRT2sxEWgz9mR5mu2dWOQ5v" 
         -H "Content-Type: application/json" 
         -X POST 
         -H "X-User-Id: aobEdbYhXfu5hkeqG" 
            http://localhost:3000/api/rooms/x4pRahjs5oYcTYu7i/send 
         -d "{ \"msg\" : \"OK\" }"
    
    {
      "status": "success"
    }

What