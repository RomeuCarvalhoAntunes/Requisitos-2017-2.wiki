| Data       | Versão | Descrição               | Autor             |
|:----------:|:------:|:-----------------------:|:-----------------:|
| 04/09/2017 | 1.0    | Criação do documento    | Victor Moura      |
| 04/09/2017 | 1.1    | Refatorando formatação  | Romeu Antunes     |
| 27/09/2017 | 1.2    | Adicionando prioridades | Lucas Henrique    |
| 03/11/2017 | 1.3    | Revisão da formatação   | Romeu Antunes     |
| 08/11/2017 | 1.4    | Histórico de revisões   | Arthur Assis      |
<br />

<p align="justify">
Baseado no planejamento para os dias <a href="https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/30-de-agosto-a-4-de-setembro"> 30 de agosto a 4 de setembro </a>, realizou-se um processo inicial de elicitação dos requisitos da Steam.
</p>

---

## Requisitos

### Requisitos de Usuário

<p align="justify">
Baseado na observação participativa e no questionário, tentamos buscar informações sobre as funcionalidades disponíveis para o usuário e como se dá o processo de se adquirir um jogo. Em relação ao processo de compra de um jogo, temos:
</p> 

#### Requisitos de compra

- O sistema deve fornecer registro de conta para os usuários e, através dessa conta, permitir a compra de jogos. 
[Campos de criação de conta](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/blob/master/Printscreens/Captura%20de%20tela%20de%202017-09-04%2010-53-45.png?raw=true) - Prioridade: Must have 

- O sistema deve oferecer possibilidade de pagamento online. 
[Formas de pagamento oferecidas pela Steam](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/blob/master/Printscreens/Captura%20de%20tela%20de%202017-09-04%2010-57-02.png?raw=true) - Prioridade: Should have

