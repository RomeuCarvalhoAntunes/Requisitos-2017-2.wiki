# Especificação dos Casos de Uso

### Histórico de Revisões

| Data       | Versão | Descrição            | Autor             |
|:----------:|:------:|:--------------------:|:-----------------:|
| 19/09/2017 | 0.0    | Criação do documento | Vitor Falcão      |
| 19/09/2017 | 1.0    | UC04, UC05, UC08     | Lucas Henrique    |
| 19/09/2017 | 1.1    | UC11, UC09           | Arthur Assis      |
| 20/09/2017 | 1.2    | UC06, UC07, UC10     | Romeu Antunes     |
| 20/09/2017 | 1.3    | Histórico de reviões | Romeu Antunes     |
| 20/09/2017 | 1.4    | Índice               | Romeu Antunes     |
| 20/09/2017 | 1.5    | UC12, UC13           | Arthur Assis      |


# Índice

- [UC01 - Avaliar um jogo da Steam](#uc01---avaliar-um-jogo-da-Steam)
- [UC02 - Visualizar Loja](#uc02---visualizar-Loja)
- [UC03 - Jogar jogo](#uc03---jogar-jogo)
- [UC04 - Adicionar amigos](#uc04---adicionar-amigos)
- [UC05 - Convidar amigo para jogar](#uc05---convidar-amigo-para-jogar)
- [UC06 - Adicionar à lista de desejos.](#uc06---avaliar-um-jogo-da-Steam)
- [UC07 - Comprar jogo](#uc07---comprar-jogo)
- [UC08 - Comprar jogo como presente](#uc08---comprar-jogo-como-presente)
- [UC09 - Instalar Jogo](#uc09---instalar-Jogo)
- [UC10 - Desinstalar Jogo](#uc10---desinstalar-jogo)
- [UC11 - Reembolsar jogo](#uc11---reembolsar-jogo)
- [UC12 - Submeter jogo](#uc12---submeter-jogo)
- [UC13 - Cadastrar Steamworks](#uc13---cadastrar-steamworks)
- [UC14 - Ativar jogo por chave externa](#uc14---ativar-jogo-por-chave-externa)
- [UC15 - Realizar pagamento](#uc15---realizar-pagamento)
- [UC16 - Responder avaliação](#uc16---responder-avaliação)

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
    6. Envia a avaliação [Possíveis exceções: FE01, FE02]

<br />

**Fluxo de Exceção FE01:** Avaliação cancelada

    1. Não é feito o envio da avaliação
    2. Usuário redirecionado para a página do jogo


<br />

**Fluxo de Exceção FE02:** Conexão de internet instável

    1. O envio não é efetuado por completo
    2. Cancela todo o envio evitando erros
    3. Usuário recebe mensagem de problemas na conexão

<br />
<br />

## UC02 - Visualizar Loja

[Clique aqui para voltar ao índice](#Índice)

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

<br />

**Fluxo de Exceção FE01:** Conexão de internet instável

    1. A página não carrega
    2. Mensagem de conexão instável é mostrada ao usuário

<br />
<br />

## UC03 - Jogar jogo

[Clique aqui para voltar ao índice](#Índice)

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

<br />

**Fluxo de Exceção FE01:** Executável do jogo quebrar

    1. O jogo é fechado
    2. Steam volta para o usuário o estado de apenas online

<br />
<br />


## UC04 - Adicionar amigos

[Clique aqui para voltar ao índice](#Índice)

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

<br />

**Fluxo de Exceção FE01:** Usuário não encontrado

    1. A página retorna: "Não há usuários que correspondem à sua busca"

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
* Usuário deve estar jogando o jogo que deseja.

**Pós-condições:**

* Amigo do Usuário ator ter um convite recebido.

**Fluxo principal:**

    1. Usuário, já dentro do jogo, abre o painel Steam através das teclas (Shift + Tab).
    2. Usuário seleciona o botão Ver todos os amigos.
    3. Usuário seleciona o amigo (Usuário) com o botão direito ou com o botão seta para baixo ao lado do nome do amigo (Usuário).
    4. Usuário seleciona a opção convidar para a partida.
    5. Um convite é enviado ao amigo selecionado. [Possível exceção: FE01, FE02].

<br />
**Fluxo de Exceção FE01:** Amigo (usuário) não possui o jogo.

    1. Ao aceitar o convite, o amigo é redirecionado para a página de compra do jogo.

<br />

**Fluxo de Exceção FE02:** A sala do jogo já se encontra cheia

    1. Ao aceitar o convite, o amigo recebe uma notificação de Sala cheia.

<br />
<br />


## UC06 - Adicionar à lista de desejos.

[Clique aqui para voltar ao índice](#Índice)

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


<br />

**Fluxo de Exceção FE01:** Usuário já possui o jogo.

    1. O Botão de Adicionar à lista de desejos não será exibido na página.


<br />
<br />


## UC07 - Comprar jogo

[Clique aqui para voltar ao índice](#Índice)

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


<br />

**Fluxo de Exceção FE01:** Usuário já possui o jogo.

    1. O Botão de compra se encontra inacessível, podendo somente ser presenteado (UC Comprar jogo como presente) .

<br />

**Fluxo Alternativo FA02:** Continuar comprando

    1. O usuário seleciona o botão Continuar comprando.
    2. O usuário é redirecionado para a página principal da Loja.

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

    1. Usuário, a partir de qualquer página, seleciona o botão Loja.
    2. Usuário pesquisa e seleciona o jogo/software desejado para enviar como presente.
    3. Usuário seleciona o botão Carrinho+ dentro da página do jogo desejado.
    4. Usuário é redirecionado para a página do seu carrinho. [FA01, FA02]
    5. Usuário seleciona o botão comprar como presente
    6. Usuário é redirecionado para a página de entrega do presente.
    7. Usuário seleciona o amigo desejado e pressiona o botão continuar. [FE01]
    8. Usuário preenche os campos de: Nome do destinatário, Mensagem do presente, Seu sentimento e Sua assinatura e pressiona o botão Continua.
    9. Usuário é redirecionado para forma de compra (UC Comprar jogo)

<br />

**Fluxo Alternativo FA01:** Comprar para si

    1. O usuário seleciona o botão Comprar para a minha conta.
    2. O usuário é redirecionado para forma de compra (UC Comprar jogo).

<br />

**Fluxo Alternativo FA02:** Continuar comprando

    1. O usuário seleciona o botão Continuar comprando.
    2. O usuário é redirecionado para a página principal da Loja.

<br />

**Fluxo de Exceção FE01:** Amigo (usuário) já possui o jogo.

    1. No lugar do botão, uma mensagem avisando que o amigo já possui o jogo é mostrada.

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
      2. O usuário entra na página do jogo selecionado e clica em jogar
      3. O usuário escolhe o onde deseja instalar o jogo e se deseja cria atalhos para o mesmo e clica no botão "próximo"
      4. O download do jogo é realizado [FE01,FE02]
      5. Após o término do download do jogo ele é instalado
      no computador do usuário
      6. O usuário recebe uma mensagem que o informa sobre o sucesso na instalação.

<br />

  **Fluxo de Exceção FE01:** Espaço de memoria insuficiente

      1. O download e a instalação são canceladas
      2. O usuário recebe uma mensagem de erro informando-o que seu espaço de memoria é insuficiente

<br />

  **Fluxo de Exceção FE02:** Conexão de internet instável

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

* A resposta do desnvolvedor é publicada


**Fluxo principal:**

1. Desenvolvedor entra na página do jogo.
2. Desenvolvedor escolhe a analize que deseja responder.
3. Desenvolvedor escreve a resposta para a analize selecionada.
4. A analize é enviada.

<br />
<br />
