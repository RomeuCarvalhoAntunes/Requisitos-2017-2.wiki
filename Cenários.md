# Cenários
Inicialmente, para o projeto steam, foram levantados 10 cenários que consideramos como necessários para melhor visualizar o fluxo do sistema. São eles:



## Cenários Geral.
Aqui estão listados e descritos os cenários que não necessitam de especificação de Ator.

| Título    	| Acessar a Steam pelo navegador|
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Acessar a plataforma ou o site Steam de forma eficiente |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pós condição 1 - Acesso com sucesso |
| Atores | Visitante, Usuário ou Desenvolvedor |
| Recursos | 1 - Acesso à Internet |
| Episódios | Usuário inicia seu aparelho <br/> Usuário o navegador <br/> Usuário digita o endereço eletrônico da Steam <br/> Usuário acessa com sucesso o site da Steam |
| Restrição | 1 - Conexão à internet |
| Exceção | 1 - Queda/Falta de conexão tanto pela steam ou pelo usuário <br/> 2 - Endereço eletrônico inválido |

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
| Exceção | 1 - Queda/Falta de conexão por parte do Usuário e da Steam <br/> 2 - Email já registrado |

<br/>
<br/>
<br/>

## Cenários de usuário
Aqui estão listados e descritos os cenários que o Ator Usuário pode realizar.


| Título    	| Adicionar um jogo da Steam à Lista de Desejos |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Adicionar um jogo ou aplicativo à lista de desejos da plataforma Steam. |
| Contexto  	| Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré condição 1 - Não possuir o jogo/aplicativo que deseja. <br/> Pré condição 3 - jogo/aplicativo não adicionado à lista de desejos. <br/> Pós condição - jogo/aplicativo adicionado à lista de desejos |
| Atores    	| Usuário |
| Recursos  	| 1 - Acesso à internet. <br/> 2 - Conta validada na Steam. |
| Episódios 	| Usuário acessa a Steam. <br/> Usuário busca e acessa página do jogo/aplicativo que deseja adquirir. <br/> Usuário clica no botão "Adicionar à lista de desejos". <br/> Jogo/Aplicativo é adicionado a sua lista de desejos. |
| Restrição 	| 1 - Usuário não logado <br/> 2 - Usuário sem conta validada. <br/> 3 - Conexão à internet |
| Exceção   	| 1 - Queda/Falta de conexão por parte do usuário ou da Steam. |

<br/>

| Título    	| Ativação de produto por chave |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Adicionar um jogo/aplicativo comprado fora da loja steam à biblioteca de jogos. |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário <br/> . <br/> Pré condição 1 - Não possuir o jogo na biblioteca. <br/> Pós-condição 1 - jogo adicionado à biblioteca do usuário  |
| Atores | Usuário |
| Recursos | 1 - Acesso à internet. <br/> 2 - Conta validada Steam.|
| Episódios | Usuário acessa a Steam. <br/> Usuário clica na opção "biblioteca". <br/> Usuário clica na opção "Ativar um código de produto". <br/> Usuário aceita os termos de compromisso. <br/> Usuário insere a chave do produto. <br/> Produto é adicionado à biblioteca.|
| Restrição | 1 - Conexão à internet  <br/> 2 - Usuário sem chave  |
| Exceção | 1 - Queda/Falta de conexão por parte do Usuário e da Steam <br/> 2 - Chave inválida |

<br/>

| Título    	| Avaliar produto |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Realizar uma avaliação a respeito de um produto adquirido.|
| Contexto  	|Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré condição 2 - Possuir o jogo/aplicativo que deseja avaliar <br/> Pós condição - avaliação publicada. |
| Atores    	| Usuário |
| Recursos  	| 1 - Acesso à internet.  <br/> 2 - Conta validada Steam. |
| Episódios 	| Usuário acessa a Steam. <br/>  Usuário busca e acessa página/aplicativo do jogo que deseja avaliar. <br/> Usuário rola a página até a área de avaliação. <br/> Usuário escreve a avaliação sobre o produto. <br/> Usuário seleciona se sua avaliação será visível para todo público ou apenas para amigos. <br/> 
Usuário seleciona se recomendaria ou não o produto. <br/> Usuário envia sua avaliação. <br/> Avaliação é enviado e se mantém visível na página do jogo para o público selecionado. |
| Restrição 	| 1 - Conexão à internet  <br/> 2 - Usuário não possuir o jogo que deseja avaliar. |
| Exceção   	| 1 - Queda/Falta de conexão por parte do Usuário ou da Steam  |

<br/>

