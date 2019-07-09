Para adicionar uma insígnia à um treinador é preciso enviar uma **mutation graphql** chamada `addBadgeToTrainer`.
A mutation recebe dois inputs:

- `badge`: **ENUM** : *Required*
- `trainer` : **STRING** : *Required*

`badge` é um enum identificando qual insígnia será anexada ao trenador. E `trainer` deve ser o nickname do treinador cadastrado.

## Exemplo

```js
mutation addBadge{
  addBadgeToTrainer(input:{
    badge: DRAGON,
    trainer: "Sidney"
  }){
    trainer{
      id
      nickname
      isWinner
      numWins
      numLosses
      numBattles
      badges{
        id
        reference
      }
    }
  }
}
```


Resposta


```json
{
  "data": {
    "addBadgeToTrainer": {
      "trainer": {
        "id": "2",
        "nickname": "Sidney",
        "isWinner": null,
        "numWins": 0,
        "numLosses": 0,
        "numBattles": 0,
        "badges": [
          {
            "id": "2",
            "reference": "DRAGON"
          }
        ]
      }
    }
  }
}
```