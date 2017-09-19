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