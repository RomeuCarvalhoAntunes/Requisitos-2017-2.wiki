## Avaliar um jogo da Steam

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
    6. Envia a avaliação [Possíveis exceções: FE01, FE02]

**Fluxo de Exceção FE01:** Avaliação cancelada

    1. Não é feito o envio da avaliação
    2. Usuário redirecionado para a página do jogo

**Fluxo de Exceção FE02:** Conexão de internet instável

    1. O envio não é efetuado por completo
    2. Cancela todo o envio evitando erros
    3. Usuário recebe mensagem de problemas na conexão

## Visualizar Loja

**Descrição:** Permite que o usuário visualize a página principal da loja.

**Ator:** Usuário

**Pré-condições:**

* Usuário com _login_ efetuado
* Conexão estável com a internet

**Pós-condições:**

* Usuário presente na página da loja Steam

**Fluxo principal:**

    1. Usuário, a partir de qualquer página, seleciona o botão Loja
    2. Usuário é redirecionado para a loja [Possível exceção: FE01]

**Fluxo de Exceção FE01:** Conexão de internet instável

    1. A página não carrega
    2. Mensagem de conexão instável é mostrada ao usuário

## Jogar jogo

**Descrição:** Permite que o usuário inicialize e jogue um jogo desejado.

**Ator:** Usuário

**Pré-condições:**

* Usuário com _login_ efetuado
* Conexão estável com a internet
* Usuário possuir o jogo desejado

**Pós-condições:**

* Usuário ter o jogo inicializado
* Steam reconhecer novo estado do usuário: jogando

**Fluxo principal:**

    1. Usuário, a partir de qualquer página, seleciona o botão Biblioteca
    2. Usuário é redirecionado para a sua biblioteca
    3. Usuário seleciona o jogo que deseja jogar
    4. Usuário clica no botão Jogar
    5. Jogo é inicializado [Possível exceção: FE01]

**Fluxo de Exceção FE01:** Executável do jogo quebrar

    1. O jogo é fechado
    2. Steam volta para o usuário o estado de apenas online

## Adicionar amigos

**Descrição:** Permite que o usuário inclua um amigo à sua lista de amigos.

**Ator:** Usuário

**Pré-condições:**

* Usuário com _login_ efetuado
* Conexão estável com a internet

**Pós-condições:**

* Usuário ter o amigo adicionado à sua lista de amigos.
* Amigo (Usuário) ter o Usuário ator adicionado à sua lista de amigos.

**Fluxo principal:**

    1. Usuário, a partir de qualquer página, seleciona o botão Ver lista de amigos.
    2. Usuário é redirecionado para a sua lista de amigos.
    3. Usuário seleciona o botão Adicionar um amigo...
    4. Usuário é redirecionado para a página de Buscar Amigos.
    5. Usuário digita o nome de usuário do usuário desejado. [Possível exceção: FE01]
    6. Usuário seleciona o botão Adicionar como amigo.
    7. O amigo (Usuário) recebe a notificação de convite de amizade.

**Fluxo de Exceção FE01:** Usuário não encontrado

    1. A página retorna: "Não há usuários que correspondem à sua busca"


## Convidar amigo para jogar

**Descrição:** Permite que o usuário convide seus amigos para jogar com ele.

**Ator:** Usuário

**Pré-condições:**

* Usuário com _login_ efetuado
* Conexão estável com a internet
* Usuário deve possuir o jogo que deseja jogar com seu amigo.
* Usuário deve estar jogando o jogo que deseja.

**Pós-condições:**

* Amigo do Usuário ator ter um convite recebido.

**Fluxo principal:**

    1. Usuário, já dentro do jogo, abre o painel Steam através das teclas (Shift + Tab).
    2. Usuário seleciona o botão Ver todos os amigos.
    3. Usuário seleciona o amigo (Usuário) com o botão direito ou com o botão seta para baixo ao lado do nome do amigo (Usuário).
    4. Usuário seleciona a opção convidar para a partida.
    5. Um convite é enviado ao amigo selecionado. [Possível exceção: FE01, FE02].

**Fluxo de Exceção FE01:** Amigo (usuário) não possui o jogo.

    1. Ao aceitar o convite, o amigo é redirecionado para a página de compra do jogo.

**Fluxo de Exceção FE02:** A sala do jogo já se encontra cheia

    1. Ao aceitar o convite, o amigo recebe uma notificação de Sala cheia.



## Adicionar à lista de desejos.

**Descrição:** Permite que o usuário adicione um aplicativo a sua lista de desejos.

**Ator:** Usuário

**Pré-condições:**

* Usuário com _login_ efetuado
* Conexão estável com a internet

**Pós-condições:**

* Botão de adicionar à lista de desejos com a marcação de _CheckList_.

**Fluxo principal:**

    1. Usuário, a partir de qualquer página, seleciona o botão Loja.
    2. Usuário pesquisa e seleciona o jogo/software desejado [FE01].
    3. Usuário seleciona o botão Adicionar à list de desejos.
    4. O jogo é marcado com o _CheckList_ e já está adicionado a sua lista de desejos



**Fluxo de Exceção FE01:** Usuário já possui o jogo.

    1. O Botão de Adicionar à lista de desejos não será exibido na página.



## Comprar jogo 

**Descrição:** Permite que o usuário compre um jogo na loja.

