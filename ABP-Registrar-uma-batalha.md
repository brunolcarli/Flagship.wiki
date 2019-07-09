Uma batalha da liga é sempre realizada entre um treinador e um líder. Para registrar uma nova batalha é necessário enviar uma **mutation graphql** chamada `createBattle` para a API.

A mutation recebe três inputs:

- `trainerNickname` : **STRING** : *Required*
- `leaderNickname` : **STRING** : *Required*
- `winner` : **STRING** : *Required*

Os inputs `trainerNickname` e `leaderNickname` devem ser os nomes cadastrados no banco de dados do treinador e do líder, respectivamente. O input `winner` deve ser o nick do vencedor, que deve obrigatoriamente ser idêntico à um dos nicks fornecidos para `trainerNickname` e `leaderNickname`.


## Exemplo:

```js
mutation{
  createBattle(input:{
    trainerNickname: "guga",
    leaderNickname: "witney",
    winner: "witney"
  }){
    battle{
      trainer{
        nickname
      }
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
    "createBattle": {
      "battle": {
        "trainer": {
          "nickname": "guga"
        },
        "leader": {
          "nickname": "witney"
        },
        "winner": "witney",
        "battleDatetime": "2019-07-09"
      }
    }
  }
}
```

