Para registrar um novo treinador é preciso enviar uma **mutation graphql** chamada `createTrainer` para a API. A mutation possui apenas um input:

- `nickname` : **STRING** : *Required*

## Exemplo

```js
mutation createTrainer{
  createTrainer(input:{
    nickname: "Sidney"
  }){
    trainer{
      id
      nickname
    }
  }
}
```

Resposta:

```json
{
  "data": {
    "createTrainer": {
      "trainer": {
        "id": "2",
        "nickname": "Sidney"
      }
    }
  }
}
```