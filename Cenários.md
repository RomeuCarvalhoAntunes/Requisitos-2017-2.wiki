# Cenários
Inicialmente, para o projeto steam, foram levantados 10 cenários que consideramos como necessários para melhor visualizar o fluxo do sistema. São eles:



## Cenários Geral.
Aqui estão listados e descritos os cenários que não necessitam de especificação de Ator.

| Título    	| Acessar a Steam pelo navegador|
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Acessar a plataforma ou o site Steam de forma eficiente |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pós condição 1 - Acesso com sucesso |
| Atores | Visitante, [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) ou [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) |
| Recursos | 1 - Acesso à Internet |
| Episódios | [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) inicia seu aparelho <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) o navegador <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) digita o endereço eletrônico da Steam <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) acessa com sucesso o site da Steam |
| Restrição | 1 - Conexão à internet |
| Exceção | 1 - Queda/Falta de conexão tanto pela steam ou pelo [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) <br/> 2 - Endereço eletrônico inválido |

<br/>
<br/>
<br/>

## Cenários de Visitante
Aqui estão listados e descritos os cenários que o Ator Visitante pode realizar.

| Título    	| Cadastrar-se na plataforma Steam |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Realizar cadastro de forma efetiva na plataforma Steam |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pós condição 1 - Cadastro efetuado com sucesso na plataforma |
| Atores | Visitante |
| Recursos | 1 - Acesso à internet <br/> 2 - Email válido |
| Episódios | Visitante acessa o site da Steam <br/> Visitante clica no botão "Iniciar sessão" <br/> Visitante clica no botão "Cadastrar-se" <br/> Visitante preenche os dados necessários <br/> Visitante recebe um email de confirmação  |
| Restrição | 1 - Conexão à internet  <br/> 2 - Visitante sem email  |
| Exceção | 1 - Queda/Falta de conexão por parte do [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) e da Steam <br/> 2 - Email já registrado |

<br/>
<br/>
<br/>

## Cenários de usuário
Aqui estão listados e descritos os cenários que o Ator [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) pode realizar.


| Título    	| Adicionar um jogo da Steam à Lista de Desejos |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Adicionar um jogo ou [aplicativo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) à [lista de desejos](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) da plataforma Steam. |
| Contexto  	| Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré condição 1 - Não possuir o jogo/[aplicativo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) que deseja. <br/> Pré condição 3 - jogo/[aplicativo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) não adicionado à [lista de desejos](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos). <br/> Pós condição - jogo/[aplicativo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) adicionado à [lista de desejos](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) |
| Atores    	| [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) |
| Recursos  	| 1 - Acesso à internet. <br/> 2 - Conta validada na Steam. |
| Episódios 	| [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) acessa a Steam. <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) busca e acessa [página do jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos)/[aplicativo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) que deseja adquirir. <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) clica no botão "Adicionar à [lista de desejos](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos)". <br/> Jogo/[aplicativo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) é adicionado a sua [lista de desejos](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos). |
| Restrição 	| 1 - [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) não logado <br/> 2 - [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) sem conta validada. <br/> 3 - Conexão à internet |
| Exceção   	| 1 - Queda/Falta de conexão por parte do [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) ou da Steam. |

<br/>

| Título    	| Ativação de produto por chave |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Adicionar um jogo/[aplicativo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) comprado fora da [loja steam](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) à [biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) de jogos. |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário <br/> . <br/> Pré condição 1 - Não possuir o jogo na [biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos). <br/> Pós-condição 1 - jogo adicionado à [biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) do [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos)  |
| Atores | [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) |
| Recursos | 1 - Acesso à internet. <br/> 2 - Conta validada Steam.|
| Episódios | [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) acessa a Steam. <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) clica na opção "[biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos)". <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) clica na opção "Ativar um código de produto". <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) aceita os termos de compromisso. <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) insere a [chave do produto](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos). <br/> Produto é adicionado à [biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos).|
| Restrição | 1 - Conexão à internet  <br/> 2 - [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) sem [chave](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos)  |
| Exceção | 1 - Queda/Falta de conexão por parte do [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) e da Steam <br/> 2 - [Chave](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) inválida |

<br/>

| Título    	| Avaliar produto |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Realizar uma [avaliação](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) a respeito de um produto adquirido.|
| Contexto  	|Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré condição 2 - Possuir o jogo/[aplicativo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) que deseja avaliar <br/> Pós condição - [avaliação](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) publicada. |
| Atores    	| [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) |
| Recursos  	| 1 - Acesso à internet.  <br/> 2 - Conta validada Steam. |
| Episódios 	| [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) acessa a Steam. <br/>  [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) busca e acessa página/[aplicativo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) do jogo que deseja avaliar. <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) rola a página até a área de [avaliação](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos). <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) escreve a [avaliação](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) sobre o produto. <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) seleciona se sua [avaliação](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) será visível para todo público ou apenas para amigos. <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) seleciona se recomendaria ou não o produto. <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) envia sua [avaliação](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos). <br/> [Avaliação](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) é enviado e se mantém visível na [página do jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) para o público selecionado. |
| Restrição 	| 1 - Conexão à internet  <br/> 2 - [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) não possuir o jogo que deseja avaliar. |
| Exceção   	| 1 - Queda/Falta de conexão por parte do [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) ou da Steam  |

