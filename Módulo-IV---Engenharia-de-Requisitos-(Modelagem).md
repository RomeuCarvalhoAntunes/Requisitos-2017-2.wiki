### Histórico de Revisões

| Data       | Versão | Descrição            | Autor             |
|:----------:|:------:|:--------------------:|:-----------------:|
| 03/11/2017 | 1.0 | Criação do Documento | Romeu Antunes | 
| 03/11/2017 | 1.1 | Implementação do Documento | Lucas Malta | 
| 03/11/2017 | 1.2 | Correção da Formatação | Arthur Assis | 
| 03/11/2017 | 1.3 | Adição de links | Romeu Antunes | 
| 08/11/2017 | 2.0 | Criação do Histórico de Revisão | Romeu Antunes | 

---
## Modelagem

<p align="justify">&emsp;&emsp;  Este módulo tem como foco a modelagem do projeto, utilizando de várias propostas de modelagem clássicas, como:</p>

- Cenários e léxicos
- Casos de uso e especificação suplementar
- User stories e backlogs

E além dessas, modelagens emergentes, orientadas à meta:
- iStar - Intencionalidade distribuída
- NFR Framework

### Cenários e léxicos
<p align="justify">&emsp;&emsp;
Os cenários consistem em uma coleção de narrativas que visam o levantamento de informações e identificação de problemas. É uma técnica que busca dar uma visão mais ampla das relações entre ambiente e sistema.
Para se formalizar o cenário, é necessário abstrações, como:
</p>

- Título
- Metas/Objetivos
- Contexto
- Ator(es)
- Recursos
- Exceção
- Episódios

[Cenários](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Cen%C3%A1rios)

---

<p align="justify">&emsp;&emsp;
Os léxicos são um conjunto de palavra - significado, que formam um dicionário, visando identificar palavras ou expressões peculiares a um certo contexto.
<br />
Cada palavra (símbolo) contém noção e impacto. Noção é o sentido literal dessa palavra, denotativo. Impacto é a influência do símbolo na aplicação. Os símbolos podem conter sinônimos, além de mais de um impacto/noção.
</p>

[Léxicos](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/L%C3%A9xico)

---

### Casos de uso e Especificação suplementar

<p align="justify">&emsp;&emsp;
Os casos de uso são divididos em 2 artefatos: Diagrama de casos de uso e Especificação de casos de uso. Ambos pertencem a uma abordagem de modelo tradicional chamada UML (Unified Modeling Language). Os casos de uso, também chamados de diagramas comportamentais, tem um foco específico nos requisitos funcionais. Ele é utilizado para descrever um conjunto de ações que um ou mais sistemas devem desempenhar com influência de um ou mais usuários externos a esse sistema. O sistema pode ser referido como o sujeito, enquanto o usuário é definido como ator.<br />
A especificação dos casos de uso busca esclarecer e detalhar maior o caso de uso, utilizando de linguagem natural. Essa especificação contém algumas abstrações necessárias, como por exemplo:
</p>

- Descrição -> Descrição do caso de uso
- Ator(es) -> Atores que participarão do caso de uso.
- Pré-condições -> Condições prévias que necessitam estar satisfeitas para o caso de uso ocorrer.
- Pós-condições -> Condições que devem estar realizadas após o caso de uso ocorrer.
- Fluxo principal -> Fluxo natural do caso de uso para alcançar sucesso.
- Fluxo alternativo -> Caminho alternativo que o caso de uso pode seguir para também alcançar sucesso.
- Fluxo de exceção -> Possível caminho que finalizará o caso de uso com exceção. Esses fluxos devem ser tratados.

<p align="justify">&emsp;&emsp;
Também existem os relacionamentos entre casos de uso:
</p>

- Include -> Quando um caso de uso deve ser realizado após um caso de uso prévio obter sucesso.
- Extend -> Quando um caso de uso pode ser realizado após um caso de uso prévio obter sucesso.

[Diagramas de Caso de Uso](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Diagramas-de-Caso-de-Uso)

