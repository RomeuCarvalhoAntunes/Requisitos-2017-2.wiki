### Histórico de Revisões

| Data       | Versão | Descrição            | Autor             |
|:----------:|:------:|:--------------------:|:-----------------:|
| 19/09/2017 | 0.0    | Criação do documento | Vitor Falcão      |
| 19/09/2017 | 1.0    | UC04, UC05, UC08     | Lucas Henrique    |
| 19/09/2017 | 1.1    | UC11, UC09           | Arthur Assis      |
| 20/09/2017 | 1.2    | UC06, UC07, UC10     | Romeu Antunes     |
| 20/09/2017 | 1.3    | Histórico de revisões | Romeu Antunes     |
| 20/09/2017 | 1.4    | Índice               | Romeu Antunes     |
| 20/09/2017 | 1.5    | UC12, UC13           | Arthur Assis      |
| 29/10/2017 | 1.6    | UC17, revisões       | Lucas Henrique    |
| 29/10/2017 | 1.7    | Trocando termo Usuário -> Jogador   | Lucas Henrique    |
| 03/11/2017 | 1.8    | Revisão da formatação   | Lucas Henrique e Romeu Antunes    |
| 10/11/2017 | 1.9    | Adicionando fluxo alternativo de jogar jogo: Jogar offline | Victor Moura |
| 12/11/2017 | 2.0    | Adicionando regras de negócio | Lucas Henrique |
| 12/11/2017 | 2.1    | Adicionando UC19 | Romeu Antunes |
| 13/11/2017 | 2.2    | Adicionando UC20 | Arthur Assis | 

---
# Índice

