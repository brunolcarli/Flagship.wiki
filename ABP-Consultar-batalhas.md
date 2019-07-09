Para consultar as batalhas registradas é necessário enviar uma **query graphql** chamada `abpBattles` para a API.

Exemplo:


```js
query{
  abpBattles{
    trainer{
      id
      nickname
    }
    leader{
      id
      nickname
    }
    winner
    battleDatetime
  }
}
```


Resposta:


```json
{
  "data": {
    "abpBattles": [
      {
        "trainer": {
          "id": "1",
          "nickname": "treinador1"
        },
        "leader": {
          "id": "1",
          "nickname": "lider1"
        },
        "winner": "treinador1",
        "battleDatetime": "2019-06-28"
      }
    ]
  }
}
```