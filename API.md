Tato stránka popisuje komunikaci frontend-backend. Komunikace mezi Load Balancerem a herními servery definujeme později.

Každé URI začíná na `LB` - Load Balancer, nebo na `GS` - Game Server. `LB/foo` tak značí zdroj `/foo` na Load Balanceru.

---

# Create Game

## HTTP Request

**POST** `LB/game`
```typescript
{
  name: String
}
```

## HTTP Response(s)


**Success**
`201` Created
```typescript
{
  gameID: String,
  server: String,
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
  name: String
}
```

## HTTP Response(s)

**Success**
`201` Created
```typescript
{
  server: String,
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

**Game has already started**
`410` Gone
```typescript
{
  message: String
}
```

---

# WebSocket Connection

## WebSocket Open
`GS/game/{gameID}/player/{token}`