- O sistema deve permitir que usuários enviem presentes para outros usuários. 
[Artigo oficial da Steam informando sobre o envio de presentes](https://support.steampowered.com/kb_article.php?ref=6262-QXCN-0755) - Prioridade: Should have 

- O sistema deve fornecer, periodicamente, acesso gratuito e limitado a jogos pagos. 
[Artigos oficiais da Steam informando sobre acesso gratuito a jogos pagos](http://store.steampowered.com/news/search/?term=free+weekend) - Prioridade: Would have.

- O sistema deve fornecer possibilidade de reembolso caso o usuário não deseje mais possuir o jogo.  
[Questionário aplicado demonstra que há situação que gera grande interesse em reembolso](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/blob/master/Printscreens/Captura%20de%20tela%20de%202017-09-04%2011-22-56.png?raw=true)  
[Página oficial da Steam informando que grande parte do suporte é acionado com a intenção de reembolso](http://store.steampowered.com/stats/support)  
[Página oficial da Steam informando mais sobre o processo de reembolso](http://store.steampowered.com/steam_refunds) - Prioridade: Could have.

- O sistema deve fornecer acesso a jogos gratuitos.  
[Jogos gratuitos fazem parte da lista dos jogos mais jogados na Steam](http://store.steampowered.com/stats/) - Prioridade: Should have.

#### Requisitos sociais

- O sistema deve fornecer plataforma social integrada aos jogos.  
[Artigo oficial da Steam informando sobre o seu serviço de comunidade](https://support.steampowered.com/kb_article.php?ref=8882-bmxl-0801) - Prioridade: Should have.

- O sistema deve permitir que o usuário possua uma lista de desejos de produtos.  
[Artigo oficial da Steam informando sobre a lista de desejos](https://support.steampowered.com/kb_article.php?ref=3489-AFBN-3039) - Prioridade: Could have.

- O sistema deve fornecer plataforma para o usuário publicar sua opinião sobre o jogo.  
[Informações oficiais sobre o sistema de avaliação da Steam](http://store.steampowered.com/reviews/) - Prioridade: Could have.

- O sistema deve fornecer a possibilidade do usuário compartilhar a sua biblioteca de jogos com outros usuários.  
[Artigo oficial da Steam informando sobre o compartilhamento de biblioteca](https://support.steampowered.com/kb_article.php?ref=3784-QLBM-5731) - Prioridade: Would have.


### Requisitos de Desenvolvedor de Jogos
<p align="justify">
Baseado na observação participativa, pudemos obter poucas informações oficiais comparado ao material obtido no caso do papel de jogador. Acreditamos que, por conta da falta de produto e orçamento, não pudemos avançar a simulação de uso como acreditávamos que seria possível. Entretanto, por meio de artigos oficiais, obtivemos como resultado alguns requisitos:
</p>

#### Requisitos técnicos

- O sistema deve possuir plataforma de envio de jogos com procedimentos e regras definidos antes do envio.  
[Página oficial do Steam Direct (Plataforma para publicação de jogos na Steam)](https://partner.steamgames.com/steamdirect) - Prioridade: Must have.

- O produto, para ser publicado, deve estar vinculado a uma empresa.  
[Imagem retirada do formulário de registro do Steam Direct](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/blob/master/Printscreens/Captura%20de%20tela%20de%202017-09-04%2011-43-04.png?raw=true) - Prioridade: Must have.

- O sistema deve fornecer API para integração dos serviços da Steam com os jogos fornecidos.  
[Documentação da API fornecida pela Steam](https://partner.steamgames.com/doc/sdk/api) - Prioridade: Must have.


#### Requisitos de marketing

- O sistema deve fornecer espaço para os desenvolvedores responderem às análises feitas por jogadores.  
[Página oficial que informa, aos desenvolvedores, quais as vantagens do sistema de avaliação](http://store.steampowered.com/reviews/) - Prioridade: Should have.

### Requisitos dos Desenvolvedores da Aplicação
<p align="justify">
Por fim, no caso dos desenvolvedores da aplicação, buscamos procurar informações que seriam relevantes em relação ao serviço em si. As informações oficiais encontradas até o momento são limitadas, mas nos possibilitou identificar os requisitos abaixo:
</p>

- Os servidores para download dos jogos devem suportar uma grande quantidade de dados.  
[Estatísticas de download fornecidas pela Steam](http://store.steampowered.com/stats/content/) - Prioridade: Should have.

- O sistema deve possuir plataforma para pesquisa e análise estatística do hardware de seus usuários.  
[Resultados da pesquisa de hardware feita pela Steam](http://store.steampowered.com/hwsurvey) - Prioridade: Could have.

- O sistema deve permitir que os jogadores utilizem seus produtos sem que estejam conectados à internet.  
[Informações oficiais sobre o Modo Offline](https://support.steampowered.com/kb_article.php?ref=3160-AGCB-2555) - Prioridade: Should have.

- O sistema deve fornecer sistema anti-trapaça.  
[Informações oficiais sobre o VAC (Valve Anti Cheat)](https://support.steampowered.com/kb_article.php?ref=7849-Radz-6869) - Prioridade: Must have.

- O sistema deve fornecer mecanismo adicional de segurança para seus usuários.  
[Página oficial informando sobre o sistema de segurança adicional implementado na Steam](https://support.steampowered.com/kb_article.php?ref=4020-ALZM-5519) - Prioridade: Could have.


## Análise crítica dos resultados
<p align="justify">
Levando em consideração o <a href="https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/30-de-agosto-a-4-de-setembro">planejamento</a>, podemos afirmar que a técnica do questionário foi subutilizada. Acredita-se que, pelo foco das perguntas realizadas, obtivemos mais opiniões dos usuários sobre possíveis features, que não fazem parte do foco atual, do que informações que nos guiassem na elicitação de requisitos já existentes. Os resultados, obviamente, poderão ser utilizados futuramente caso haja análise das funcionalidades abordadas e, por isso, serão armazenados e disponibilizados na wiki.
Felizmente, a observação participativa nos possibilitou ter contato com os fluxos realizados pelos usuários e desenvolvedores de jogos. As informações obtidas possuem alta relação com os requisitos elicitados, já que quase todos foram fruto da aplicação dessa técnica.
Como aprendizado, temos identificada a necessidade da aplicação da técnica de entrevista com algum desenvolvedor que já realizou o fluxo de envio de jogo na Steam. A necessidade de se ter uma empresa para enviar o jogo limitou a técnica aplicada já que não pudemos avançar de forma significativa na análise de etapas de envio. Acredita-se que uma entrevista com um desenvolvedor será útil para identificar a parte do fluxo na qual tivemos acesso limitado. Além disso, podemos apontar que as perguntas realizadas no questionário não foram de grande utilidade para o foco dessa etapa inicial. O procedimento correto seria realizar peguntas mais focadas em features já existentes na Steam para se obter informações sobre o que já existe.
</p>
