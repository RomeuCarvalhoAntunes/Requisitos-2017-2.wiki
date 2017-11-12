| Data       | Versão | Descrição               | Autor             |
|:----------:|:------:|:-----------------------:|:-----------------:|
| 30/10/2017 | 1.0    | Criação do documento        | Romeu Antunes     |
| 31/10/2017 | 1.1    | Linkando Cenários e léxicos | Arthur Assis      |
| 31/09/2017 | 1.2    | Reorganizando Cenários      | Romeu Antunes     |
| 03/11/2017 | 1.3    |Adicionando cenário<br /> Acessar página do jogo na Loja Steam | Victor Moura |
| 03/11/2017 | 1.4    |Editando cenário<br /> Realizar Pagamento | Victor Moura |
| 03/11/2017 | 1.5    |Editando cenário<br /> Ter acesso a um jogo pago da steam | Victor Moura |
| 03/11/2017 | 1.6    |Editando cenário<br /> Jogar um Jogo | Victor Moura |
| 04/11/2017 | 1.7    |Adicionando cenário<br /> Ter acesso a jogo gratuito Steam | Victor Moura |
| 04/11/2017 | 1.8    |Adicionando cenário<br /> compatilhamento de biblioteca | Victor Moura |
| 04/11/2017 | 1.9    |Adicionando cenário<br /> Responder avaliação | Victor Moura |
| 08/11/2017 | 2.0    | Refatorando links   | Arthur Assis      |
| 08/11/2017 | 2.1    |Adicionando cenário<br /> Autenticação em dois fatores | Romeu Antunes |
| 08/11/2017 | 2.2    | Histórico de revisões   | Arthur Assis      |
| 08/11/2017 | 2.2    | Criando cenário <br /> Responder questionario de analize de hardware   | Arthur Assis      |
<br />

Inicialmente, para o projeto steam, foram levantados 14 cenários que consideramos como necessários para melhor visualizar o fluxo do sistema. São eles:


---

## Cenários Geral.
Aqui estão listados e descritos os cenários que não necessitam de especificação de Ator.

###### Acessar a Steam pelo navegador

| Título    	| Acessar a Steam pelo navegador|
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Acessar a plataforma ou o site Steam de forma eficiente |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pós condição 1 - Acesso com sucesso |
| Atores | [Visitante](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#visitante), [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) ou [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#desenvolvedor) |
| Recursos | 1 - Acesso à Internet |
| Episódios | [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) inicia seu aparelho <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) inicia seu navegador <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) digita o endereço eletrônico da Steam <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) acessa com sucesso o site da Steam |
| Restrição | 1 - Falta de conexão com a internet |
| Exceção | 1 - Queda/Falta de conexão tanto pela steam ou pelo [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) <br/> 2 - Endereço eletrônico inválido |

<br/>

###### Acessar página do jogo na Loja Steam

