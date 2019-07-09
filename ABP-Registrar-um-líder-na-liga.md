Para registrar um novo líder na liga é preciso enviar uma **mutation graphql** chamada `createLeader` para a API.
A mutation possui três inputs:

- `nickname` : **STRING** : *Required*
- `pokemonType` :  **ENUM** : *Optional*
- `role` : **ENUM** : *Required*

O input `nickname` será o nome do líder a ser cadastrado. O input `pokemonType` é um ENUM informando qual tipo de pokémon o líder utiliza (Ex: WATER, FIRE, DRAGON, etc.) e somente deve ser opcional se e ele for um líder de `role` CHAMPION.
O input `role` define o tipo de líder, sendo eles:

- `GYM_LEADER`;
- `ELITE_FOUR`;
- `CHAMPION`;

Exemplo:

```js
mutation createLeader{
  createLeader(input:{
    nickname: "Lt. Surge",
    pokemonType: ELECTRIC
    role: GYM_LEADER
  }){
    leader{
      id
      nickname
      pokemonType
      role
    }
  }
}

```

Resposta:

```json
{
  "data": {
    "createLeader": {
      "leader": {
        "id": "4",
        "nickname": "Lt. Surge",
        "pokemonType": "ELECTRIC",
        "role": "GYM_LEADER"
      }
    }
  }
}
```