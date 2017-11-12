### Histórico de Revisões

| Data       | Versão | Descrição            | Autor             |
|:----------:|:------:|:--------------------:|:-----------------:|
| 27/09/2017 | 1.0 | Criação do Documento e adição de user stories  | Victor Moura | 
| 29/10/2017 | 1.1 | Vinculando user stories às épicas | Victor Moura | 
| 05/11/2017 | 1.2 | Adicionando épica: Como um usuário, desejo compartilhar minha biblioteca steam | Lucas Henrique | 
| 12/11/2017 | 1.3 | Adicionando épica: Como um usuário, desejo ter um mecanismo de segurança a mais | Romeu Antunes | 
| 12/11/2017 | 2.0 | Adicionando features e linkando-as com as respectivas user stories | Lucas Henrique |
| 12/11/2017 | 2.1 | Adicionando imagens aos features | Lucas Henrique |
| 12/11/2017 | 2.2 | Adicionando épica: Como usuário, eu desejo fornecer meus dados de hardware à steam | Lucas Henrique |


Product Owners: Arthur Assis, Lucas Malta, Romeu Carvalho, Victor Moura e Vitor Falcão
## _Épicas e suas user stories_
#### - Como um usuário, eu desejo ter uma lista de desejos para poder manter meus produtos favoritos e comprá-los mais tarde.

|ID | Tema | Eu, como | Desejo | Para | Notas | Prioridade | Status |
| - | ---- | -------- | ------ | -------- | ----- | ---------- | ------ |
| US01| Lista de desejos | jogador | adicionar jogo à lista de desejos | poder salvar meus produtos desejados e comprá-los posteriormente | | Baixa | Não implementado |
| US02 | Lista de desejos | jogador | visualizar a minha lista de desejos | poder comprar um item previamente salvo | | Baixa | Não implementado |
| US03 | Lista de desejos | jogador | visualizar a lista de desejos dos meus amigos | poder comprar um item previamente salvo por ele | | Baixa | Não implementado |

##### _Features envolvidas_
|  ID  | Descrição | User stories relacionadas | 
| ---- | --------- | ------------------------- |
| FT01 | Lista de desejos | US01, US02, US03   |  

---


#### - Como um usuário, eu desejo jogar jogos para meu entretenimento.

|ID | Tema | Eu, como | Desejo | Para | Notas | Prioridade | Status |
| - | ---- | -------- | ------ | -------- | ----- | ---------- | ------ |
| US04 | Jogos | jogador | instalar um jogo no meu computador | que eu possa jogá-lo | | Alta | Não implementado |
| US05 | Jogos | jogador | desinstalar um jogo do meu computador | que eu possa liberar armazenamento | | Alta | Não implementado |
| US06 | Jogos | jogador | iniciar um jogo da minha biblioteca | que eu possa jogar o jogo | | Alta | Não implementado |

##### _Features envolvidas_
|  ID  | Descrição | User stories relacionadas | 
| ---- | --------- | ------------------------- |
| FT02 | Instalador de jogos Steam | US04, US05  |  
| FT03 | Iniciador de jogos Steam | US06 |

---

#### - Como um usuário, eu desejo convidar meus amigos para jogar comigo.

|ID | Tema | Eu, como | Desejo | Para | Notas | Prioridade | Status |
| - | ---- | -------- | ------ | -------- | ----- | ---------- | ------ |
| US07 | Jogos | jogador | ver a lista de amigos que possuem os jogos que eu quero jogar | convidá-los a jogar comigo | | Media | Não implementado |
| US08 | Jogos | jogador | enviar convite para um amigo | que possamos jogar juntos | | Media | Não implementado |
| US09 | Jogos | jogador | aceitar convite de um amigo | que possamos jogar juntos | | Media | Não implementado |
| US10 | Jogos | jogador | adicionar um amigo | que possamos interagir por meio da Steam | | Media | Não implementado |

##### _Features envolvidas_
|  ID  | Descrição | User stories relacionadas | 
| ---- | --------- | ------------------------- |
| FT04 | Lista de amigos | US07, US08, US09, US10  |  

---

#### - Como um usuário, eu desejo comprar jogos do meu interesse.

