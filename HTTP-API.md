Každé URI začíná na `LB` - Load Balancer, nebo na `GS` - Game Server. `LB/foo` tak značí zdroj `/foo` na Load Balanceru. Komunikace mezi LB a GS má stejný formát jako ta mezi klientem a LB.

Všechny dotazy na `GS` používají gameID ve formě 10 znaků `a-zA-Z0-9_-`
U dotazů na `LB` je specifikováno, jaký typ ID se používá.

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
  gameID: String, // ID je ve tvaru <game-id>@<server-id>
  server: String, // doménové jméno (na localhost-hosted GS ip a port)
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

# Získání ID hry a adresy herního serveru

## HTTP Request
**GET** `/gameServer/{fullGameID}`

***fullGameID** je ve tvaru `<game-id>@<server-id>`*

*Bez těla*

#HTTP Response

**Success**
`200` Ok
```
{
  gameID: String,
  server: String,
}
```

**Game server not found**
`404` Not found

---

# Join Game

## HTTP Request

**POST** `GS/game/{gameID}/player`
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

## Authorisation
Pouze **Autor** hry
JWT předán v `Authorisation` headeru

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

# Draw Cards

## Authorisation
Ověření, že akci provádí hráč na tahu
JWT předán v `Authorisation` headeru

## HTTP Request

**POST** `GS/game/{gameID}/drawnCards`
*Bez těla*

## HTTP Response(s)

**Success**
`200` Ok
```typescript
{
  cards: Card[],
  next: String // Jméno hráče, který je po líznutí na tahu
}
```

**No auth token provided by the client**
`401` Unauthorised
```typescript
{
  message: String
}
```

**Token does not prove action was played by the current player**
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

**Player cannot draw - they have a card to play**
`409` Conflict
```typescript
{
  type: 'CANNOT_DRAW',
  message: String
}
```

**Player cannot play - it is not their turn**
`409` Conflict
```typescript
{
  type: 'NOT_YOUR_TURN',
  message: String
}
```

**Game is not running**
`409` Conflict
```typescript
{
  type: 'GAME_NOT_RUNNING',
  message: String
}
```

# Play Card

## Authorisation
Ověření, že akci provádí hráč na tahu
JWT předán v `Authorisation` headeru

## HTTP Request

**POST** `GS/game/{gameID}/playCard`
```typescript
{
  card: Card,
  newColor: RED | BLUE | GREEN | YELLOW | undefined,
  saidUno: boolean
}
```

## HTTP Response(s)

**Success**
`204` No content

**Cannot say UNO**
`400` Bad request
```typescript
{
  message: String
}
```

**No auth token provided by the client**
`401` Unauthorised
```typescript
{
  message: String
}
```

**Token does not prove action was played by the current player**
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

**Player not found**
`404` Not Found
```typescript
{
  message: String
}
```

**Card is not in player's hand**
`409` Conflict
```typescript
{
  type: 'CARD_NOT_IN_HAND',
  message: String
}
```

**Player can't play this card**
`409` Conflict
```typescript
{
  type: 'CANNOT_PLAY_THIS',
  message: String
}
```

**Game is not running**
`409` Conflict
```typescript
{
  type: 'GAME_NOT_RUNNING',
  message: String
}
```

**Player cannot play - it is not their turn**
`409` Conflict
```typescript
{
  type: 'NOT_YOUR_TURN',
  message: String
}
```

**CreateStatusMessage error**
`500` Internal server error
```typescript
{
  message: String //správně bychom měli chybu zalogovat a uživateli dát jen ID logu, o vnitřním fungování serveru by neměl mít potuchy. Ale pro naše potřeby to klidně oznamme, ať víme, co se děje, když nám to nebude fungovat
}
```
