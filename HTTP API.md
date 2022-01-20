Každé URI začíná na `LB` - Load Balancer, nebo na `GS` - Game Server. `LB/foo` tak značí zdroj `/foo` na Load Balanceru. Komunikace mezi LB a GS má stejný formát jako ta mezi klientem a LB.

---

# Create Game

## HTTP Request

**POST** `LB/game`
```typescript
{
  name: String //jméno autora
}
```

## HTTP Response(s)


**Success**
`201` Created
```typescript
{
  gameID: String,
  server: String, // IP (+port)
  token: String
}
```

**Invalid player name (e.g. empty)**
`400` Bad request
```typescript
{
  message: String
}
```

---

# Join Game

## HTTP Request

**POST** `LB/game/{gameID}/player`
```typescript
{
  name: String //jméno autora
}
```

## HTTP Response(s)

**Success**
`201` Created
```typescript
{
  server: String, // IP (+port)
  token: String
}
```

**Invalid player name (e.g. empty)**
`400` Bad request
```typescript
{
  message: String
}
```

**Game does not exist**
`404` Not found
```typescript
{
  message: String
}
```

**Game does not accept any new players**
`410` Gone
```typescript
{
  message: String
}
```
---

# (Re)Start Game

##### TODO: Způsob předání tokenu (Auth header?)

## Authorisation
Pouze **Autor** hry

## HTTP Request

**POST** `GS/game/{gameID}/statusRunning`
*Bez těla*

## HTTP Response(s)

**Success**
`204` No Content
*Bez těla*

**No auth token provided by the client**
`401` Unauthorised
```typescript
{
  message: String
}
```

**Token does not prove client is the Author**
`403` Forbidden
```typescript
{
  message: String
}
```

**Game not found**
`404` Not Found
```typescript
{
  message: String
}
```

**Game cannot be started ((re)start is available to games with status LOBBY or FINISHED)**
`409` Conflict
```typescript
{
  message: String
}
```