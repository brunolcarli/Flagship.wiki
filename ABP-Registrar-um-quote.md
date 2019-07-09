Para registrar um novo quote no banco de dados é necessário enviar uma **mutation graphql** chamada `createAbpQuote` para a API.

A mutation recebe um único input que deve ser a mensagem a ser armazenada.

- `quote` : **STRING** : *Required*

## Exemplo:


```js
mutation{
  createAbpQuote(input:{
    quote: "ABP vai bombar"
  }){
    response
  }
}
```

Resposta:

```json
{
  "data": {
    "createAbpQuote": {
      "response": "ABP vai bombar"
    }
  }
}
```