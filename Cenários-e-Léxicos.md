# Cenários
Inicialmente, para nosso projeto, foram levantados 10 cenários que consideramos como necessários para melhor visualizar o fluxo do sistema. São eles:



## Cenários de usuário:


| Título | Cadastrar-se na Steam |
| -------- | ----------------------------------------------------------------------------- | 
| Objetivo  | Criar uma conta na Steam |
| Contexto |  Local - Qualquer local <br/> Tempo - A qualquer horário <br/> Pré condição - Computador/Celular/Tablet | 
| Atores | Usuário |
| Recursos | Acesso à internet | 
| Episódios | <p align="justify"> Usuário se conecta a internet <br/> Usuário acessa o site da Steam <br/> Usuário clica em "iniciar sessão" no canto superior direito da tela <br/> Usuário clica em "Cadastrar-se" <br/> Usuário preenche os campos de maneira correta <br/> Usuário aceita os termos de contrato <br/> Usuário clica em "Criar Conta" <br/>Usuário confirma o cadastro <br/> Usuário confirma o email em seu email pessoal.</p> |
| Restrições | Conexão à internet |
| Exceção | Queda/Falta de conexão com a internet, preenchimento inválido dos campos |  
<br/>


| Título    	| Ter acesso à biblioteca de jogos da Steam |                                                                                                           
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Criar conta na Steam |
| Contexto  	| Local - Qualquer local <br/> Tempo - A qualquer horário <br/> Pré condição - Computador/Celular/Tablet com Internet |
| Atores    	| Usuário |
| Recursos  	| Acesso à internet |
| Episódios 	| Usuário liga o computador <br/> Usuário almeja ter acesso à biblioteca de jogos da steam <br/> Usuário acessa o site da Steam <br/> Usuário clica em criar conta <br/> Usuário preenche os dados necessários e enviar seu formulário <br/> Usuário recebe um e-mail de confirmação 	|
| Restrição 	| Conexão à internet Usuário ter e-mail Site da Steam estar online |
| Exceção   	| Queda/Falta de conexão por parte do Usuário e da Steam <br/> E-mail já registrado  |
<br/> 


| Título    	| Ter acesso à um jogo pago da Steam |                                                                                                                  
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Comprar jogo na Steam  |
| Contexto  	| Local - Qualquer local <br/> Tempo - A qualquer horário <br/> Pré condição - Computador/Celular/Tablet com Internet e Conta na Steam |
| Atores    	| Usuário |
| Recursos  	| Acesso à internet |
| Episódios 	| Usuário liga o computador <br/> Usuário almeja ter acesso à um jogo pago da Steam <br/> Usuário acessa o site/cliente da Steam <br/> Usuário acessa a loja da Steam <br/> Usuário pesquisa o jogo almejado <br/> Usuário seleciona o jogo almejado <br/> Usuário seleciona a opção de compra (Carrinho+) <br/> Usuário verifica os itens no carrinho e procede para a compra ou retorna à loja <br/> Usuário seleciona que quer comprar para si mesmo <br/> Usuário seleciona a forma de pagamento <br/> Usuário efetua a compra 	|
| Restrição 	| Conexão à internet <br/> Usuário ter Conta na Steam <br/> Site da Steam estar online <br/> Jogo estar disponível para compra <br/> |
| Exceção   	| Queda/Falta de conexão por parte do Usuário e da Steam Jogo já comprado  Instabilidade na forma de pagamento escolhida |
<br/>

| Título | Jogar um jogo | 
| -------- | ----------------------------------------------------------------------------- |
| Obejtivo | Jogar um jogo disponível em sua biblioteca | 
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário <br/> Pré condição - Computador e Conta na Steam | 
| Atores | Usuário | 
| Recursos | Acesso à conta Steam | 
| Episódios | Usuário liga o computador <br/> Usuário inicia o aplicativo da Steam <br/> Usuário entra com uma conta criada previamente no aplicativo <br/> Usuário navega pelas barras do menu até a opção "Biblioteca" <br/> Usuário clica na opção expandida do menu "Jogos" <br/> Usuário seleciona o jogo em sua lista de jogos <br/> Usuário clica em Jogar | 
| Restrições | Usuário sem conta da Steam | 
| Exceções | Usuário sem jogos em sua biblioteca | 


| Título    	| Avaliar um jogo na Steam |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Dar sua avaliação para o jogo|
| Contexto  	| Local - Qualquer local <br/> Tempo - A qualquer horário <br/> Pré condição - Computador/Celular/Tablet com Internet e possuir o jogo que deseja avaliar |
| Atores    	| Usuário |
| Recursos  	| Acesso à internet |
| Episódios 	| Usuário acessa a Steam <br/> Usuário busca e acessa página do jogo que deseja avaliar <br/> Usuário rola a página até a área de avaliação <br/> Usuário escreve o porque recomendaria ou não o jogo <br/> Usuário seleciona se seu review será visível para todo público ou apenas para amigos <br/> Usuário seleciona se recomendaria ou não <br/> Usuário envia seu review <br/> Review é enviado e se mantém visível na página do jogo para o público selecionado |
| Restrição 	| Conexão à internet Usuário ter e-mail Site da Steam estar online |
| Exceção   	| Queda/Falta de conexão por parte do Usuário e da Steam  |
<br/>


| Título    	| Adicionar um jogo da Steam à Lista de Desejos |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Adicionar um jogo à lista de desejos |
| Contexto  	| Local - Qualquer local <br/> Tempo - A qualquer horário <br/> Pré condição - Computador/Celular/Tablet com Internet, não possuir o jogo que deseja adicionar e ele não estar já na lista de desejos do usuário |
| Atores    	| Usuário |
| Recursos  	| Acesso à internet |
| Episódios 	| Usuário acessa a Steam <br/> Usuário busca e acessa página do jogo que deseja ter <br/> Usuário clica no botão para adicionar à lista de desejos <br/> Jogo é adicionado a sua lista de desejos |
| Restrição 	| Conexão à internet Usuário ter e-mail Site da Steam estar online |
| Exceção   	| Queda/Falta de conexão por parte do Usuário e da Steam | 
<br/>


## Cenários de desenvolvedor:

| Título    	| Submeter jogo à Steam |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Submeter jogo para que seja vendido na Steam |
| Contexto  	| Local - Qualquer local <br/> Tempo - A qualquer horário <br/> Pré condição - Computador/Celular/Tablet com Internet, possuir direitos de um jogo que nao foi submetido à Steam |
| Atores    	| Desenvolvedor |
| Recursos  	| Acesso à internet, jogo que sera submetido |
| Episódios 	| Desenvolvedor acessa a Steam <br/> Desenvolvedor acessa o Steamworks <br/> Desenvolvedor clica no botão para cadastrar-se como Desenvolvedor ou distribuidora de jogos <br/> Desenvolvedor preenche formulário com dados da empresa que desenvolveu o jogo <br/> Desenvolvedor assina o contrato de confidencialidade e o acordo de distribuição do Steam <br/> Desenvolvedor paga a taxa de submissão <br/> Desenvolvedor preenche dados de pagamento e tributários <br/> Desenvolvedor cria a página do jogo  |
| Restrição 	| Conexão à internet |
| Exceção   	| Queda/Falta de conexão por parte do Desenvolvedor e da Steam, jogo não estar de acordo com os Regulamentos e diretrizes da Steam | 
<br/>




