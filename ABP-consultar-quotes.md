Quotes são frases que podem ser armazenadas como lembrança para que seja eternamente lembradas pelos usuários da liga.

Para consultar os quotes salvos deve-se enviar uma **query graphql** chamada `abpQuotes` para a API.

Exemplo:


```js
query{
  abpQuotes
}
```

Resposta:

```json
{
  "data": {
    "abpQuotes": [
      "VAI SER EMOCIONANTE",
      "ABP vai bombar"
    ]
  }
}
```