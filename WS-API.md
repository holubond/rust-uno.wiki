Každá WS zpráva pro klienta obsahuje pole `type`, které definuje typ zprávy. Jednotlivé typy jsou rozepsány níže.

##### Navázání spojení
*Klient -> Game Server*
`GS/game/{gameID}/player/{name}/token/{token}`

---

# STATUS

Po přijetí zprávy následuje kompletní překreslení obrazovky klienta.

*Game Server -> Klient*

Pro hru, která ještě nezačala:
```typescript
{
  type: 'STATUS',
  status: 'LOBBY',
  author: String,
  you: String,      //jméno hráče, který žádal o status
  players: String[] //jména všech hráčů
}
```

Pro běžící hru
```typescript
{
  type: 'STATUS',
  status: 'RUNNING',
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
    color: 'RED' | 'YELLOW' | 'GREEN' | 'BLUE' | 'BLACK',
    type: 'VALUE' | 'SKIP' | 'REVERSE' | 'DRAW2' | 'DRAW4' | 'WILD',
    value: Number | undefined //pouze pokud je karta typu VALUE
  }[]
}
```

Pro hru, která skončila
```typescript
{
  type: 'STATUS',
  status: 'FINISHED',
  author: String,
  you: String,
  players: String[] //hráči v pořadí, v jakém skončili
}
```

---

