Para consultar os líderes da liga deve ser enviado uma **query graphql** chamada `abpLeaders` para a API.

Exemplo:

```js
query leaders {
  abpLeaders{
    id
    nickname
    numWins
    numLosses
    numBattles
    battles{
      trainer{
        nickname
      }
      leader{
        id
      }
      winner
      battleDatetime
    }
    pokemonType
    role
  }
}
```

Resposta:

```json
{
  "data": {
    "abpLeaders": [
      {
        "id": "1",
        "nickname": "bar",
        "numWins": 1,
        "numLosses": 0,
        "numBattles": 1,
        "battles": [
          {
            "trainer": {
              "nickname": "Sidney"
            },
            "leader": {
              "id": "1"
            },
            "winner": "bar",
            "battleDatetime": "2019-06-28"
          }
        ],
        "pokemonType": "NORMAL",
        "role": "GYM_LEADER"
      },
      {
        "id": "2",
        "nickname": "foo",
        "numWins": 0,
        "numLosses": 0,
        "numBattles": 0,
        "battles": [],
        "pokemonType": "DRAGON",
        "role": "GYM_LEADER"
      },
      {
        "id": "3",
        "nickname": "eggs",
        "numWins": 0,
        "numLosses": 0,
        "numBattles": 0,
        "battles": [],
        "pokemonType": "ROCK",
        "role": "GYM_LEADER"
      }
    ]
  }
}
```