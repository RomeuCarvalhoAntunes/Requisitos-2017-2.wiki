### Histórico de Revisões

| Data       | Versão | Descrição            | Autor             |
|:----------:|:------:|:--------------------:|:-----------------:|
| 03/11/2017 | 1.0 | Criação do Documento | Romeu Antunes | 
| 08/11/2017 | 2.0 | Implementação do Documento | Vitor Falcão |
| 08/11/2017 | 2.1 | Adição da imagem de Loop da Análise | Vitor Falcão | 
| 08/11/2017 | 2.2 | Criação do Histórico de Revisões | Romeu Antunes |  
---
## Análise

<p align="justify"> &emsp;&emsp;  
Na análise nós teremos algumas etapas a serem estudadas como:
</p>

- Identificação de partes
- Verificação
- Validação
- Teste

<p align="justify"> &emsp;&emsp;
Fundamentalmente a análise foca em verificação e validação, só fazendo sentido analisar algo quando temos uma representação dela. É interessante dizer que da mesma maneira que a análise faz a identificação de partes, a validação, a verificação, etc, ela também depende de pontos de vista.
</p>

### Loop da Análise
<p align="justify"> &emsp;&emsp;
É trivial chegar a conclusão de que para se ter uma boa análise dos requisitosé fundamental que no passado tenha acontecido uma coleta de fatos de alta efetividade, ou seja, bem sucedida, além de um bom processo de comunicação tenha sido desenvolvido.
</p>

![](https://i.imgur.com/9ApP2nI.png)

<p align="justify"> &emsp;&emsp;
Podemos ver na imagem como a comunicação e a coleta de fatos faz parte ativamente da análise, ao final vemos se está tudo certo, se estiver temos um modelo que vem a nos ser útil, caso contrário temos que refinar ele e fazer uma outra investigação no nosso universo de informações.
</p>

### Coleta de Fatos e Comunicação

<p align="justify"> &emsp;&emsp;
Já temos uma boa noção intuitiva de como a coleta acontece, é simples e já foi abordado em outros módulos. Basicamente temos algumas maneiras de extrair informação, citando apenas alguns para exemplificar:
</p>

- Leitura de Documentos
- Entrevistas
- Reuniões
- Participação ativa dos atores

<p align="justify"> &emsp;&emsp;
O mesmo vai se aplicar para a comunicação, algun exemplos aqui também:
</p>

- Apresentação
- Linguagem
- Nível de abstração
- Retroalimentação

<p align="justify"> &emsp;&emsp;
Lembrando que ambos foram abordados anteriormente, a coleta de fatos sendo essencial na elicitação, a comunicação com grande influência na pré-rastreabilidade.
</p>

### Identificação de Partes

<p align="justify"> &emsp;&emsp;
Intuitivamente já sabemos o que essa parte se trata: identificar partes do modelo. Isso vem a ser de extrema relevância e tem um relacionamento muito estrito com a modelagem e a elicitação. O motivo dela é óbvio, quanto mais podemos modularizar um sistema complexo mais fácil vai se tornar qualquer tipo de análise em cima dele.
</p>

<p align="justify"> &emsp;&emsp;
Ainda dentro deste assunto é importante mencionar que separar em partes apenas não é suficiente, precisamos ter os elos de ligações entre as partes que separamos e o universo de informações. Isso entra no conceito de rastreabilidade, mais especificamente a pré-rastreabilidade.
</p>

<b> Em resumo: </b>

1. Análise dos requisitos
2. Modelagem
3. Particinamento (Identificação de partes)

### Verificação

<p align="justify"> &emsp;&emsp;
Se optarmos por uma definição mais rígida, verificação entre modelos NÃO demanda intervenção humana, sendo feita via software. No entanto, vamos considerar verificação como uma análise de modelos sem que haja direta comparação com o Universo de Informações, sendo essa análise uma tarefa desempenhada tanto por seres humanos como por software, segundo regras bem definidas.
</p>

<p align="justify"> &emsp;&emsp;
<b> Em resumo: </b>
Tem algo errado no nosso modelo em termos de notação, processo, procedimentos? O modelo está de acordo com o que se espera dele? Portanto, esta parte só interessa aos engenheiros de software, não tendo necessidade do envolvimento dos clientes.
</p>

<p align="justify"> &emsp;&emsp;
Vamos ter várias maneiras de se verificar um software, destacando algumas:
</p>

- Inspeções
- Uso de estratégias formais
- Reutilização de domínios

### Validação

<p align="justify"> &emsp;&emsp;
A validação tem um contraste importante em relação à verificação pois nela se torna necessário o envolvilmento do cliente já que ela gira em torno de uma aprovação dele quanto aos requisitos.
</p>

<p align="justify"> &emsp;&emsp;
É possível que o modelo tenha sido feito seguindo perfeitamente tudo que foi elicitado anteriormente e no final não seja o que o cliente queria, não atendendo os desejos/expectativas dele.
</p>

<p align="justify"> &emsp;&emsp;
Estratégias de validação que se destacam:
</p>

- Comprovação Informal
- Prototipagem
- Baseada em Ponto de Vista

### Teste de Software

<p align="justify"> &emsp;&emsp;
Esta é uma parte que com o incremento da utilização das metodologias ágeis no dia a dia dos engenheiros de software o início dos testes se torna cada vez mais cedo. Nas primeiras iterações idealmente já é possível e necessário ter eles.
</p>

<p align="justify"> &emsp;&emsp;
Basicamente os testes seriam a entrada de dados definidos juntos com uma saída esperada significando um caso de teste.
</p>

<p align="justify"> &emsp;&emsp;
Um bom teste de software vai seguir alguns pontos importantes:
</p>

- Ter alta probabilidade de encontrar um erro
- Não ser redundante
- Não ser nem muito simples e nem muito complexo

<p align="justify"> &emsp;&emsp;
Vale ressaltar que existem diferentes tipos de teste: teste de aceitação, unitário, de sistema, etc.
</p>
