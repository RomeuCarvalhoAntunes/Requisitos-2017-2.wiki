| Data       | Versão | Descrição               | Autor             |
|:----------:|:------:|:-----------------------:|:-----------------:|
| 29/10/2017 | 1.0    | Criação do documento    | Lucas Henrique    |
| 29/10/2017 | 1.1    | Criando verificação do documento de <br /> especificação de casos de uso |  Lucas Henrique     |
| 29/10/2017 | 1.2    | Refatorando verificação do documento de <br /> especificação de casos de uso | Lucas Henrique    |
| 10/11/2017 | 1.3    | Histórico de revisões   | Arthur Assis      |
<br />

Dada a extensão dos artefatos criados, faz-se necessária a criação de uma política de verificação e validação dos requisitos levantados.

# Verificação
Como estratégia de verificação, a equipe decidiu realizar inspeções. A reutilização de domínios foi cogitada como um método alternativo de se verificar os requisitos, contudo, como já estamos modelando requisitos para um sistema implementado, a criação de um domínio pode ser prejudicada, pois a visão geral dos membros da equipe é tendenciosa em relação ao que já existe, de modo que os fatos do domínio e os fatos levantados pelos requisitos sejam similares. Desse modo, o método por reutilização de domínio, em nosso projeto, seria ineficaz.
Vale ressaltar que além da verificação feita pela equipe, os professores responsáveis também realizam inspeções em nossos documentos, visando sempre encontrar falhas e possíveis melhorias.

# Verificação do documento de especificação de casos de uso

As etapas percorridas na Verificação por Inspeção foram inspiradas no processo "Fagan Inspection":
- Planejamento e agendamento (Planning and Scheduling): Onde foi decidido o artefato a ser analisado;
- Preparação para a inspeção (Preparation for inspection): Onde cada membro analisou o artefato;
- Inspeção (Inspection): Onde inspecionou-se os resultados de cada membro;
- Correção (Rework): Onde as correções foram feitas no artefato original;

Como um exemplo de verificação, utilizamos o [documento de especificação de casos de uso](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Especifica%C3%A7%C3%B5es-de-Caso-de-Uso). Este documento foi criado com auxílio de toda a equipe nas fases iniciais do projeto. Como a criação do documento foi feita há bastante tempo, os integrantes da equipe tem uma visão diferente dos requisitos, seja pela proximidade maior do domínio ou pela maturidade em relação ao processo de elicitação de requisitos. Desse modo, a inspeção desse documento visa encontrar falhas e erros na especificação de casos de uso.

Inicialmente, a equipe revisou todo o documento, de modo que cada um redigisse uma lista de falhas e erros encontradas. Com todas as listas prontas, foi realizada uma revisão de todas as listas, buscando encontrar os pontos em comum, como mudanças necessárias.
Por fim, identificou-se como falhas ou erros:
- Falta do caso de uso: Criar conta
- Links errados
- Inconsistência entre termos: Usuário/Jogador

Os pontos identificados foram, posteriormente, modificados no documento original.

# Validação
Somente é possível realizar a validação junto ao cliente. Como no estudo atual, não estamos desenvolvendo uma aplicação, mas apenas estudando uma já existente, não temos como realizar a validação junto à Steam.