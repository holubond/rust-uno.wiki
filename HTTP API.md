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