|ID | Tema | Eu, como | Desejo | Para | Notas | Prioridade | Status |
| - | ---- | -------- | ------ | -------- | ----- | ---------- | ------ |
| US11 | Loja | visitante | visualizar loja Steam | poder ter acesso aos produtos oferecidos | | Alta | Não implementado |
| US12 | Loja | jogador | comprar jogo | poder ter acesso à ele | | Alta | Não implementado |
| US13 | Loja | jogador | realizar pagamento | poder finalizar minha compra | | Alta | Não implementado |
| US14 | Loja | visitante | buscar jogos do meu interesse | que eu possa ter acesso à página do jogo | | Alta | Não implementado |
| US15 | Loja | jogador | adicionar um jogo ao meu carrinho de compras | poder comprar o jogo | | Alta | Não implementado|
| US16 | Loja | jogador | solicitar reembolso de um jogo | poder ter meu dinheiro de volta | | Media | Não implementado |
| US17 | Loja | jogador | ativar um jogo por chave externa | não precisar comprar o jogo pela loja Steam | | Media | Não implementado |

##### _Features envolvidas_
|  ID  | Descrição | User stories relacionadas | 
| ---- | --------- | ------------------------- |
| FT05 | Loja Steam | US11, US12, US13, US14  | 
| FT06 | Reembolso Steam | US16 |
| FT07 | Ativação por chave externa | US17 | 

---

#### - Como um usuário, eu desejo comprar jogos para os meus amigos.

|ID | Tema | Eu, como | Desejo | Para | Notas | Prioridade | Status |
| ---- | ---- | -------- | ------ | -------- | ----- | ---------- | ------ |
| US18 | Loja | jogador | buscar jogos de interesse dos meus amigos | poder comprar o jogo para ele | | Baixa | Não implementado | 
| US19 | Loja | jogador | comprar jogo como presente | poder presentear um amigo | | Baixa | Não implementado |

##### _Features envolvidas_
|  ID  | Descrição | User stories relacionadas | 
| ---- | --------- | ------------------------- |
| FT05 | Loja Steam | US18, US19 | 

---

#### - Como um usuário, eu desejo ter uma conta Steam.

|ID | Tema | Eu, como | Desejo | Para | Notas | Prioridade | Status |
| - | ---- | -------- | ------ | -------- | ----- | ---------- | ------ |
| US20 | Conta Steam | usuário | criar uma conta Steam | ter acesso aos recursos exclusivos para clientes | | Alta | Não implementado |
| US21 | Conta Steam | usuário | realizar login na minha conta Steam | ter acesso aos recursos do meu interesse | | Alta | Não implementado |

##### _Features envolvidas_
|  ID  | Descrição | User stories relacionadas | 
| ---- | --------- | ------------------------- |
| FT08 | Criação de contas Steam | US20 | 
| FT09 | Login Steam | US21 |

---

#### - Como um usuário, desejo compartilhar minha biblioteca steam
|ID | Tema | Eu, como | Desejo | Para | Notas | Prioridade | Status |
| - | ---- | -------- | ------ | -------- | ----- | ---------- | ------ |
| US22 | Jogos | usuário | compartilhar meus jogos | que meus amigos possam jogá-los | | Média| Não implementado |

##### _Features envolvidas_
|  ID  | Descrição | User stories relacionadas | 
| ---- | --------- | ------------------------- |
| FT10 | Compartilhamento de biblioteca Steam | US22 | 

---

#### - Como um desenvolvedor, desejo integrar meu jogo com os serviços Steam.

|ID | Tema | Eu, como | Desejo | Para | Notas | Prioridade | Status |
| - | ---- | -------- | ------ | -------- | ----- | ---------- | ------ |
| US23 | Steamworks | desenvolvedor | vincular meu jogo aos serviços Steam | tornar meu jogo compatível com a Steam | | Alta | Não implementado |

##### _Features envolvidas_
|  ID  | Descrição | User stories relacionadas | 
| ---- | --------- | ------------------------- |
| FT11 | Steam Direct | US23 | 

---

#### - Como um desenvolvedor, desejo disponibilizar um jogo meu na Steam.

|ID | Tema | Eu, como | Desejo | Para | Notas | Prioridade | Status |
| - | ---- | -------- | ------ | -------- | ----- | ---------- | ------ |
| US24 | Steam Direct | desenvolvedor | participar de um processo de envio de jogo à Steam | disponibilizar meu produto na Steam | | Alta | Não implementado |