<br/>

| Título | Jogar um jogo |
| -------- | ----------------------------------------------------------------------------- |
| Obejtivo | Jogar um jogo disponível em sua [biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário <br/> Pré condição 1 - Jogo disponível na [biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) pessoal do [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) <br/> Pós condição 1 - Jogo ser jogado. |
| Atores | [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) |
| Recursos | 1 - Acesso à internet <br/> 2 - Conta validade Steam |
| Episódios | [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) liga o computador. <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) inicia o [aplicativo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) da Steam. <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) entra com a conta criada previamente no [aplicativo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos). <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) navega pelas barras do menu até a opção "[biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos)". <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) clica na opção expandida do menu "jogos". <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) seleciona o jogo em sua lista de jogos. <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) clica em Jogar. |
| Restrições | 1 - [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) sem conta da Steam |
| Exceções | 1 - [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) sem jogos em sua [biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) |

<br/>

| Título    	| Solicitar reembolso |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Receber o dinheiro gasto na compra do [aplicativo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) de volta, caso desejado. |
| Contexto | Local - Qualquer local. <br/> Tempo - 14 dias após a compra do produto. <br/> Pré condição 1 - O [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) deve ter comprado o produto na [loja steam](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos). <br/> Pré condição 2 - Tempo de uso do [aplicativo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) inferior à 2 horas. <br/> Pós-condição 1 - Reembolso de 100% do valor do produto na [carteira Steam](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos). <br/> Pós condição 2 - Remoção do produto da [biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) do [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos). |
| Atores | [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos). |
| Recursos | 1 - Acesso à internet <br/> 2 - Conta validade Steam  |
| Episódios | O [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) acessa a página de suporte da Steam. <br/> O [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) loga com a sua conta Steam. <br/> O [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) acessa a categoria de reembolso. <br/> O [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) seleciona o produto a ser reembolsado. <br/> O [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) realiza a solicitação de reembolso. <br/> O funcionário da Steam analisa o pedido. <br/> O funcionário da Steam aprova o reembolso. <br/> O jogo é removido da [biblioteca](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) do [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) e o dinheiro é devolvido. |
| Restrição | 1 - O [usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) utilizou o produto por mais de 2h. |
| Exceção | 1 - Reembolso negado. |

<br/>

| Título    	| Ter acesso à um jogo pago da Steam |                                                                                                                
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Comprar jogo na Steam  |
| Contexto  	| Local - Qualquer local <br/> Tempo - A qualquer horário <br/> Pré condição 1 - [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) não possuir o jogo |
| Atores    	| [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) |
| Recursos  	| 1 - Acesso à internet <br/> 2 - Forma de pagamento válida |
| Episódios 	| [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) liga o computador <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) almeja ter acesso à um jogo pago da Steam <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) acessa o site/cliente da Steam <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) acessa a [loja da Steam](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) pesquisa o jogo almejado <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) seleciona o jogo almejado <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) seleciona a opção de compra, adicionar ao [carrinho](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos). <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) verifica os itens no [carrinho](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) e procede para a compra ou retorna à [loja](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) seleciona que quer comprar para si mesmo <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) seleciona a forma de pagamento <br/> [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) efetua a compra|
| Restrição 	| 1 - [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) já possui o jogo <br/> 2 - Jogo estar disponível para compra <br/> |
| Exceção   	| 1 - Queda/Falta de conexão por parte do [Usuário](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) e da Steam <br/> 2 - Instabilidade na forma de pagamento escolhida |

<br/>

## Cenários de desenvolvedor:
Aqui estão listados e descritos os cenários que o Ator [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) pode realizar.

| Título    	| Submeter jogo à Steam |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Submeter jogo para que seja vendido na Steam |
| Contexto  	| Local - Qualquer local <br/> Tempo - A qualquer horário <br/> Pré condição - Possuir direitos de um jogo que nao foi submetido à Steam |
| Atores    	| [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) |
| Recursos  	| 1 - Acesso à internet <br/> 2 - Possuir o jogo que sera submetido |
| Episódios 	| [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) acessa a Steam <br/> [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) acessa o [steamworks](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) <br/> [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) clica no botão para cadastrar-se como [desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) ou distribuidora de jogos <br/> [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) preenche formulário com dados da empresa que desenvolveu o jogo <br/> [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) assina o contrato de confidencialidade e o acordo de distribuição do Steam <br/> [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) paga a taxa de submissão <br/> [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) preenche dados de pagamento e tributários <br/> [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) cria a [página do jogo](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) |
| Restrição 	| 1 - Não possuir os direito do jogo à ser submetido |
| Exceção   	| 1 - Queda/Falta de conexão por parte do [Desenvolvedor](/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Léxico#léxicos) e da Steam <br/> 2 - Jogo não estar de acordo com os Regulamentos e diretrizes da Steam |

<br/>
