ABP (sigla para *Arena de Batalhas Pokémon*) é uma aplicação dedicada à [liga ABP](https://www.facebook.com/groups/abpbr/) reunindo diversos treinadores pokémon para disputar batalhas através do [showdown](https://play.pokemonshowdown.com/).

A Liga é composta por:

- **Treinadores**: Jogadores que disputarão pela vitória, batalhando contra os líderes da liga em busca do prêmio final e o título de **campeão**.
- **Líderes**: Líderes são mestres pokémon que dominam um tipo específico de pokémon (Ex.: Água). Os líderes são compostos por:
    * Gym Leader: Líderes de Ginásio, detentores das insígnias que representam o tipo único de pokémon utilizado por este líder. Se um líder for vencido por um treinador este deverá presentar o treinador com a insignia que representa seu ginásio e tipo de pokémon.
    * Elite Four: São os líderes mais vorazes do mundo pokémon, exímios treinadores de um tipo de pokémon assim como os líderes. Quando um treinador conquistar todas as insígnias da liga, este poderá desafiar os membros da *Elite Four*. O desafio é vencer os quatro membros da Elite com um mesmo time. Se vencer o desafio, poderá então enfrentar o campeão (AKA *Champion*).
    * Champion: O campeão da liga é o último oponente a ser desafiado por um treinador da liga, sendo um expert em batalhas pokémon, o campeão utiliza um time composto por vários tipos diferentes, utilizando-se das mais diversas estratégias de combate. Para desafiar o líder, um treinador deve possuir todas as insígnias e ter vencido todos os quatro integrantes da Elite Four, e ao vencê-lo sagrar-se-á o novo campeão e vencedor da liga.


As insígnias da liga são:

- NORMAL
- ROCK
- ELECTRIC
- GHOST
- POISON
- DARK
- GRASS
- DRAGON
- PSYCHIC

## Objetivos da aplicação

Esta aplicação pretende, como serviço, armazenar dados da liga ABP, como Treinadores cadastrados, Líderes cadastrados, registros de batalhas, etc.

A API fornece a base de dados para armazenamento de informações da aplicação, que será acessada por um [BOT](https://github.com/brunolcarli/Oak-Discord-Bot) através da interface do Discord, cujo receberá os inputs dos usuários pela interface do prórpio Discord, realizando as requisições para a API e retornando a resposta para a interface.

A API ainda permite que outras interfaces possam vir a realizar requisições, no caso de uma interface de administração, website, aplicação móvel, etc. poderá estar consumindo dados da API.