As insígnias podem ser consultadas através do envio de uma **query graphql** para o servidor da Lisa.

A query chama-se `abpBadges`, e pode ser realizada como no exemplo abaixo:

```js
query badges{
  abpBadges{
    id
    reference
  }
}
```

A Lisa deve responder, por exemplo com os seguintes dados:

```json
{
  "data": {
    "abpBadges": [
      {
        "id": "1",
        "reference": "NORMAL"
      },
      {
        "id": "2",
        "reference": "ROCK"
      },
      {
        "id": "3",
        "reference": "ELECTRIC"
      },
      {
        "id": "4",
        "reference": "GHOST"
      },
      {
        "id": "5",
        "reference": "ICE"
      },
      {
        "id": "6",
        "reference": "POISON"
      },
      {
        "id": "7",
        "reference": "WATER"
      },
      {
        "id": "8",
        "reference": "DARK"
      },
      {
        "id": "9",
        "reference": "GRASS"
      },
      {
        "id": "10",
        "reference": "DRAGON"
      },
      {
        "id": "11",
        "reference": "FAIRY"
      },
      {
        "id": "12",
        "reference": "PSYCHIC"
      }
    ]
  }
}
```