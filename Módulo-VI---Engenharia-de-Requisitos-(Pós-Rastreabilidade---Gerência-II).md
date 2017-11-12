### Histórico de Revisões
| Data       | Versão | Descrição            | Autor             |
|:----------:|:------:|:--------------------:|:-----------------:|
| 03/11/2017 | 1.0 | Criação do Documento | Romeu Antunes |
| 10/11/2017 | 1.1 | Implementação do Documento | Vitor Falcão |
| 12/11/2017 | 1.2 | Finalização e Formatação | Vitor Falcão |
| 12/11/2017 | 1.3 | Melhoria da Formatação | Vitor Falcão |

---

## Pós-rastreabilidade
<p align="justify"> &emsp;&emsp;  
Já temos noção de pré-rastreabilidade que envolve o plano de negócios e alguns outros documentos, já a pós-rastreabilidade vai entrar os documentos de requisitos juntos com os artefatos de desenho e a implementação.
</p>

<p align="justify"> &emsp;&emsp;  
Vamos destacar os quatro tipos de rastrabilidade:
</p>

- Backward-from
  - A partir dos requisitos ligamos eles às fontes de informação.
- Backward-to
  - Ligamos os artefatos de desenho e implementação aos requisitos.
- Forward-to
  - Ligamos documentos obtidos na fase de elicitação aos requisitos.
- Forward-from
  - Ligamos requisitos aos artefatos de desenho e implementação.

<p align="justify"> &emsp;&emsp;  
É extremamente importante destacar que <b style="color:red">requisitos não são efetivamente gerenciados sem rastreabilidade </b>
</p>

<p align="justify"> &emsp;&emsp;  
Pessoas da área defendem que o percentual de mudançcas nos requisitos ocorridas entre o início do projeto e quando ele é colocado em produção é de 50%.
</p>

<p align="justify"> &emsp;&emsp;  
As fontes geradoras de mudanças são os <i>stakeholders</i>, aqueles interessados no projeto, por diversos motivos como um muito abordado que é o cliente não ter certeza do que quer em seu próprio projeto no início.
</p>

<p align="justify"> &emsp;&emsp;  
Por causa do fato de haver tantas mudanças nos próprios requisitos até em projetos considerados estáveis o modelo cascata é tão criticado por causa da sua falta de flexibilidade em caso de mudanças se tornarem necessárias.
</p>

<p align="justify"> &emsp;&emsp;  
É sempre bom deixar claro que a rastreabilidade não é apenas um fator auxiliador na gerência de requisitos mas também na gerência de qualidade do <i>software</i>.
</p>

---

### Tipos de Elos de Rastreabilidade

<p align="justify"> &emsp;&emsp;  
Vamos apresentar dois meta-modelos:
</p>

- de Ramesh & Jake
- de Toranzo

#### Meta-modelo de Ramesh & Jake
- Fontes: documentos que remetem à origem dos requisitos (normas, padrões, legislação pertinente, atas de reuniões e outros).
- Interessados: pessoas envolvidas no processo de requisitos, e que possuem algum grau de interesse na rastreabilidade, e
- Entidades: aspectos conceituais relacionados ao produto ou a artefatos gerados no processo de desenvolvimento.

#### Meta-modelo de Torenzo
<p align="justify"> &emsp;&emsp;  
As informações a serem rastreadas devem ser classificadas em quatro níveis:
</p>

- Ambiental: informações oriundas do contexto no qual a organização está inserida;
- Organizacional: informações pertencentes à organização (missão, objetivos e estratégias);
- Gerencial: informações que auxiliam a gerência do projeto, e
- Desenvolvimento: informações associadas aos diversos artefatos gerados ao longo do processo de desenvolvimento (artefatos de requisitos, diagramas, códigos, casos de teste e outros).

<p align="justify"> &emsp;&emsp;  
Os principais elos de rastreabilidade são:
</p>

- Satisfação: classe origem tem dependência de satisfação com a classe destino.
- Recurso: classe origem tem dependência de recurso com a classe destino.
- Responsabilidade: registra a participação, responsabilidade e ação de pessoas sobre artefatos.
- Representação: captura a representação ou modelagem dos requisitos em outras linguagens.
- Alocado: classe origem está relacionada à classe destino, que representa um subsistema.
- Agregação: indica “composição” de elementos.

---

### Suportes à Rastreabilidade
#### Matrizes de Rastreabilidade
<p align="justify"> &emsp;&emsp;  
Vamos ter algumas ferramentas para nos auxiliar na pós-rastreabilidade, mas utilizamos a que tem maior uso e que as pessoas costumam preferir: a matriz de rastreabilidade. A matriz em si é fácil de ser feita pelos inúmeros <i>softwares</i> de planilha que existem, além disso ela pode se tornar o quão complexa for necessária criando os elos do requisito com os casos de uso, os elementos de <i>design</i>, os casos de teste, os <i>stakeholders</i>, a atividade de elicitação, os documentos fonte de informações, etc. Destes é importante dizer que uma boa matriz de rastreabilidade vai manter os elos com os casos de teste da implementação.
</p>

#### EAP
<p align="justify"> &emsp;&emsp;
Algumas pessoas preferem o EAP como usado na matéria de GPP. A Estrutura Analítica do Projeto vem a ser um pouco mais complexa a primeira vista porém pode vir a ser de grande utilidade se for bem construído.
</p>

---

### Considerações Finais e Conclusão
<p align="justify"> &emsp;&emsp;
Um requisito vai ser rastreável se for possível seguir os elos definidos até achar sua origem, da mesma maneira você partir da fonte de informações e achar todos requisitos relacionados a ela, interessante mencionar que o I* e o NFR atendem a estas expectativas.
</p>

<p align="justify"> &emsp;&emsp;
É importante mencionar como uma consideração final que os elos são basicamente a pós-rastreabilidade e logo é de extrema importância manter a evolução deles da mesma maneira seguir algumas heurísticas como por exemplo a de registrar todos os tipos de elos que serão registrados, entidades a serem rastreadas, fazer a verificação como garantia de que tudo esteja sendo registrado, etc.
</p>
