| Data       | Versão | Descrição               | Autor             |
|:----------:|:------:|:-----------------------:|:-----------------:|
| 30/10/2017 | 1.0    | Criação do documento        | Romeu Antunes     |
| 30/10/2017 | 1.1    | Adicionando sinônimos       | Victor Moura      |
| 31/10/2017 | 1.2    | Refatorando formatação      | Arthur Assis      |
| 31/10/2017 | 1.3    | Refatorando links           | Arthur Assis      |
| 31/09/2017 | 1.4    | Adicionando links com Cenários | Romeu Antunes  e Lucas Henrique  |
| 08/11/2017 | 1.5    | Refatorando links           | Arthur Assis      |
| 08/11/2017 | 1.6    | Histórico de revisões       | Arthur Assis      |
<br />

Léxicos responsáveis por esclarecer qualquer dúvida a respeito de termos ultilizados nesta wiki durante o projeto Steam.

---

## Aplicativo

| NOME          | Aplicativo                             |
|---------------|----------------------------------------|
| NOÇÃO         | Produto do sistema.   |
| CLASSIFICAÇÃO | Sujeito                                |
| IMPACTO(S)    | 1 - [Usuário](#usuário) inicia o aplicativo Steam.<br/> 2 - [Usuário](#usuário) [adiciona um jogo ou aplicativo a lista de desejos](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Cen%C3%A1rios#adicionar-um-jogo-da-steam-%C3%A0-lista-de-desejos).<br/> 3 - [Usuário](#usuário) [adiciona jogo ou aplicativo](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Cen%C3%A1rios#ter-acesso-%C3%A0-um-jogo-pago-da-steam) à [biblioteca](#biblioteca).<br/> 4 - [Usuário](#usuário) [avalia jogo](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Cen%C3%A1rios#avaliar-produto) ou aplicativo.     |
| SINÔNIMO(S)   | Aplicação, Jogo, Produto                             |

<br />

## Avaliação

| NOME          | Avaliação                                                               |
|---------------|-------------------------------------------------------------------------|
| NOÇÃO         | Avaliação realizada pelo [usuário](#usuário) a respeito de um [aplicativo](#aplicativo) adquirido. |
| CLASSIFICAÇÃO | Objeto                                                                  |
| IMPACTO(S)    | 1 - [Usuário](#usuário) [avalia jogo ou aplicativo.](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Cen%C3%A1rios#avaliar-produto) <br /> 2 - [Desenvolvedor](#desenvolvedor) [envia a resposta da avaliação.](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Cenários#responder-avalia%C3%A7%C3%A3o-de-produto)                  |
| SINÔNIMO(S)   | Review                                                                  |

<br />

## Biblioteca

| NOME          | Biblioteca                                                          |
|---------------|---------------------------------------------------------------------|
| NOÇÃO         | Funcionalidade da Steam que permite o catálogo de [jogos](#aplicativo) do [usuário](#usuário). |
| CLASSIFICAÇÃO | Objeto                                                              |
| IMPACTO(S)    | 1 - [Usuário](#usuário) [adiciona jogo ou aplicativo à biblioteca.](/Requisitos-2017-2/wiki/Cen%C3%A1rios#ter-acesso-%C3%A0-um-jogo-pago-da-steam)  <br/> 2 - [Usuário](#usuário) [joga um jogo disponível em sua biblioteca.](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Cen%C3%A1rios#jogar-um-jogo)            |
| SINÔNIMO(S)   | Library, Lista de jogos                                                            |

<br />

## Carrinho da Steam

| NOME          | Carrinho da Steam                                                          |
|---------------|----------------------------------------------------------------------------|
| NOÇÃO         | Funcionalidade da Steam que permite colocar vários [jogos](#aplicativo) em uma só compra. |
| CLASSIFICAÇÃO | Objeto                                                                     |
| IMPACTO(S)    | 1- [Usuário](#usuário) [adiciona produto ao carrinho.](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Cen%C3%A1rios#ter-acesso-%C3%A0-um-jogo-pago-da-steam)                                   |
| SINÔNIMO(S)   | Cart                                                                       |


<br />

## Carteira da Steam
| NOME          | Carteira da Steam                                               |
|---------------|-----------------------------------------------------------------|
| NOÇÃO         | Espaço onde fica guardado o dinheiro depositado na conta steam. |
| CLASSIFICAÇÃO | Objeto                                                          |
| IMPACTO(S)    | 1 - [Usuário](#usuário) adiciona fundos a sua carteira Steam. <br/> 2 - [Usuário](#usuario) [solicita 100% de reembolso na sua carteira Steam](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Cen%C3%A1rios#solicitar-reembolso).                |
| SINÔNIMO(S)   | Steam Wallet                                                    |

<br />

## Chave do Jogo
| NOME          | Chave do Jogo                                              |
|---------------|------------------------------------------------------------|
| NOÇÃO         | Chave utilizada para ativar um [jogo](#aplicativo) comprado externamente. |
| CLASSIFICAÇÃO | Objeto                                                     |
| IMPACTO(S)    | 1 - [Usuário](#usuário) [insere a chave do jogo.](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Cen%C3%A1rios#ativa%C3%A7%C3%A3o-de-produto-por-chave)                       |
| SINÔNIMO(S)   | Key, Game key                                              |

<br />

## Comunidade
| NOME          | Comunidade                                        |
|---------------|---------------------------------------------------|
| NOÇÃO         | Grupo de [usuários](#usuário) que usam a Steam.               |
| CLASSIFICAÇÃO | Sujeito                                           |
| IMPACTO(S)    | 1 - [Comunidade avalia o jogo ou aplicativo](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Cen%C3%A1rios#avaliar-produto) <br />2 - [Usuário](#usuário) seleciona se sua [avaliação](#avaliação) [será visível para a comunidade ou apenas para amigos.](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Cen%C3%A1rios#avaliar-produto) |
| SINÔNIMO(S)   | Community                                         |

<br />

## Desenvolvedor
| NOME          | Desenvolvedor                                    |
|---------------|--------------------------------------------------|
| NOÇÃO         | [Usuário](#usuário) que produz o [jogo](#aplicativo).                       |
| CLASSIFICAÇÃO | Sujeito                                          |
| IMPACTO(S)    | 1 - Desenvolvedor desenvolve [jogo](#aplicativo) para a [comunidade](#comunidade). |
| SINÔNIMO(S)   | Dev, developer                                   |

<br />

## Funcionário da Steam
| NOME          | Funcionário da Steam                                    |
|---------------|--------------------------------------------------|
| NOÇÃO         | Represntante da Steam.                       |
| CLASSIFICAÇÃO | Sujeito                                          |
| IMPACTO(S)    | 1 - [O funcionário da Steam aprova o reembolso](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Cenários#solicitar-reembolso). |
| SINÔNIMO(S)   |                                    |

<br />

## Gameplay
| NOME          | Gameplay                                 |
|---------------|------------------------------------------|
| NOÇÃO         | Como o [jogo](#aplicativo) é jogado, como ele funciona. |
| CLASSIFICAÇÃO | Objeto                                   |
| IMPACTO(S)    | 1 - O jogo é [jogo](#aplicativo) em primeira pessoa.  |
| SINÔNIMO(S)   |                                          |

<br />

## Inventário
| NOME          | Inventário                                                                  |
|---------------|-----------------------------------------------------------------------------|
| NOÇÃO         | Funcionalidade da Steam que permite visualizar os itens adquiridos em [jogo](#aplicativo). |
| CLASSIFICAÇÃO | Objeto                                                                      |
| IMPACTO(S)    | 1 - [Usuário](#usuário) vende um item de seu inventário.                                |
| SINÔNIMO(S)   |                                                                             |

<br />

## Lista de Desejos
| NOME          | Lista de Desejos                                     |
|---------------|------------------------------------------------------|
| NOÇÃO         | [Jogos](#aplicativo) adicionados para futura compra do [usuário](#usuário).     |
| CLASSIFICAÇÃO | Objeto                                               |
| IMPACTO(S)    | 1 - [Usuário](#usuário) [adiciona produto a sua lista de desejos.](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Cenários#adicionar-um-jogo-da-steam-%C3%A0-lista-de-desejos) |
| SINÔNIMO(S)   | Wishlist                                             |

<br />

## Loja Steam
| NOME          | Loja Steam                                                |
|---------------|-----------------------------------------------------------|
| NOÇÃO         | Local onde o [usuário](#usuário) tem acesso aos [aplicativos](#aplicativo) da steam. |
| CLASSIFICAÇÃO | Objeto                                                    |
| IMPACTO(S)    | 1 - [Usuário](#usuário) [acessa loja steam.](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Cenários#acessar-p%C3%A1gina-do-jogo-na-loja-steam)                            |
| SINÔNIMO(S)   | Steam store                                               |

<br />

## Mercado Steam
| NOME          | Mercado Steam                                  |
|---------------|------------------------------------------------|
| NOÇÃO         | Local onde itens ganhos em [jogo](#aplicativo) são ofertados. |
| CLASSIFICAÇÃO | Objeto                                         |
| IMPACTO(S)    | 1 - [Usuário](#usuário) acessa o mercado Steam.            |
| SINÔNIMO(S)   | Market                                         |

<br />

## Multiplayer
| NOME          | Multiplayer                                                                              |
|---------------|------------------------------------------------------------------------------------------|
| NOÇÃO         | [Jogos](#aplicativo) que permitem que vários jogadores participem simultaneamente de uma mesma partida. |
| CLASSIFICAÇÃO | Sujeito                                                                                  |
| IMPACTO(S)    | 1 - O [jogo](#aplicativo) é jogado em modo Multiplayer.                                                 |
| SINÔNIMO(S)   | Multijogador                                                                             |

<br />

## Página do Jogo
| NOME          | Página do Jogo                                                                    |
|---------------|--------------------------------------------------------------------------------|
| NOÇÃO         | Página na plataforma onde é possível comprar e visualizar informações do [jogo](#aplicativo). |
| CLASSIFICAÇÃO | Objeto                                                                         |
| IMPACTO(S)    | 1 - [Usuário](#usuário) [acessa a página do jogo.](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Cenários#acessar-p%C3%A1gina-do-jogo-na-loja-steam)                                           |
| SINÔNIMO(S)   |                                                                                |


<br />

## Perfil Steam
| NOME          | Perfil Steam                                                                                          |
|---------------|-------------------------------------------------------------------------------------------------------|
| NOÇÃO         | Espaço público ou privado, definido pelo [usuário](#usuário), onde é possível exibir informações sobre o [usuário](#usuário). |
| CLASSIFICAÇÃO | Objeto                                                                                                |
| IMPACTO(S)    | 1 - [Usuário](#usuário) altera seus dados no perfil da steam.                                                     |
| SINÔNIMO(S)   | Steam Profile                                                                                         |

<br />

## Singleplayer
| NOME          | Singleplayer                                                          |
|---------------|-----------------------------------------------------------------------|
| NOÇÃO         | [Jogo](#aplicativo) que possibilita a participação de apenas um jogador por partida. |
| CLASSIFICAÇÃO | Objeto                                                               |
| IMPACTO(S)    | 1 - O [jogo](#aplicativo) é jogado em modo Singleplayer.                             |
| SINÔNIMO(S)   |                                                                       |

<br />

## Steamworks
| NOME          | Steamworks                                                 |
|---------------|------------------------------------------------------------|
| NOÇÃO         | Plataforma paralela à Steam utilizada por [desenvolvedores](#desenvolvedor). |
| CLASSIFICAÇÃO | Objeto                                                     |
| IMPACTO(S)    | 1 - [Desenvolvedor](#desenvolvedor) [se cadastra na Steamworks.](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Cenários#submeter-jogo-%C3%A0-steam)               |
| SINÔNIMO(S)   |                                                            |

<br />

## Usuário
| NOME          | Usuário                                              |
|---------------|------------------------------------------------------|
| NOÇÃO         | Pessoa que utiliza as funcionalidades do sistema.    |
| CLASSIFICAÇÃO | Sujeito                                              |
| IMPACTO(S)    | 1 - [Usuário tem o pagamento realizado com sucesso](RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Cenários#realizar-pagamento) <br /> 2 - [Usuário joga o](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Cenários#ter-acesso-%C3%A0-um-jogo-gratuito-da-steam) [jogo](#aplicativo) <br /> 3 - [Usuário envia sua](RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Cenários#ter-acesso-%C3%A0-um-jogo-gratuito-da-steam) [avaliação](#avalia%C3%A7%C3%A3o). |
| SINÔNIMO(S)   |                                                      |

<br />

## Visitante
| NOME          | Visitante                                            |
|---------------|------------------------------------------------------|
| NOÇÃO         | Pessoa que acessa a [aplicação](#aplicativo) sem estar logado.      |
| CLASSIFICAÇÃO | Sujeito                                              |
| IMPACTO(S)    | 1 - [Visitante é cadastrado com sucesso](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Cenários#cadastrar-se-na-plataforma-steam) |
| SINÔNIMO(S)   |                                                      |
