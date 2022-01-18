# WebSocket Connection
*Klient -> Game Server*

## WebSocket event open
`GS/game/{gameID}/player/{token}`

---

# Game Status

*Game Server -> Klient*

## WebSocket event message

Pro hru, která ještě nezačala:
```typescript
{
  status: LOBBY,
  author: String,
  you: String,      //jméno hráče, který žádal o status
  players: String[] //jména všech hráčů
}
```

Pro běžící hru
```typescript
{
  status: RUNNING,
  author: String,
  you: String,           //jméno hráče, který žádal o status
  currentPlayer: String, //jméno hráče na tahu
  players: {
    name: String,
    cards: Number
  }[],
  finishedPlayers: {
    name: String,         //hráči, kteří už se zbavili karet v pořadí, v jakém skončili
  }[],
  cards: {
    color: RED | YELLOW | GREEN | BLUE | BLACK,
    type: VALUE | SKIP | REVERSE | DRAW2 | DRAW4 | WILD,
    value: Number | undefined //pouze pokud je karta typu VALUE
  }[]
}
```

Pro hru, která skončila
```typescript
{
  status: FINISHED,
  author: String,
  you: String,
  players: String[] //hráči v pořadí, v jakém skončili
}
```

---