**Ator:** Usuário

**Pré-condições:**

* Usuário com _login_ efetuado
* Conexão estável com a internet

**Pós-condições:**

* Receber a notificação de que a compra foi realizada com sucesso.

**Fluxo principal:**

    1. Usuário, a partir de qualquer página, seleciona o botão Loja.
    2. Usuário pesquisa e seleciona o jogo/software desejado [FE01].
    3. Usuário seleciona o botão Carrinho+ dentro da página do jogo desejado.
    4. Usuário é redirecionado para a página do seu carrinho. [FA01]
    5. Usuário seleciona o botão comprar para minha conta.
    6. Usuário é redirecionado para a página de forma de compra.
    7. Usuário seleciona a forma de pagamento desejada.
    8. Usuário aceita os termos e condições do aplicativo Steam.
    9. Usuário efetua o pagamento da compra.
    10. O Jogo aparece disponível para download na sua biblioteca Steam.



**Fluxo de Exceção FE01:** Usuário já possui o jogo.

    1. O Botão de compra se encontra inacessível, podendo somente ser presenteado (UC Comprar jogo como presente) .


**Fluxo Alternativo FA02:** Continuar comprando

    1. O usuário seleciona o botão Continuar comprando.
    2. O usuário é redirecionado para a página principal da Loja.


## Comprar jogo como presente

**Descrição:** Permite que o usuário envie presentes para um amigo.

**Ator:** Usuário

**Pré-condições:**

* Usuário com _login_ efetuado
* Conexão estável com a internet

**Pós-condições:**

* Amigo do usuário ator ter recebido uma notificação de presente.

**Fluxo principal:**

    1. Usuário, a partir de qualquer página, seleciona o botão Loja.
    2. Usuário pesquisa e seleciona o jogo/software desejado para enviar como presente.
    3. Usuário seleciona o botão Carrinho+ dentro da página do jogo desejado.
    4. Usuário é redirecionado para a página do seu carrinho. [FA01, FA02]
    5. Usuário seleciona o botão comprar como presente
    6. Usuário é redirecionado para a página de entrega do presente.
    7. Usuário seleciona o amigo desejado e pressiona o botão continuar. [FE01]
    8. Usuário preenche os campos de: Nome do destinatário, Mensagem do presente, Seu sentimento e Sua assinatura e pressiona o botão Continua.
    9. Usuário é redirecionado para forma de compra (UC Comprar jogo)


**Fluxo Alternativo FA01:** Comprar para si

    1. O usuário seleciona o botão Comprar para a minha conta.
    2. O usuário é redirecionado para forma de compra (UC Comprar jogo).

**Fluxo Alternativo FA02:** Continuar comprando

    1. O usuário seleciona o botão Continuar comprando.
    2. O usuário é redirecionado para a página principal da Loja.


**Fluxo de Exceção FE01:** Amigo (usuário) já possui o jogo.

    1. No lugar do botão, uma mensagem avisando que o amigo já possui o jogo é mostrada.



## Instalar Jogo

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
      2. O usuário entra na página do jogo selecionado e clica em jogar
      3. O usuário escolhe o onde deseja instalar o jogo e se deseja cria atalhos para o mesmo e clica no botão "próximo"
      4. O download do jogo é realizado [FE01,FE02]
      5. Após o término do download do jogo ele é instalado
      no computador do usuário
      6. O usuário recebe uma mensagem que o informa sobre o sucesso na instalação.

  **Fluxo de Exceção FE01:** Espaço de memoria insuficiente

      1. O download e a instalação são canceladas
      2. O usuário recebe uma mensagem de erro informando-o que seu espaço de memoria é insuficiente


  **Fluxo de Exceção FE02:** Conexão de internet instável

      1. O download é pausado enquanto a conexão permanece instável
      2. Quando a conexão é estabilizada o download é reiniciado



## Desinstalar Jogo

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

  **Fluxo de Exceção FE01:** Jogo não instalado.

      1. O Jogo não está instalado no computador.
      

  **Fluxo Alternativo FA01:** O usuário desiste da desinstalação.

      1. O usuário não confirma a desinstalação do jogo.
      2. O Jogo não é removido do computador.



## Reembolsar jogo

  **Descrição:** Permite que o usuário seja reembolsado por um jogo comprado na steam.

  **Atores:** Usuário e Funcionário da Steam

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
      4. O usuário realiza a solicitação de reembolso.
      5. O funcionário da Steam analisa o pedido.
      6. O funcionário da Steam aprova o reembolso[FE01]
      7. O produto é removido da biblioteca do usuário e o dinheiro é devolvido.



  **Fluxo Exceção FE01:** Reembolso negado

      1. Usuário recebe um e-mail informando que seu pedido não foi aceito, pois não cumpre as regras de reembolso.
      2. O processo de reembolso é cancelado.

<<<<<<< 2060433d4cd78c93c9d96c9ffb624043a2ac2688







=======
## Submeter jogo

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


  **Fluxo Alternativo FE01:** Cadastrar na Steamworks

      1. Desenvolvedor clica no botão para cadastrar-se como desenvolvedor ou distribuidora de jogos
      2. Desenvolvedor preenche formulário com dados da empresa

## Cadastrar Steamworks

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
>>>>>>> Escreve Submeter jogo e Cadastrar Steamworks