| Título    	| Acessar página do jogo na Loja Steam|
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Acessar a [página de um jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#p%C3%A1gina-do-jogo) na [loja steam](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#loja-steam) |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pós condição 1 - Acesso com sucesso |
| Atores | [Visitante](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#visitante), [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) ou [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#desenvolvedor) |
| Recursos | 1 - Acesso à Internet |
| Episódios | [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) [acessa o site da Steam](#acessar-a-steam-pelo-navegador) <br/>  [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) busca o [jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) na [loja steam](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#loja-steam) <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) acessa, com sucesso, a [página do jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#p%C3%A1gina-do-jogo) desejado |
| Restrição | 1 - Falta de conexão com a internet |
| Exceção | 1 - Queda/Falta de conexão tanto pela steam ou pelo [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) <br/> 2 - [Jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) inexistente |

<br/>
<br/>
<br/>

## Cenários de Visitante
Aqui estão listados e descritos os cenários que o Ator [Visitante](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#visitante) pode realizar.

###### Cadastrar-se na plataforma Steam

| Título    	| Cadastrar-se na plataforma Steam |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Realizar cadastro de forma efetiva na plataforma Steam |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pós condição 1 - Cadastro efetuado com sucesso na plataforma |
| Atores | [Visitante](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#visitante) |
| Recursos | 1 - Acesso à internet <br/> 2 - Email válido |
| Episódios | [Visitante](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#visitante) [acessa o site da Steam](#acessar-a-steam-pelo-navegador) <br/> [Visitante](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#visitante) clica no botão "Iniciar sessão" <br/> [Visitante](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#visitante) clica no botão "Cadastrar-se" <br/> [Visitante](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#visitante) preenche os dados necessários <br/> [Visitante](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#visitante) recebe um email de confirmação <br/> [Visitante](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#visitante) confirma o cadastro pelo email recebido <br/> [Visitante](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#visitante) é cadastrado com sucesso|
| Restrição | 1 - Falta de conexão com a internet  <br/> 2 - [Visitante](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#visitante) sem email  |
| Exceção | 1 - Queda/Falta de conexão por parte do [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) e da Steam <br/> 2 - Email já registrado |

<br/>
<br/>
<br/>

## Cenários de usuário
Aqui estão listados e descritos os cenários que o Ator [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) pode realizar.

###### Adicionar um jogo da Steam à Lista de Desejos

| Título    	| Adicionar um jogo da Steam à Lista de Desejos |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Adicionar um [jogo ou aplicativo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) à [lista de desejos](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#lista-de-desejos) da plataforma Steam. |
| Contexto  	| Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré condição 1 - Não possuir o [jogo/aplicativo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) que deseja. <br/> Pré condição 3 - [jogo/aplicativo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) não adicionado à [lista de desejos](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#lista-de-desejos). <br/> Pós condição - [jogo/aplicativo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) adicionado à [lista de desejos](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#lista-de-desejos) |
| Atores    	| [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) |
| Recursos  	| 1 - Acesso à internet. <br/> 2 - Conta validada na Steam. |
| Episódios 	| [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) [acessa o site da Steam](#acessar-a-steam-pelo-navegador). <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) [busca e acessa](#acessar-página-do-jogo-na-loja-steam) [página do jogo/aplicativo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#página-do-jogo) que deseja adquirir. <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) clica no botão "Adicionar à [lista de desejos](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#lista-de-desejos)". <br/> [Jogo/aplicativo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) é adicionado a sua [lista de desejos](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#lista-de-desejos). |
| Restrição 	| 1 - [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) não logado <br/> 2 - [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) sem conta validada. <br/> 3 - Falta de conexão com a internet |
| Exceção   	| 1 - Queda/Falta de conexão por parte do [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) ou da Steam. |

<br/>

###### Ativação de produto por chave

| Título    	| Ativação de produto por chave |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Adicionar um [jogo/aplicativo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) comprado fora da [loja steam](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#loja-steam) à [bibliotecade jogos.](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#biblioteca)  |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário. <br/> Pré condição 1 - Não possuir o jogo na [biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#biblioteca). <br/> Pós-condição 1 - [jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) adicionado à [biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#biblioteca) do [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário)  |
| Atores | [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) |
| Recursos | 1 - Acesso à internet. <br/> 2 - Conta validada Steam.|
| Episódios | [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) [acessa o site da Steam](#acessar-a-steam-pelo-navegador). <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) clica na opção "[biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#biblioteca)". <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) clica na opção "Ativar um código de produto". <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) aceita os termos de compromisso. <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) insere a [chave do produto](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#chave-do-jogo). <br/> [Produto](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) é adicionado à [biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#biblioteca).|
| Restrição | 1 - Falta de conexão com a internet  <br/> 2 - [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) sem [chave](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#chave-do-jogo) |
| Exceção | 1 - Queda/Falta de conexão por parte do [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) e da Steam <br/> 2 - [Chave](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#chave-do-jogo) inválida |

<br/>

###### Autenticação em dois fatores
| Título    	| Autenticação em dois fatores |
| -------- | ----------------------------------------------------------------------------- |
| Obejtivo | Ao realizar uma transação tanto no [Mercado Steam](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/L%C3%A9xico#mercado-steam) quanto em outra parte da plataforma, desejo ser notificado para confirmar se estou realizando de fato aquela operação |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário. <br/> Pré condição 1 - Realizar uma operação no [Mercado Steam](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/L%C3%A9xico#mercado-steam) . <br/> Pós Condição 1 - Mensagem de confirmação enviada para o dispositvo do usuário |
| Atores | [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) |
| Recursos | 1 - Acesso à internet. <br/> 2 - Conta validada Steam. <br/> 3 - Possuir o [aplicativo](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/L%C3%A9xico#aplicativo) da Steam no seu dispositvo móvel |
| Episódios |  [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) acessa o [Mercado Steam](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/L%C3%A9xico#mercado-steam). <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) seleciona o produto que deseja comprar ou vender. <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) confirma a operação de acordo com os termos da Steam. <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) recebe a notificação em seu Possuir o [aplicativo](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/L%C3%A9xico#aplicativo) móvel <br/>  [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) Confirma a operação no [aplicativo](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/L%C3%A9xico#aplicativo) móvel <br/> Operação é processada corretamente. |
| Restrições | 1 - Falta de conexão com a internet  <br/> 2 - [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) sem o [aplicativo](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/L%C3%A9xico#aplicativo) móvel |
| Exceção | 1 - [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) não autentica a operação no [aplicativo](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/L%C3%A9xico#aplicativo) móvel. |

<br/>

###### Avaliar produto

| Título    	| Avaliar produto |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Realizar uma [avaliação](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#avaliação) a respeito de um [produto](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) adquirido.|
| Contexto  	|Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré condição 2 - Possuir o [jogo/aplicativo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) que deseja avaliar <br/> Pós condição - [avaliação](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#avaliação) publicada. |
| Atores    	| [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário), [Comunidade](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/L%C3%A9xico#comunidade) |
| Recursos  	| 1 - Acesso à internet.  <br/> 2 - Conta validada Steam. |
| Episódios 	| [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) [acessa o site da Steam](#acessar-a-steam-pelo-navegador). <br/>  [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) [busca e acessa](#acessar-página-do-jogo-na-loja-steam) [página do jogo/aplicativo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#p%C3%A1gina-do-jogo)  que deseja avaliar. <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) rola a página até a área de [avaliação](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#avaliação). <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) escreve a [avaliação](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#avaliação) sobre o [produto](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo). <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) seleciona se sua [avaliação](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#avaliação) será visível para a [comunidade](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#comunidade) ou apenas para amigos. <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) seleciona se recomendaria ou não o [produto](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo). <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) envia sua [avaliação](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#avaliação). <br/> [Avaliação](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#avaliação) é enviado e se mantém visível na [página do jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#página-do-jogo) para o público selecionado. |
| Restrição 	| 1 - Falta de conexão com a internet  <br/> 2 - [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) não possuir o [jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) que deseja avaliar. |
| Exceção   	| 1 - Queda/Falta de conexão por parte do [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) ou da Steam  |

<br/>

###### Jogar um jogo

| Título | Jogar um jogo |
| -------- | ----------------------------------------------------------------------------- |
| Obejtivo | Jogar um [jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) disponível em sua [biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#biblioteca) |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário <br/> Pré condição 1 - [Jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) disponível na [biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#biblioteca) pessoal do [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) <br/> Pós condição 1 - [Jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) ser jogado. |
| Atores | [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) |
| Recursos | 1 - Conta Steam |
| Episódios |  [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) navega pelas barras do menu até a opção "biblioteca" <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) clica na opção expandida do menu "jogos". <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) seleciona o [jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) em sua [lista de jogos](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#biblioteca). <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) clica em Jogar. |
| Restrições | 1 - [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) sem conta da Steam <br/> 2 - Jogo indisponível|
| Exceções | 1 - [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) sem jogos em sua [biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#biblioteca) <br/> 2 - [Jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) não instalado|

<br/>

###### Realizar pagamento

| Título | Realizar pagamento |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Realizar o pagamento de forma válida, de forma que a compra seja finalizada |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário <br/> Pré condição 1 - Compra na [loja steam](#/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#loja-steam) deve estar sendo realizada <br/> Pós Condição 1 - Pagamento ter sido realizado. |
| Atores   | [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) |
| Recursos | 1 - Acesso à internet <br/> 2 - Conta validada Steam <br/> 3 - Meio de pagamento válido <br/> 4 - Compra não finalizada|
| Episódios | [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) seleciona método de pagamento <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) preenche os dados de pagamento <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) tem o pagamento realizado com sucesso |
| Restrições | 1 - [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) sem conta da Steam <br/> 2 - [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) sem forma de pagamento válida <br/> 3 - Falta de conexão com a internet|
| Exceções | 1 - [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) com o pagamento rejeitado |  

<br/>

###### Responder questionario de analize de hardware

| Título | Responder pesquisa de análise de hardware |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Responder questionario de analize de hardware, de forma que o suas respostas sejam enviadas para a Steam |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário <br/> Pré condição 1 - O [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) não pode ter respondido o questionario anteriormente . <br/> Pós Condição 1 - As respostas do questionario são enviadas. |
| Atores   | [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) |
| Recursos | 1 - Acesso à internet <br/> 2 - Conta validada Steam <br/> |
| Episódios | [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) aceita participar da pesquisa de análise de hardware <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) preenche todas as questões obrigatórias <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) preenche todas as questões optativas que desejar <br /> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) clica em enviar |
| Restrições | 1 - [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) sem conta da Steam <br/> 2 - Falta de conexão com a internet|
| Exceções | 1 - O [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) não responder todos as  questões obrigatórias  |  

<br/>

###### Solicitar reembolso

| Título    	| Solicitar reembolso |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Receber o dinheiro gasto na compra do [aplicativo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) de volta, caso desejado. |
| Contexto | Local - Qualquer local. <br/> Tempo - 14 dias após a compra do [produto](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo). <br/> Pré condição 1 - O [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) deve ter comprado o [produto](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) na [loja steam](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#loja-steam). <br/> Pré condição 2 - Tempo de uso do [aplicativo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) inferior à 2 horas. <br/> Pós-condição 1 - Reembolso de 100% do valor do [produto](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) na [carteira Steam](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#carteira-da-steam). <br/> Pós condição 2 - Remoção do [produto](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) da [biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#biblioteca) do [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário). |
| Atores | [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário). |
| Recursos | 1 - Acesso à internet <br/> 2 - Conta validada Steam  |
| Episódios | O [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) acessa a página de suporte da Steam. <br/> O [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) loga com a sua conta Steam. <br/> O [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) acessa a categoria de reembolso. <br/> O [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) seleciona o [produto](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) a ser reembolsado. <br/> O [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) realiza a solicitação de reembolso. <br/> O [funcionário da Steam](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#funcion%C3%A1rio-da-steam) analisa o pedido. <br/> O [funcionário da Steam](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#funcion%C3%A1rio-da-steam) aprova o reembolso. <br/> O [jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) é removido da [biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#biblioteca) do [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) e o dinheiro é devolvido. |
| Restrição | 1 - O [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) utilizou o produto por mais de 2h. <br/> 2 - Falta de conexão com a internet|
| Exceção | 1 - Reembolso negado. |

<br/>

###### Ter acesso à um jogo pago da Steam

| Título    	| Ter acesso à um jogo pago da Steam |                                                                                                                
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Comprar [jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) na Steam  |
| Contexto  	| Local - Qualquer local <br/> Tempo - A qualquer horário <br/> Pré condição 1 - [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) não possuir o [jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) <br/> Pós condição 1 - [Jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) disponível na [biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#biblioteca) do [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário)|
| Atores    	| [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) |
| Recursos  	| 1 - Acesso à internet <br/> 2 - Acesso à conta steam|
| Episódios 	|   [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) [acessa o site da steam](#acessar-a-steam-pelo-navegador) <br/>  [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) [acessa página do jogo](#acessar-p%C3%A1gina-do-jogo-na-loja-steam) <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) adiciona jogo ao [carrinho](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#carrinho-da-steam) <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) aceita os termos e condições de uso <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) [realiza pagamento](#realizar-pagamento) <br/> O [produto](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) fica disponível na [biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#biblioteca) do [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário)|
| Restrição 	| 1 - [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) já possui o [jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) <br/> 2 - [Jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) estar indisponível para compra <br/> 3 - Falta de conexão com a internet|
| Exceção   	| 1 - Queda/Falta de conexão por parte do [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) e da Steam <br/> 2 - Problemas com a forma de pagamento |

<br/>

###### Ter acesso à um jogo gratuito da Steam

| Título    	| Ter acesso à um [jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) gratuito da Steam |                                                                                                                
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Jogar [jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) gratuito na Steam  |
| Contexto  	| Local - Qualquer local <br/> Tempo - A qualquer horário <br/> <br/> Pós condição 1 - [Jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) disponível na [biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#biblioteca) do [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário)|
| Atores    	| [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) |
| Recursos  	| 1 - Acesso à internet <br/> 2 - Acesso à conta steam|
| Episódios 	|   [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) [acessa o site da steam](#acessar-a-steam-pelo-navegador) <br/>  [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) [acessa página do jogo](#acessar-p%C3%A1gina-do-jogo-na-loja-steam) <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) seleciona opção para jogar <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) [joga o jogo](#jogar-um-jogo)|
| Restrição 	| 1 - [Jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) estar indisponível para uso |
| Exceção   	|-|

<br/>

###### Compartilhar acesso dos produtos Steam

| Título    	| Compartilhar acesso dos produtos Steam |                                                                                                                
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Compartilhar acesso da [biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#biblioteca) Steam  |
| Contexto  	| Local - Qualquer local <br/> Tempo - A qualquer horário <br/> <br/> Pós condição 1 - [Jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) disponível na [biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#biblioteca) de outro [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário)|
| Atores    	| [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) compartilhador e [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) beneficiado |
| Recursos  	| 1 - Acesso à internet <br/> 2 - Acesso à conta steam <br/> 3 - Dados públicos da conta do [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) beneficiado|
| Episódios 	|   [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) compartilhador [acessa o site da steam](#acessar-a-steam-pelo-navegador) <br/>  [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) compartilhador acessa opção de compatilhamento de [biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#biblioteca)<br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) compatilhador insere os dados públicos do [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) beneficiado <br/> [Biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#biblioteca) do [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) compatilhador é extendida para o [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#usuário) beneficiado|
| Restrição 	| 1 - Conta indisponível para compatilhamento |
| Exceção   	|-|

<br/>


## Cenários de desenvolvedor:
Aqui estão listados e descritos os cenários que o Ator [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#desenvolvedor) pode realizar.

###### Submeter jogo à Steam

| Título    	| Submeter jogo à Steam |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Submeter [jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) para que seja vendido na Steam |
| Contexto  	| Local - Qualquer local <br/> Tempo - A qualquer horário <br/> Pré condição - Possuir direitos de um [jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) que nao foi submetido à Steam |
| Atores    	| [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#desenvolvedor) |
| Recursos  	| 1 - Acesso à internet <br/> 2 - Possuir o jogo que sera submetido |
| Episódios 	| [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#desenvolvedor) [acessa o site da Steam](#acessar-a-steam-pelo-navegador) <br/> [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#desenvolvedor) acessa o [steamworks](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#steamworks) <br/> [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#desenvolvedor) clica no botão para cadastrar-se como [desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#desenvolvedor) ou distribuidora de jogos <br/> [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#desenvolvedor) preenche formulário com dados da empresa que desenvolveu o [jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) <br/> [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#desenvolvedor) assina o contrato de confidencialidade e o acordo de distribuição do Steam <br/> [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#desenvolvedor) paga a taxa de submissão <br/> [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#desenvolvedor) preenche dados de pagamento e tributários <br/> [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#desenvolvedor) cria a [página do jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#página-do-jogo) |
| Restrição 	| 1 - Não possuir os direito do jogo à ser submetido <br/> 2 - Falta de conexão com a internet|
| Exceção   	| 1 - Queda/Falta de conexão por parte do [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) e da Steam <br/> 2 - [Jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) não estar de acordo com os Regulamentos e diretrizes da Steam |

<br/>

###### Responder avaliação de produto

| Título    	| Responder avaliação de um cliente em relação a um produto |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Responder [avaliação](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#avalia%C3%A7%C3%A3o) para esclarecer questionamentos feitos |
| Contexto  	| Local - Qualquer local <br/> Tempo - A qualquer horário <br/> Pré condição - Ser o [desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#desenvolvedor) do [produto](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#aplicativo) avaliado <br/> Pós condição - [Avaliação](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#avalia%C3%A7%C3%A3o) ter sido respondida|
| Atores    	| [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#desenvolvedor) |
| Recursos  	| 1 - Acesso à internet |
| Episódios 	| [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#desenvolvedor) [acessa o site da Steam](#acessar-a-steam-pelo-navegador) <br/> [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#desenvolvedor) acessa a [avaliação do produto](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#avalia%C3%A7%C3%A3o) <br/> [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#desenvolvedor) seleciona opção para responder a [avaliação](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#avalia%C3%A7%C3%A3o) <br/> [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#desenvolvedor) envia a resposta da [avaliação](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#avalia%C3%A7%C3%A3o) |
| Restrição 	| 1 - Falta de conexão com a internet|
| Exceção   	| 1 - Queda/Falta de conexão por parte do [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) ou da Steam |

<br/>