[Especificações de Caso de Uso](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Especifica%C3%A7%C3%B5es-de-Caso-de-Uso)

---

<p align="justify">&emsp;&emsp;
A especificação suplementar é dada por um documento em linguagem que foca em especificar os requisitos não funcionais. Esse artefato é orientado pelo FURPS+: Functionality, Usability, Reliability, Performance, Supportability, plus: design constraints, implementation constraints, interface constraints, physical constraints.
</p>

[Especificação Suplementar](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Especifica%C3%A7%C3%A3o-Suplementar)

---

### User stories e backlog
<p align="justify">&emsp;&emsp;
Uma das formas mais clássicas de se conduzir o desenvolvimento do software, utilizando do princípio ágil, é através do SCRUM. No SCRUM, existem alguns artefatos produzidos que são de suma importância para o seu funcionamento. Dentre eles, temos o product backlog e o sprint backlog.
<br />
No product backlog, temos uma lista contendo todas as funcionalidades que o produto final deve ter. Ele é realizado através de um processo iterativo, que evolui de acordo com o projeto. Essa lista é definida pelo product Owner.
<br />
Já o sprint backlog é definido como uma lista parcial do product backlog, contendo funcionalidades priorizadas pelo product Owner. Os itens contidos nessas listas são especificados através das histórias de usuário (User stories). As histórias tem um forte foco no usuário final, podendo conter também critérios de aceitação. Essas histórias partem de épicas. Épicas são uma visão maior que uma história de usuário. As épicas normalmente são definidas através de um tema anteriormente dado. Desse modo, se define um tema, e a partir dele, são definidos épicas que englobem as necessidades de tal tema. Por fim, se quebra essa épica em várias funcionalidades, para assim criar as histórias de usuário.
</p>

* [Backlog do Produto](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Backlog-do-Produto)
* [Backlog da Sprint #1](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Backlog-da-Sprint-%231)
* [Backlog da Sprint #2](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Backlog-da-Sprint-%232)

### Goal-oriented Requirements Engineering
<p align="justify">&emsp;&emsp;
GORE(Goal-oriented Requirements Engineering) Trata-se de uma proposta de Engenharia de Requisitos que se orienta pela especificação de metas. É vantajoso utilizar metas, pois elas capturam, em diferentes níveis de abstração, os vários objetivos que o sistema em desenvolvimento precisa atingir. GORE preocupa-se com o uso das metas para elicitação, elaboração, estruturação, especificação, análise, negociação, documentação e modificação dos requisitos.
<br />
As metas podem ser divididas em hardgoals(metas) e softgoals(metas-flexíveis), onde os hardgoals representam um
objetivo que pode ou não ser atingido. Comporta-se
como uma variável booleana e os softgoals representam desejos que são relevantes para o sucesso do software, mas cuja elicitação não é tão simples, pois são subjetivos, abstratos, sendo difícil, por exemplo, dizer se foram ou não atingidos. Podem ter sido parcialmente atingidos.
</p>

### iStar
<p align="justify">&emsp;&emsp;
O iStar Trata-se de um framework conceitual para condução da Engenharia de Requisitos orientada às propriedades intencionais dos envolvidos. Esse modelo se baseia em dois outros modelos o modelo estratégico de dependências e o modelo de raciocíneo estratégico. O modelo de dependências demostra as dependencias entre os atores, recursos, tarefas, hardgoals e softgoals, O modelo de reciocíneo representa as metas(hardgoals e softgoals) e as decomposições delas.
<p />

[iStar](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/Diagramas-I*)

### NFR Framework
<p align="justify">&emsp;&emsp;
NFR(non-functional requirement) é um framework conceitual para condução da Engenharia de Requisitos orientada aos requisitos não funcionais, com uma extensão que apoia suposições para avaliação de satisfação das softgoals. Nesse modelo os softgoals são concidadãos de primeira ordem, esse modelo representa as relações entre eles e as operacionalizações bem como as decomposições dos mesmos.
<p />

[NFR Framework](https://github.com/RomeuCarvalhoAntunes/Requisitos-2017-2/wiki/NFR-Framework)
