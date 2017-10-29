# Especificação dos Casos de Uso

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

<br />
<br />

## UC01 - Avaliar um jogo da Steam

[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Permite que o usuário faça sua avaliação quanto a um jogo comprado.

**Ator:** Usuário

**Pré-condições:**

* Usuário com _login_ efetuado
* Conexão estável com a internet
* Usuário deve possuir o jogo que deseja avaliar

**Pós-condições:**

* Avaliação do usuário enviada para a página de jogo e/ou desenvolvedores

**Fluxo principal:**

    1. Usuário acessa página do jogo que deseja avaliar
    2. É selecionado um botão para efetuar avaliação
    3. O usuário escolhe entre as opções: gostei ou não gostei
    4. Ele opcionalmente escreve uma mensagem explicando seu ponto de vista
    5. Seleciona a opção "tornar avaliação pública para todos" ou não
    6. Envia a avaliação [FA01]

<br />

**Fluxo Alternativo FA01:** Avaliação cancelada

    1. Não é feito o envio da avaliação
    2. Usuário redirecionado para a página do jogo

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

**Descrição:** Permite que o usuário inicialize e jogue um jogo desejado.

**Ator:** Usuário

**Pré-condições:**

* Usuário possuir o jogo desejado

**Pós-condições:**

* Usuário ter o jogo inicializado

**Fluxo principal:**

    1. Usuário seleciona a opção "Biblioteca"
    2. Usuário é redirecionado para a Biblioteca
    3. Usuário seleciona o jogo que deseja jogar
    4. Usuário clica no botão Jogar [FA01]
    6. Abre-se uma janela com informações da execução
    5. Jogo é inicializado [Possível exceção: FE01]

<br />

**Fluxo Alternativo FA01:** Jogo não está instalado

    1. Inicia-se o caso de uso [instalar jogo](#UC09 - Instalar Jogo)
    2. Retoma-se o fluxo principal na etapa 4

<br />

**Fluxo de Exceção FE01:** Jogo não pode ser executado

    1. A janela com informações de execução é encerrada
    2. O motivo da não execução é apresentada em forma de alerta ao usuário
    3. O caso de uso é encerrado

<br />
<br />


## UC04 - Adicionar amigos

[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Permite que o usuário inclua um usuário à sua lista de amigos.

**Ator:** Usuário

**Pré-condições:**

* Usuário com _login_ efetuado
* Conexão estável com a internet

**Pós-condições:**

* Usuário envia pedido de amizade ao seu amigo.

**Fluxo principal:**

    1. Usuário seleciona opção "Adicionar à lista de amigos".
    2. Usuário busca pelo usuário a ser adicionado [FE01].
    3. Usuário seleciona o botão Adicionar como amigo.
    4. O amigo (Usuário) recebe a notificação de convite de amizade.

<br />

**Fluxo de Exceção FE01:** Usuário não encontrado

    1. Não é exibido nenhum resultado na tela
    2. Retoma-se o fluxo principal na etapa 2

<br />
<br />

## UC05 - Convidar amigo para jogar

[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Permite que o usuário convide seus amigos para jogar com ele.

**Ator:** Usuário

**Pré-condições:**

* Usuário com _login_ efetuado
* Conexão estável com a internet
* Usuário deve possuir o jogo que deseja jogar com seu amigo.
* O jogo deve estar em execução.

**Pós-condições:**

* Amigo do usuário ter um convite recebido.

**Fluxo principal:**

    1. Usuário seleciona a opção "Convidar para jogar".
    2. Um convite é enviado ao amigo selecionado.

<br />
<br />


## UC06 - Adicionar à lista de desejos.

[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Permite que o usuário adicione um produto da loja à lista de desejos.

**Ator:** Usuário

**Pré-condições:**

* Usuário com _login_ efetuado
* Conexão estável com a internet

**Pós-condições:**

* Produto adicionado na lista de desejos do usuário.

**Fluxo principal:**

    1. Usuário acessa a pagina do produto na loja Steam.
    2. Usuário seleciona opção "Adicionar à lista de desejos". [FE01]
    3. O jogo é adicionado à lista de desejos.


<br />

**Fluxo de Exceção FE01:** Usuário já possui o jogo.

    1. Não será apresentada opção "Adicionar à lista de desejos"
    2. O caso de uso é encerrado.


<br />
<br />


## UC07 - Comprar jogo

[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Permite que o usuário compre um jogo na loja Steam.

**Ator:** Usuário

**Pré-condições:**

* Usuário com _login_ efetuado
* Conexão estável com a internet
* Usuário não possuir o jogo

**Pós-condições:**

* Jogo adicionado à biblioteca do usuário

**Fluxo principal:**

    1. Usuário acessa a página do produto na loja Steam.
    2. Usuário adiciona o produto ao carrinho.
    3. Usuário visualiza o carrinho. [FA01]
    4. Usuário aceita os termos e condições do aplicativo Steam. [FA02]
    5. Usuário [realiza pagamento]().
    6. O jogo é adicionado à biblioteca do usuário.


<br />

**Fluxo Alternativo FA01:** Continuar comprando

    1. O usuário seleciona o botão Continuar comprando.
    2. O usuário é redirecionado para a página principal da Loja.

<br />

**Fluxo Alternativo FA02:** Comprar como presente

    1. O usuário seleciona a opção "Comprar como presente".
    2. O caso de uso [comprar jogo como presente]() é iniciado.

<br />
<br />


## UC08 - Comprar jogo como presente

[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Permite que o usuário envie presentes para um amigo.

**Ator:** Usuário

**Pré-condições:**

* Usuário com _login_ efetuado
* Conexão estável com a internet

**Pós-condições:**

* Amigo do usuário ator ter recebido uma notificação de presente.

**Fluxo principal:**

    1. Usuário seleciona para qual amigo deseja enviar o presente. [FA01]
    2. Usuário insere saudações que serão mostradas ao amigo quando o presente for recebido.
    3. Usuário [realiza pagamento]().
    4. Caso de uso é encerrado.

<br />

**Fluxo Alternativo FA01:** Comprar para presentear depois

    1. O usuário seleciona o opção para enviar o presente depois.
    2. Caso de uso é retomado na etapa 3.

<br />
<br />


## UC09 - Instalar Jogo

[Clique aqui para voltar ao índice](#Índice)

  **Descrição:** Permite que o usuário instale um jogo comprado em seu computador.

  **Ator:** Usuário

  **Pré-condições:**

  * Usuário com _login_ efetuado
  * Conexão estável com a internet
  * Usuário deve possuir o jogo que deseja Instalar
  * O computador em que o jogo será instalado deve possuir espaço de memoria compatível com o tamanho do jogo


  **Pós-condições:**

  * O jogo está instalado no computador do usuário e está pronto para ser jogado.


  **Fluxo principal:**

      1. O usuário entra sua biblioteca e escolhe o jogo que deseja instalar
      2. O usuário entra na página do jogo selecionado e seleciona a opção "Instalar"
      3. O usuário escolhe o onde deseja instalar o jogo e se deseja cria atalhos para o mesmo e clica no botão "próximo"
      4. O download do jogo é realizado [FE01]
      5. Após o término do download do jogo ele é instalado
      no computador do usuário
      6. O usuário recebe uma mensagem que o informa sobre o sucesso na instalação.

<br />

  **Fluxo de Exceção FE01:** Conexão de internet instável

      1. O download é pausado enquanto a conexão permanece instável
      2. Quando a conexão é estabilizada o download é reiniciado


<br />
<br />


## UC10 - Desinstalar Jogo

[Clique aqui para voltar ao índice](#Índice)

  **Descrição:** Permite que o usuário desinstale um jogo comprado em seu computador.

  **Ator:** Usuário.

  **Pré-condições:**

  * Usuário com _login_ efetuado
  * O computador deve possuir o jogo instalado.

  **Pós-condições:**

  * O jogo será desinstalado do computador do usuário.


  **Fluxo principal:**

      1. O usuário entra sua biblioteca e escolhe o jogo que deseja desinstalar
      2. O usuário clica com o botão direito do mouse sobre o nome do jogo [FE01].
      3. O usuário seleciona a opção "Desisntalar" .
      4. O usuário confirma a opção de desistalação na nova janela [FA01].
      5. O jogo é removido do computador do usuário.

<br />

  **Fluxo de Exceção FE01:** Jogo não instalado.

      1. O Jogo não está instalado no computador.

<br />

  **Fluxo Alternativo FA01:** O usuário desiste da desinstalação.

      1. O usuário não confirma a desinstalação do jogo.
      2. O Jogo não é removido do computador.


<br />
<br />


## UC11 - Reembolsar jogo

[Clique aqui para voltar ao índice](#Índice)

  **Descrição:** Permite que o usuário seja reembolsado por um jogo comprado na steam.

  **Atores:** Usuário

  **Pré-condições:**

  * Usuário com _login_ efetuado
  * Conexão estável com a internet
  * O usuário deve ter comprado o produto na loja steam
  * Tempo de uso do produto inferior à 2 horas
  * A compra do produto ter acontecido a menos 14 dias


  **Pós-condições:**

  * Remoção do produto da biblioteca do usuário.
  * Reembolso de 100% do valor do produto na carteira Steam



  **Fluxo principal:**

      1. O usuário acessa a página de suporte da Steam.
      2. O usuário acessa a categoria de reembolso.
      3. O usuário seleciona o produto a ser reembolsado.
      4. O usuário realiza a solicitação de reembolso.[FE01]
      5. O produto é removido da biblioteca do usuário e o dinheiro é devolvido.


<br />

  **Fluxo Exceção FE01:** Reembolso negado

      1. Usuário recebe um e-mail informando que seu pedido não foi aceito, pois não cumpre as regras de reembolso.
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
      3. Desenvolvedor preenche formulário com dados da empresa

## UC14 Ativar jogo por chave externa

[Clique aqui para voltar ao índice](#Índice)

  **Descrição:** Permite que o usuário comprado fora da loja steam à biblioteca de jogos

  **Ator:** Usuário.

  **Pré-condições:**

  * Usuário com _login_ efetuado
  * Conexão estável com a internet
  * Usuário não possuir o jogo na biblioteca


  **Pós-condições:**

  * O jogo adicionado à biblioteca do usuário.


  **Fluxo principal:**

      1. Usuário acessa a Steam.
      2. Usuário clica na opção "biblioteca".
      3. Usuário clica na opção "Ativar um código de produto"
      4. Usuário aceita os termos de compromisso.
      5. Usuário insere a chave do produto.[FE01]
      6. Produto é adicionado à biblioteca.
<br />
  **Fluxo de Exceção FE01:** Chave invalida.

      1. Usuário recebe mensagem informando que sua chave é invalida.
      2. O campo de inserção de chave é limpo.
      3. Vota para passo 5 do Fluxo principal.

<br />
<br />


## UC15 Realizar pagamento

[Clique aqui para voltar ao índice](#Índice)

  **Descrição:** Permite que o usuário pague pelos jogos comprados

  **Ator:** Usuário.

  **Pré-condições:**

  * Usuário com _login_ efetuado
  * Conexão estável com a internet


  **Pós-condições:**

  * O valor da compra é transferido para steam


  **Fluxo principal:**

      1. Usuário seleciona metodo de pagamento.
      2. Usuário insere informações sobre metodo de pagamento.
      3. O valor é tranferido para Steam. [FE01]

<br />
  **Fluxo de Exceção FE01:** Tranferencia não autorizada.

      1. Usuário recebe mensagem informando que a transferencia não foi autorizada.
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
<br />

## UC17 Criar Conta

[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Permite que o visitante crie sua conta Steam.

**Ator:** Visitante.

**Pré-condições:**

* Conexão estável com a internet

**Pós-condições:**

* A conta do Visitante é criada.
* O Visitante se torna Cliente.


**Fluxo principal:**

1. Visitante acessa a página da Steam.
2. Visitante acessa a página de log-in e seleciona o botão "Cadastrar-se"
3. Visitante preenche os dados requeridos para o cadastro e aceita o acordo de assinatura do Steam ®.
4. Usuário confere os dados e pressiona o botão "Criar conta" [FE01]
5. Visitante confirma sua conta no e-mail passado durante o cadastro.

<br />
  **Fluxo de Exceção FE01:** Conta já existente.
      1. Usuário recebe mensagem informando que o e-mail utilizado no cadastro já possui uma conta Steam.
      2. A conta não é criada e a página é mantida para que o usuário faça as devidas alterações.

<br />
