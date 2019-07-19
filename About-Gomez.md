## Descrição

[Gomez](https://en.wikipedia.org/wiki/Gomez_Addams) é um telegram bot que acessa a Lisa para armazenar informações coletadas no chat do telegram.

O acesso pode ser realizado de duas formas:

- *Voluntária*: Quando um membro solicita um comando ao bot e ele precisa consultar a API para guardar ou coletar a informação;

- **Involuntária**: O bot está continuamente armazenando dados do chat por conta própria na API.

No caso de ações voluntárias, um usuário da interface do Telegram envia um comando ao bot, que pode ou não, realizar uma requisição à API. Por exemplo:

Membro solicita um quote aleatório:

```
/random_quote
```

O bot realiza uma query na Lisa para recuperar os dados de quotes e devolver um aleatoriamente na interface.

No caso de ações involuntárias, não há necessidade de um usuáruio solicitar comandos ao bot para que ele se comunique com o back-end. A cada mensagem recebida no chat em que o bot participa, ele envia a mensagem para a API, a mensagem é processada pelo framework [chatterbot](https://chatterbot.readthedocs.io/en/stable/) que armazena cada mensagem estabelecendo relação com as próximas mensagens e mensagens anteriores, estabelecendo um banco de dados de conversação.

Atualmente Gomez é um bot particular do grupo `Dia Internacional da Bera` AKA **blouves**.