| Título | Jogar um jogo |
| -------- | ----------------------------------------------------------------------------- |
| Obejtivo | Jogar um jogo disponível em sua biblioteca |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário <br/> Pré condição 1 - Jogo disponível na biblioteca pessoal do usuário <br/> Pós condição 1 - Jogo ser jogado. |
| Atores | Usuário |
| Recursos | 1 - Acesso à internet <br/> 2 - Conta validade Steam | 
| Episódios | Usuário liga o computador. <br/> Usuário inicia o aplicativo da Steam. <br/> Usuário entra com a conta criada previamente no aplicativo. <br/> Usuário navega pelas barras do menu até a opção "biblioteca". <br/> Usuário clica na opção expandida do menu "jogos". <br/> Usuário seleciona o jogo em sua lista de jogos. <br/> Usuário clica em Jogar. |
| Restrições | 1 - Usuário sem conta da Steam |
| Exceções | 1 - Usuário sem jogos em sua biblioteca |

<br/>

| Título    	| Solicitar reembolso |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Receber o dinheiro gasto na compra do aplicativo de volta, caso desejado. |
| Contexto | Local - Qualquer local. <br/> Tempo - 14 dias após a compra do produto. <br/> Pré condição 1 - O usuário deve ter comprado o produto na loja steam. <br/> Pré condição 2 - Tempo de uso do aplicativo inferior à 2 horas. <br/> Pós-condição 1 - Reembolso de 100% do valor do produto na carteira Steam. <br/> Pós condição 2 - Remoção do produto da biblioteca do usuário. |
| Atores | Usuário. |
| Recursos | 1 - Acesso à internet <br/> 2 - Conta validade Steam  |
| Episódios | O usuário acessa a página de suporte da Steam. <br/> O usuário loga com a sua conta Steam. <br/> O usuário acessa a categoria de reembolso. <br/> O usuário seleciona o produto a ser reembolsado. <br/> O usuário realiza a solicitação de reembolso. <br/> O funcionário da Steam analisa o pedido. <br/> O funcionário da Steam aprova o reembolso. <br/> O jogo é removido da biblioteca do usuário e o dinheiro é devolvido. |
| Restrição | 1 - O usuário utilizou o produto por mais de 2h. |
| Exceção | 1 - Reembolso negado. |

<br/>

| Título    	| Ter acesso à um jogo pago da Steam |                                                                                                                
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Comprar jogo na Steam  |
| Contexto  	| Local - Qualquer local <br/> Tempo - A qualquer horário <br/> Pré condição 1 - Usuário não possuir o jogo |
| Atores    	| Usuário |
| Recursos  	| 1 - Acesso à internet <br/> 2 - Forma de pagamento válida |
| Episódios 	| Usuário liga o computador <br/> Usuário almeja ter acesso à um jogo pago da Steam <br/> Usuário acessa o site/cliente da Steam <br/> Usuário acessa a loja da Steam <br/> Usuário pesquisa o jogo almejado <br/> Usuário seleciona o jogo almejado <br/> Usuário seleciona a opção de compra, adicionar ao carrinho. <br/> Usuário verifica os itens no carrinho e procede para a compra ou retorna à loja <br/> Usuário seleciona que quer comprar para si mesmo <br/> Usuário seleciona a forma de pagamento <br/> Usuário efetua a compra|
| Restrição 	| 1 - Usuário já possui o jogo <br/> 2 - Jogo estar disponível para compra <br/> |
| Exceção   	| 1 - Queda/Falta de conexão por parte do Usuário e da Steam <br/> 2 - Instabilidade na forma de pagamento escolhida |

<br/>

## Cenários de desenvolvedor:
Aqui estão listados e descritos os cenários que o Ator Desenvolvedor pode realizar.

| Título    	| Submeter jogo à Steam |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Submeter jogo para que seja vendido na Steam |
| Contexto  	| Local - Qualquer local <br/> Tempo - A qualquer horário <br/> Pré condição - Possuir direitos de um jogo que nao foi submetido à Steam |
| Atores    	| Desenvolvedor |
| Recursos  	| 1 - Acesso à internet <br/> 2 - Possuir o jogo que sera submetido |
| Episódios 	| Desenvolvedor acessa a Steam <br/> Desenvolvedor acessa o steamworks <br/> Desenvolvedor clica no botão para cadastrar-se como desenvolvedor ou distribuidora de jogos <br/> Desenvolvedor preenche formulário com dados da empresa que desenvolveu o jogo <br/> Desenvolvedor assina o contrato de confidencialidade e o acordo de distribuição do Steam <br/> Desenvolvedor paga a taxa de submissão <br/> Desenvolvedor preenche dados de pagamento e tributários <br/> Desenvolvedor cria a página do jogo |
| Restrição 	| 1 - Não possuir os direito do jogo à ser submetido |
| Exceção   	| 1 - Queda/Falta de conexão por parte do Desenvolvedor e da Steam <br/> 2 - Jogo não estar de acordo com os Regulamentos e diretrizes da Steam |

<br/>
