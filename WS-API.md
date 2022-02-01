Každá WS zpráva pro klienta obsahuje pole `type`, které definuje typ zprávy. Jednotlivé typy jsou rozepsány níže.

##### Navázání spojení
*Klient -> Game Server*
`GS/ws/token/{token}`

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
  finishedPlayers: String[],  //hráči, kteří už se zbavili karet v pořadí, v jakém skončili
  cards: {
    color: 'RED' | 'YELLOW' | 'GREEN' | 'BLUE' | 'BLACK',
    type: 'VALUE' | 'SKIP' | 'REVERSE' | 'DRAW2' | 'DRAW4' | 'WILD',
    value: Number | undefined //pouze pokud je karta typu VALUE
  }[],
  topCard: Card,
  isClockwise: boolean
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

# PLAY CARD

Hráč zahrál kartu

*Server->klient*

```typescript
{
  type: 'PLAY CARD',
  who: String,    // jméno hráče, který zahrál kartu
  next: String,   // jméno hráče, který je tímto vyzván k tahu
  card: Card      // karta, která byla zahrána
}
```

---

# DRAW

Hráč si líznul kartu/karty.
Tato zpráva jde všem hráčům kromě toho, který si lízl.

*Server->klient*

```typescript
{
  type: 'DRAW',
  who: String,            // jméno hráče, který si líznul
  next: String,           // jméno hráče, který je tímto vyzván k tahu
  cards: Number           // počet karet, které si hráč lízl
}
```

---

# DRAW ME

Hráč si líznul karty.
Tato zpráva jde pouze hráči, který si líznul

*Server->klient*

```typescript
{
  type: 'DRAW ME',
  cards: Card[],
  next: String // Jméno hráče, který je po líznutí na tahu
}
```

---

# FINISH

Oznámení o tom, že se hráč zbavil poslední karty a vyhrál

*Server->klient*

```typescript
{
  type: 'FINISH',
  who: String   //jméno hráče
}
```

---

# PENALTY

Hráči, který zapomněl říct UNO, přijdou další karty do ruky

*Zpráva jde jen příjemci karet*

```typescript
{
  type: 'PENALTY',
  cards: Card[]
}
```

---

# GAINED_CARDS

Informace ostatním hráčům, že jiný hráč získal určitý počet karet (zapomněl říct UNO).

*Zpráva jde všem, kromě penalizovaného.*

*Není možné využít DRAW, protože tato zpráva nemění hráče na tahu*

```typescript
{
  type: 'GAINED CARD',
  who: String   // jméno hráče, který dostal karty
  number: Number // počet karet, které ten chudák dostal
}
```