##### _Features envolvidas_
|  ID  | Descrição | User stories relacionadas | 
| ---- | --------- | ------------------------- |
| FT11 | Steam Direct | US24 | 

---

#### - Como um usuário, desejo participar de um sistema de avaliação de jogos.

|ID | Tema | Eu, como | Desejo | Para | Notas | Prioridade | Status |
| - | ---- | -------- | ------ | -------- | ----- | ---------- | ------ |
| US25 | Loja | jogador | visualizar avaliação dos jogos que eu pretendo comprar | ter acesso à opinião de outros jogadores | | Media | Não implementado |
| US26 | Loja | jogador | avaliar um jogo que eu comprei | outros jogadores terem acesso à minha opinião | | Media | Não implementado |
| US27 | Loja | desenvolvedor | responder às avaliações do meu jogo | responder questionamentos dos avaliadores | | Media | Não implementado |

##### _Features envolvidas_
|  ID  | Descrição | User stories relacionadas | 
| ---- | --------- | ------------------------- |
| FT12 | Página do jogo | US25, US26, US27 | 

---

#### - Como um usuário, desejo ter um mecanismo de segurança a mais para realizar transações monetárias 
|ID | Tema | Eu, como | Desejo | Para | Notas | Prioridade | Status |
| - | ---- | -------- | ------ | -------- | ----- | ---------- | ------ |
| US28 | Transações Monetárias | Usuário | ter um mecanismo de segurança a mais para realizar transações monetárias | evitar fraudes ou erros previstos | | Media | Implementado |

##### _Features envolvidas_
|  ID  | Descrição | User stories relacionadas | 
| ---- | --------- | ------------------------- |
| FT13 | Autenticação em dois fatores | US28 | 

---
#### - Como usuário, eu desejo fornecer meus dados de hardware à steam
|ID | Tema | Eu, como | Desejo | Para | Notas | Prioridade | Status |
| - | ---- | -------- | ------ | -------- | ----- | ---------- | ------ |
| US29 | Steamworks | Usuário | fornecer meus dados de hardware à steam  | que eu possa auxiliar na melhora da plataforma | | Baixa | Implementado |

##### _Features envolvidas_
|  ID  | Descrição | User stories relacionadas | 
| ---- | --------- | ------------------------- |
| FT14 | Pesquisa de hardware Steam | US29 |  

---
## Features
|  ID  | Descrição | User stories relacionadas | 
| ---- | --------- | ------------------------- |
| FT01 | [Lista de desejos](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/blob/master/Features/lista_de_desejos.png?raw=true) | US01, US02, US03   |
| FT02 | [Instalador de jogos Steam](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/blob/master/Features/instalar_jogo.png?raw=true) | US04, US05  |  
| FT03 | [Iniciador de jogos Steam](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/blob/master/Features/iniciador_de_jogos.png?raw=true) | US06 |
| FT04 | [Lista de amigos](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/blob/master/Features/lista_de_amigos.png?raw=true) | US07, US08, US09, US10  |  
| FT05 | [Loja Steam](https://raw.githubusercontent.com/RomeuCarvalhoAntunes/Requisitos-2017-2/master/Features/loja_steam.png) | US11, US12, US13, US14, US18, US19  | 
| FT06 | [Reembolso Steam](http://store.steampowered.com/steam_refunds/?l=brazilian) | US16 |
| FT07 | [Ativação por chave externa](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/blob/master/Features/chave_de_jogo.png?raw=true) | US17 | 
| FT08 | [Criação de contas Steam](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/blob/master/Features/criar_conta.png?raw=true) | US20 | 
| FT09 | [Login Steam](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/blob/master/Features/login.png?raw=true) | US21 |
| FT10 | [Compartilhamento de biblioteca Steam](http://store.steampowered.com/promotion/familysharing?l=brazilian) | US22 | 
| FT11 | [Steam Direct](https://partner.steamgames.com/steamdirect) | US23, US24 |
| FT12 | [Página do jogo](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/blob/master/Features/pagina_de_jogo.png?raw=true) | US25, US26, US27 | 
| FT13 | [Autenticação em dois fatores](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/blob/master/Features/autenticacao_2_fatores_steam.png?raw=true) | US28 | 
| FT14 | [Pesquisa de hardware Steam](http://store.steampowered.com/hwsurvey/?l=portuguese) | US29 |  
