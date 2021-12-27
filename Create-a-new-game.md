### REQUEST

POST `/games`

```ts
{
  name: string
}
```
*name of the game creator*

### EXPECTED RESPONSE

201

```ts
{
  id: string,
  jwt: string
}
```

*ID of the new game, jwt for the user*

### OTHER RESPONSES

TODO
