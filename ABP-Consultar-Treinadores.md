Para consultar os treinadores registrados no banco de dados é preciso enviar uma **query graphql** chamada `abpTrainers` para a API.

Exemplo:


```js
query trainers{
  abpTrainers{
    id
    nickname
    numWins
    numLosses
    numBattles
    badges{
      reference
    }
    battles{
      leader{
        nickname
      }
      winner
      battleDatetime
    }
  }
}
```

Resposta:

```json
{
  "data": {
    "abpTrainers": [
      {
        "id": "1",
        "nickname": "Guga",
        "numWins": 0,
        "numLosses": 1,
        "numBattles": 1,
        "badges": [
          {
            "reference": "NORMAL"
          }
        ],
        "battles": [
          {
            "leader": {
              "nickname": "bar"
            },
            "winner": "bar",
            "battleDatetime": "2019-06-28"
          }
        ]
      }
    ]
  }
}
```

**A resposta acima é meramente ilustrativa, um treinador não poderia ter insígnias sem ter vencido nenhuma batalha**