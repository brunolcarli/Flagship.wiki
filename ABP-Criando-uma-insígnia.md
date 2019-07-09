Ao subir o servidor da Lisa pela primeira vez, o banco de dados estará vazio e nenhuma insígnia estará cadastrada, elas devem ser cadastradas manualmente.

A requisição a ser enviada para a API é uma **mutation graphql** chamada `createBadge`, que recebe um *input* do tipo ENUM, cujos campos ja estão pré-definidos, sendo eles as insígnias listadas na seção [sobre a aplicação](https://github.com/brunolcarli/Lisa/wiki/About-ABP).

## Exemplo de requisição


```js
mutation createBadge{
  createBadge(input:{
    reference: DRAGON
  }){
    badge{
      id
      reference
    }
  }
}
```

Resposta:

```json
{
  "data": {
    "createBadge": {
      "badge": {
        "id": "2",
        "reference": "DRAGON"
      }
    }
  }
}
```