- [UC01 - Avaliar um jogo da Steam](#uc01---avaliar-um-jogo-da-steam)
- [UC02 - Visualizar Loja](#uc02---visualizar-loja)
- [UC03 - Jogar jogo](#uc03---jogar-jogo)
- [UC04 - Adicionar amigos](#uc04---adicionar-amigos)
- [UC05 - Convidar amigo para jogar](#uc05---convidar-amigo-para-jogar)
- [UC06 - Adicionar à lista de desejos.](#uc06---adicionar-à-lista-de-desejos)
- [UC07 - Comprar jogo](#uc07---comprar-jogo)
- [UC08 - Comprar jogo como presente](#uc08---comprar-jogo-como-presente)
- [UC09 - Instalar Jogo](#uc09---instalar-jogo)
- [UC10 - Desinstalar Jogo](#uc10---desinstalar-jogo)
- [UC11 - Reembolsar jogo](#uc11---reembolsar-jogo)
- [UC12 - Submeter jogo](#uc12---submeter-jogo)
- [UC13 - Cadastrar Steamworks](#uc13---cadastrar-steamworks)
- [UC14 - Ativar jogo por chave externa](#uc14-ativar-jogo-por-chave-externa)
- [UC15 - Realizar pagamento](#uc15-realizar-pagamento)
- [UC16 - Responder avaliação](#uc16-responder-avaliação)
- [UC17 - Criar conta](#uc17-criar-conta)
- [UC18 - Compartilhar jogo](#uc18-compartilhar-jogo)
- [UC19 - Autenticar operação](#uc19-autenticar-operação)
- [UC20 Responder pesquisa de análise de hardware](Especificações-de-Caso-de-Uso#uc20-responder-pesquisa-de-an%C3%A1lise-de-hardware)

<br />
<br />

## UC01 - Avaliar um jogo da Steam

[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Permite que o jogador faça sua avaliação quanto a um jogo comprado.

**Ator:** Jogador

**Pré-condições:**

* Jogador com _login_ efetuado
* Conexão estável com a internet
* Jogador deve possuir o jogo que deseja avaliar

**Pós-condições:**

* Avaliação do jogador enviada para a página de jogo e/ou desenvolvedores

**Fluxo principal:**

    1. O jogador acessa página do jogo que deseja avaliar
    2. É selecionado um botão para efetuar avaliação
    3. O jogador escolhe entre as opções: gostei ou não gostei
    4. Ele opcionalmente escreve uma mensagem explicando seu ponto de vista
    5. Seleciona a opção "tornar avaliação pública para todos" ou não
    6. Envia a avaliação [FA01]

<br />

**Fluxo Alternativo FA01:** Avaliação cancelada

    1. Não é feito o envio da avaliação
    2. O jogador redirecionado para a página do jogo

<br />
<br />

## UC02 - Visualizar Loja

[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Permite que o visitante visualize a loja Steam.

**Ator:** Visitante

**Pré-condições:**

* Conexão estável com a internet

**Pós-condições:**

* Visualização das páginas da loja Steam

**Fluxo principal:**

    1. Visitante acessa a opção "Loja"
    2. Visitante é redirecionado para a loja

<br />
<br />

## UC03 - Jogar jogo

[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Permite que o jogador inicialize e jogue um jogo desejado.

**Ator:** Jogador

**Pré-condições:**

* Jogador possuir o jogo desejado

**Pós-condições:**

* Jogador ter o jogo inicializado

**Fluxo principal:**

    1. Jogador seleciona a opção "Biblioteca"
    2. Jogador é redirecionado para a Biblioteca
    3. Jogador seleciona o jogo que deseja jogar
    4. Jogador clica no botão Jogar [FA01]
    6. Abre-se uma janela com informações da execução
    5. Jogo é inicializado [FE01] [FA02]

<br />

**Fluxo Alternativo FA01:** Jogo não está instalado

    1. Inicia-se o caso de uso instalar jogo [UC09]
    2. Retoma-se o fluxo principal na etapa 4

<br />

**Fluxo Alternativo FA02:** Jogar jogo offline

    1. Inicia-se o caso de uso jogar jogo
    2. O jogo é executado com restrições por conta da falta de conexão à internet

<br />

**Fluxo de Exceção FE01:** Jogo não pode ser executado

    1. A janela com informações de execução é encerrada
    2. O motivo da não execução é apresentada em forma de alerta ao jogador
    3. O caso de uso é encerrado

<br />

Referências:
- [UC09 - Instalar Jogo](#uc09---instalar-jogo)

<br />


## UC04 - Adicionar amigos

[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Permite que o jogador inclua um jogador à sua lista de amigos.

**Ator:** Jogador

**Pré-condições:**

* Jogador com _login_ efetuado
* Conexão estável com a internet

**Pós-condições:**

* Jogador envia pedido de amizade ao seu amigo.

**Fluxo principal:**

    1. Jogador seleciona opção "Adicionar à lista de amigos".
    2. Jogador busca pelo jogador a ser adicionado [FE01].
    3. Jogador seleciona o botão Adicionar como amigo.
    4. O amigo (jogador) recebe a notificação de convite de amizade.

<br />

**Fluxo de Exceção FE01:** Jogador não encontrado

    1. Não é exibido nenhum resultado na tela
    2. Retoma-se o fluxo principal na etapa 2

**Regras de negócio:**

| Id      | Descrição | Campo      | Passo do fluxo associado |
|:----------:|:------:|:--------------------:|:------------------------:|
| RN01 | O usuário deve entrar com um nome válido para adicionar o seu amigo | nome de usuário (String)| FE01 |

<br />
<br />

## UC05 - Convidar amigo para jogar

[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Permite que o jogador convide seus amigos para jogar com ele.

**Ator:** Jogador

**Pré-condições:**

* Jogador com _login_ efetuado
* Conexão estável com a internet
* Jogador deve possuir o jogo que deseja jogar com seu amigo.
* O jogo deve estar em execução.

**Pós-condições:**

* Amigo do jogador ter um convite recebido.

**Fluxo principal:**

    1. Jogador seleciona a opção "Convidar para jogar".
    2. Um convite é enviado ao amigo selecionado.

<br />
<br />


## UC06 - Adicionar à lista de desejos.

[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Permite que o jogador adicione um produto da loja à lista de desejos.

**Ator:** Jogador

**Pré-condições:**

* Jogador com _login_ efetuado
* Conexão estável com a internet

**Pós-condições:**

* Produto adicionado na lista de desejos do jogador.

**Fluxo principal:**

    1. Jogador acessa a pagina do produto na loja Steam.
    2. Jogador seleciona opção "Adicionar à lista de desejos". [FE01]
    3. O jogo é adicionado à lista de desejos.


<br />

**Fluxo de Exceção FE01:** Jogador já possui o jogo.

    1. Não será apresentada opção "Adicionar à lista de desejos"
    2. O caso de uso é encerrado.


<br />
<br />


## UC07 - Comprar jogo

[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Permite que o jogador compre um jogo na loja Steam.

**Ator:** Jogador

**Pré-condições:**

* Jogador com _login_ efetuado
* Conexão estável com a internet
* Jogador não possuir o jogo

**Pós-condições:**

* Jogo adicionado à biblioteca do jogador

**Fluxo principal:**

    1. Jogador acessa a página do produto na loja Steam.
    2. Jogador adiciona o produto ao carrinho.
    3. Jogador visualiza o carrinho. [FA01]
    4. Jogador aceita os termos e condições do aplicativo Steam. [FA02]
    5. Jogador realiza pagamento [UC15].
    6. O jogo é adicionado à biblioteca do jogador.
<br />

**Fluxo Alternativo FA01:** Continuar comprando

    1. O jogador seleciona o botão Continuar comprando.
    2. O jogador é redirecionado para a página principal da Loja.

<br />

**Fluxo Alternativo FA02:** Comprar como presente

    1. O jogador seleciona a opção "Comprar como presente".
    2. O caso de uso comprar jogo como presente é iniciado. [UC08]

<br />


Referências:
- [UC15 - Realizar pagamento](#uc15-realizar-pagamento)
- [UC08 - Comprar jogo como presente](#uc08---comprar-jogo-como-presente)
<br />


## UC08 - Comprar jogo como presente

[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Permite que o jogador envie presentes para um amigo.

**Ator:** Jogador

**Pré-condições:**

* Jogador com _login_ efetuado
* Conexão estável com a internet

**Pós-condições:**

* Amigo do jogador ator ter recebido uma notificação de presente.

**Fluxo principal:**

    1. Jogador seleciona para qual amigo deseja enviar o presente. [FA01]
    2. Jogador insere saudações que serão mostradas ao amigo quando o presente for recebido.
    3. Jogador realiza pagamento.[UC15]
    4. Caso de uso é encerrado.

<br />

**Fluxo Alternativo FA01:** Comprar para presentear depois

    1. O jogador seleciona o opção para enviar o presente depois.
    2. Caso de uso é retomado na etapa 3.

<br />

**Regras de negócio:**

| Id      | Descrição | Campo      | Passo do fluxo associado |
|:----------:|:------:|:--------------------:|:------------------------:|
| RN01 | O usuário deve entrar com um nome válido para enviar o presente à seu amigo | nome de usuário (String)| FE01 |

Referências:
- [UC15 - Realizar pagamento](#uc15-realizar-pagamento)

<br />


## UC09 - Instalar Jogo

[Clique aqui para voltar ao índice](#Índice)

  **Descrição:** Permite que o jogador instale um jogo comprado em seu computador.

  **Ator:** Jogador

  **Pré-condições:**

  * Jogador com _login_ efetuado
  * Conexão estável com a internet
  * Jogador deve possuir o jogo que deseja Instalar
  * O computador em que o jogo será instalado deve possuir espaço de memoria compatível com o tamanho do jogo


  **Pós-condições:**

  * O jogo está instalado no computador do jogador e está pronto para ser jogado.


  **Fluxo principal:**

      1. O jogador entra sua biblioteca e escolhe o jogo que deseja instalar
      2. O jogador entra na página do jogo selecionado e seleciona a opção "Instalar"
      3. O jogador escolhe o onde deseja instalar o jogo e se deseja cria atalhos para o mesmo e clica no botão "próximo"
      4. O download do jogo é realizado [FE01]
      5. Após o término do download do jogo ele é instalado
      no computador do jogador
      6. O jogador recebe uma mensagem que o informa sobre o sucesso na instalação.

<br />

  **Fluxo de Exceção FE01:** Conexão de internet instável

      1. O download é pausado enquanto a conexão permanece instável
      2. Quando a conexão é estabilizada o download é reiniciado

<br />
<br />


## UC10 - Desinstalar Jogo

[Clique aqui para voltar ao índice](#Índice)

  **Descrição:** Permite que o jogador desinstale um jogo comprado em seu computador.

  **Ator:** Jogador.

  **Pré-condições:**

  * Jogador com _login_ efetuado
  * O computador deve possuir o jogo instalado.

  **Pós-condições:**

  * O jogo será desinstalado do computador do jogador.


  **Fluxo principal:**

      1. O jogador entra sua biblioteca e escolhe o jogo que deseja desinstalar
      2. O jogador clica com o botão direito do mouse sobre o nome do jogo [FE01].
      3. O jogador seleciona a opção "Desisntalar" .
      4. O jogador confirma a opção de desistalação na nova janela [FA01].
      5. O jogo é removido do computador do jogador.

<br />

  **Fluxo de Exceção FE01:** Jogo não instalado.

      1. O Jogo não está instalado no computador.

<br />

  **Fluxo Alternativo FA01:** O jogador desiste da desinstalação.

      1. O jogador não confirma a desinstalação do jogo.
      2. O Jogo não é removido do computador.


<br />
<br />


## UC11 - Reembolsar jogo

[Clique aqui para voltar ao índice](#Índice)

  **Descrição:** Permite que o jogador seja reembolsado por um jogo comprado na steam.

  **Atores:** Jogador

  **Pré-condições:**

  * Jogador com _login_ efetuado
  * Conexão estável com a internet
  * O jogador deve ter comprado o produto na loja steam
  * Tempo de uso do produto inferior à 2 horas
  * A compra do produto ter acontecido a menos 14 dias


  **Pós-condições:**

  * Remoção do produto da biblioteca do jogador.
  * Reembolso de 100% do valor do produto na carteira Steam



  **Fluxo principal:**

      1. O jogador acessa a página de suporte da Steam.
      2. O jogador acessa a categoria de reembolso.
      3. O jogador seleciona o produto a ser reembolsado.
      4. O jogador realiza a solicitação de reembolso.[FE01]
      5. O produto é removido da biblioteca do jogador e o dinheiro é devolvido.


<br />

  **Fluxo Exceção FE01:** Reembolso negado

      1. jogador recebe um e-mail informando que seu pedido não foi aceito, pois não cumpre as regras de reembolso.
      2. O processo de reembolso é cancelado.

<br />
<br />


## UC12 - Submeter jogo

[Clique aqui para voltar ao índice](#Índice)

  **Descrição:** Permite ao desenvolvedor submeter um jogo a stem para que seja vendido

  **Atores:** Desenvolvedor

  **Pré-condições:**

  * Desenvolvedor com _login_ efetuado na Steam
  * Conexão estável com a internet
  * O jogo não pode ter sido submetido previamente
  * Desenvolvedor possui direitos autorais do jogo


  **Pós-condições:**
  * O jogo esta disponível na loja


  **Fluxo principal:**

      1. Desenvolvedor acessa o Steamworks
      2. Desenvolvedor assina o contrato de confidencialidade.[FA01]
      3. Desenvolvedor assina o acordo de distribuição.
      4. Desenvolvedor paga a taxa de submissão
      5. Desenvolvedor preenche dados de pagamento e tributários .
      6. Desenvolvedor cria a página do jogo

<br />

  **Fluxo Alternativo FE01:** Cadastrar na Steamworks

      1. Desenvolvedor clica no botão para cadastrar-se como desenvolvedor ou distribuidora de jogos
      2. Desenvolvedor preenche formulário com dados da empresa
<br />
<br />


## UC13 - Cadastrar Steamworks

[Clique aqui para voltar ao índice](#Índice)

  **Descrição:** Permite ao desenvolvedor cadastrar-se na Steamworks

  **Atores:** Desenvolvedor

  **Pré-condições:**
  * Desenvolvedor com _login_ efetuado na Steam
  * Conexão estável com a internet
  * Desenvolvedor ainda não Cadastrado na Steamworks


  **Pós-condições:**
  * Desenvolvedor cadastrado na Steamworks


  **Fluxo principal:**

      1. Desenvolvedor acessa o Steamworks
      2. Desenvolvedor clica no botão para cadastrar-se como desenvolvedor ou distribuidora de jogos
      3. Desenvolvedor preenche formulário com dados da empresa [FE01]

 **Fluxo de exceção FE01:** Campo inválido

    1. Desenvolvedor preenche o formulário com algum campo inválido
    2. Desenvolvedor recebe uma mensagem de aviso
    3. Desenvolvedor preenche o formulário novamente

**Regras de negócio:**

| Id      | Descrição | Campo      | Passo do fluxo associado |
|:----------:|:------:|:--------------------:|:------------------------:|
| RN01 | O desenvolvedor deve entrar com a razão social da empresa | Razão social (String)| FE01 |
| RN02 | O desenvolvedor deve entrar com a natureza jurídica da empresa | natureza jurídica (String)| FE01 |
| RN03 | O desenvolvedor deve entrar com o endereço da empresa | Endereço (String)| FE01 |
| RN04 | O desenvolvedor deve entrar com CEP da empresa | CEP (Numérico)| FE01 |
| RN05 | O desenvolvedor deve entrar com o email de notificação da empresa | Razão social (Email)| FE01 |
| RN06 | O desenvolvedor deve entrar com número de fax da empresa | Razão social (Numérico)| FE01 |



## UC14 Ativar jogo por chave externa

[Clique aqui para voltar ao índice](#Índice)

  **Descrição:** Permite que o jogador comprado fora da loja steam à biblioteca de jogos

  **Ator:** Jogador.

  **Pré-condições:**

  * Jogador com _login_ efetuado
  * Conexão estável com a internet
  * Jogador não possuir o jogo na biblioteca


  **Pós-condições:**

  * O jogo adicionado à biblioteca do jogador.


  **Fluxo principal:**

      1. O jogador acessa a Steam.
      2. O jogador clica na opção "biblioteca".
      3. O jogador clica na opção "Ativar um código de produto"
      4. O jogador aceita os termos de compromisso.
      5. O jogador insere a chave do produto.[FE01]
      6. O produto é adicionado à biblioteca.
<br />

  **Fluxo de Exceção FE01:** Chave inválida.

      1. jogador recebe mensagem informando que sua chave é inválida.
      2. O campo de inserção de chave é limpo.
      3. Vota para passo 5 do Fluxo principal.

**Regras de negócio:**

| Id      | Descrição | Campo      | Passo do fluxo associado |
|:----------:|:------:|:--------------------:|:------------------------:|
| RN01 | O usuário deve entrar com a chave de jogo válida | Chave de jogo (String)| FE01 |

<br />
<br />


## UC15 Realizar pagamento

[Clique aqui para voltar ao índice](#Índice)

  **Descrição:** Permite que o jogador pague pelos jogos comprados

  **Ator:** Jogador.

  **Pré-condições:**

  * Jogador com _login_ efetuado
  * Conexão estável com a internet


  **Pós-condições:**

  * O valor da compra é transferido para steam


  **Fluxo principal:**

      1. O jogador seleciona metodo de pagamento.
      2. O jogador insere informações sobre metodo de pagamento.
      3. O valor é tranferido para Steam. [FE01]

<br />

  **Fluxo de Exceção FE01:** Tranferencia não autorizada.

      1. O jogador recebe mensagem informando que a transferencia não foi autorizada.
      2. O pagamento é cancelado.

<br />
<br />

## UC16 Responder avaliação

[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Permite que o desenvolvedor responda avaliações relativas a seus jogos

**Ator:** Desenvolvedor.

**Pré-condições:**

* Desenvolvedor com _login_ efetuado
* Conexão estável com a internet
* Desenvolvedor possuir um ou mais jogos na loja steam
* Jogo possuir avaliação

**Pós-condições:**

* A resposta do desenvolvedor é publicada


**Fluxo principal:**

1. Desenvolvedor entra na página do jogo.
2. Desenvolvedor escolhe a analize que deseja responder.
3. Desenvolvedor escreve a resposta para a analize selecionada.
4. A analize é enviada.


**Regras de negócio:**

| Id      | Descrição | Campo      | Passo do fluxo associado |
|:----------:|:------:|:--------------------:|:------------------------:|
| RN01 | O desenvolvedor deve entrar com um comentário | Comentário (String)| FP |

<br />

## UC17 Criar Conta

[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Permite que o visitante crie sua conta Steam.

**Ator:** Visitante.

**Pré-condições:**

* Conexão estável com a internet

**Pós-condições:**

* A conta do Visitante é criada.
* O Visitante se torna Jogador.


**Fluxo principal:**

1. Visitante acessa a página da Steam.
2. Visitante acessa a página de log-in e seleciona o botão "Cadastrar-se"
3. Visitante preenche os dados requeridos para o cadastro e aceita o acordo de assinatura do Steam ®.
4. Visitante confere os dados e pressiona o botão "Criar conta" [FE01]
5. Visitante confirma sua conta no e-mail passado durante o cadastro.

<br />

  **Fluxo de Exceção FE01:** Conta já existente.
      1. Visitante recebe mensagem informando que o e-mail utilizado no cadastro já possui uma conta Steam.
      2. A conta não é criada e a página é mantida para que o jogador faça as devidas alterações.

**Regras de negócio:**

| Id      | Descrição | Campo      | Passo do fluxo associado |
|:----------:|:------:|:--------------------:|:------------------------:|
| RN01 | O usuário deve entrar com o nome de usuário | Nome de usuário(String)| FP |
| RN02 | O usuário deve entrar com a sua senha | Senha(String)| FP |
| RN03 | O usuário deve entrar com o seu Email | Email(email)| FP |
| RN04 | O usuário deve entrar com o captcha | captcha(String)| FP |


<br />

## UC18 Compartilhar jogo

[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Permite que o usuário compartilhe seus jogos com outro usuário

**Ator:** Usuário(s).

**Pré-condições:**

* Conexão estável com a internet
* Conta na Steam
* Usuário beneficente presente na lista de amigos
* Jogo do usuário beneficente instalado no computador do usuário beneficiado.

**Pós-condições:**

* O usuário beneficiado tem acesso à biblioteca do usuário beneficente


**Fluxo principal:**

1. Usuário beneficiado loga na Steam com a sua conta.
2. Usuário beneficiado inicia o jogo que o usuário beneficente possui.
3. Usuário beneficiado seleciona a opção de "requisitar acesso" [FA01] [FE01]
4. Usuário beneficente aceita o pedido de acesso. [FA02]

<br />

  **Fluxo alternativo FA01:** Usuário beneficiado seleciona comprar jogo
      1. Usuário seleciona comprar jogo.
      2. Usuário é levado para [UC07 - Comprar jogo](#uc07---comprar-jogo)

  **Fluxo alternativo FA02:** Usuário beneficente recusa pedido de acesso.
      1. Usuário beneficente recusa o pedido de acesso do usuário beneficiado.
      2. A biblioteca não é compartilhada.

  **Fluxo de Exceção FE01:** O usuário beneficente ou beneficiado não possui suas contas confirmadas pelo email.
      1. Uma mensagem de erro é dirigida ao usuário beneficiado sobre uma das contas não serem confirmadas.

<br />

## UC19 Autenticar operação

[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Sistema solicita ao usuário que confirme a alteração por meio de seu dispositivo móvel ou email.

**Ator:** Usuário(s).

**Pré-condições:**

* Conexão estável com a internet
* Aplicativo móvel logado em sua conta Steam ou email cadastrado [FE01]
* Conta na Steam
* Realizar alguma operação de transação monetária no mercado Steam

**Pós-condições:**

* O usuário recebe a notificação para confirmar a operação.

**Fluxo principal:**

1. Usuário loga na Steam com a sua conta.[FA01]
2. Usuário usuário abre o mercado steam
3. Usuário seleciona um item para compra ou venda.
4. Usuário recebe a notificação de confirmação. [FA02]

<br />

  **Fluxo alternativo FA01:** Usuário realiza o login em outro aparelho que não foi autenticado.
      1. Uma senha gerada automaticamente é enviada para realizar a autenticação em 2 fatores

  **Fluxo alternativo FA02:** Usuário cancela a operação.
      1. Usuário cancela a operação por meio do seu dispositivo móvel.

  **Fluxo de Exceção FE01:** Usuário não logado ou não possui o aplicativo no seu dispositivo móvel.
      1. A autenticação em 2 fatores não ocorre.

<br />

## UC20 Responder pesquisa de análise de hardware

[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Permite que o usuário participe das pesquisas de análise de hardware da Steam.

**Ator:** Usuário(s).

**Pré-condições:**

* Conexão estável com a internet
* Conta na Steam

**Pós-condições:**

* O usuário recebe a notificação para confirmar a operação.

**Fluxo principal:**

1. Usuário loga na Steam com a sua conta.
2. Usuário aceita participar da pesquisa de análise de hardware.
3. Usuário responde todas as perguntas obrigatórias.[FE01]
4. Usuário responde as perguntas optativas que desejar.
5. Usuário envia suas respostas.

<br />

  **Fluxo  de Exceção FE01:** Usuário não respode todas as perguntas obrigatórias.
      1. Usuário recebe uma mensagem informando do ocorrido se repete o passo 2 do Fluxo principal.

<br />
