### Adding REST-full API support


### Sending a message from REST-full API

`curl -H "X-Auth-Token: S5u0ZNNbc5W6Qqug90JdWRT2sxEWgz9mR5mu2dWOQ5v" -H "Content-Type: application/json" -X POST -H "X-User-Id: aobEdbYhXfu5hkeqG" http://localhost:3000/api/rooms/x4pRahjs5oYcTYu7i/send -d "{ \"msg\" : \"OK\" }"

{
  "status": "success"
}`