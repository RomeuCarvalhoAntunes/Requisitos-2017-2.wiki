### Histórico de Revisões
| Data       | Versão | Descrição            | Autor             |
|:----------:|:------:|:--------------------:|:-----------------:|
| 24/09/2017 | 0.0    | Criação do documento | Lucas Henrique    |
| 24/09/2017 | 1.0    | Introdução, Finalidade, Escopo. Visão Geral     | Lucas Henrique    |
| 25/09/2017 | 1.1    | Usabilidade, Suportabilidade, Confiabilidade, Informações legais             | Romeu Antunes     |
| 26/09/2017 | 1.1    | Menores correções e  melhorias na definição de usabilidade | Lucas Henrique |
| 26/09/2017 | 1.2    | Revisão do documento | Victor Moura |
| 26/09/2017 | 1.3    | Revisão do documento | Lucas Henrique |
| 27/09/2017 | 1.4    | Revisão e preparação para apresentação | Vitor Falcão |
| 28/09/2017 | 1.4    | Revisão Geral | Romeu Antunes |

---
### Índice
[1. Introdução](#1-introdução)

[2. Usabilidade](#2-usabilidade)

[3. Confiabilidade](#3-confiabilidade)

[4. Desempenho](#4-desempenho)

[5. Suportabilidade](#5-suportabilidade)

[6. Restrições de Design](#6-restrições-de-design)

[7. Requisitos de Sistema](#7requisitos-de-sistema)

[8. Componentes Adquiridos](#8-componentes-adquiridos)

[9. Interfaces](#9-interfaces)

[10. Requisitos de Licenciamento](#10-requisitos-de-licenciamento)

[11. Informações Legais](#11-informações-legais)

[12. Padrões Aplicáveis](#12-padrões-aplicáveis)

------

### 1. Introdução 
<p align="justify"> Este documento tem como objetivo relatar os requisitos de sistema não cobertos pelo casos de uso. Esses requisitos são capturados com o auxílio do FURPS+:
</p>

- Funcionalidade 
- Usabilidade
- _Reliability_ (Confiabilidade)
- Performance
- Suportabilidade
- Adicionais: Restrições de design, requisitos de implementação, requisitos de interface e requisitos físicos.

#### 1.1 Finalidade
<p align="justify"> A finalidade deste documento é listar e caracterizar os requisitos não funcionais da plataforma de jogos Steam. Os requisitos funcionais são apresentados na Especificação de Casos de Uso.</p>
 
#### 1.2 Escopo 
<p align="justify">
O <i>software</i> Steam visa unificar a ideia de rede social, loja virtual e plataforma de jogos em uma só aplicação. Dessa forma, é possível oferecer um serviço que unifica, da forma mais adequada, ambientes que compõem um ecossistema de lazer para seus usuários.
</p>

#### 1.3 Visão Geral
<p align="justify">
Este documento contém uma breve introdução ao software Steam, levantando alguns pontos necessários para o entendimento do processo como um todo. Após isso, os requisitos não abordados em outros artefatos são apresentados e definidos formalmente para que sejam devidamente considerados na fase de desenvolvimento.
</p>

#### 1.4 Definições, Acrônimos e Abreviações
* <p align="justify">FURPS+ - Acrônimo para Funcionalidade, Usabilidade, _Reliability_ (Confiabilidade), Performance e Suportabilidade, o “+” do acrônimo engloba outros requisitos não-funcionais.


 
### 2. Usabilidade
#### 3.1 Mensagens de Erro. 
<p align="justify">
Se o usuário tentar realizar uma ação inválida ou falha, o sistema deverá exibir mensagens de erro com conteúdo suficiente para ajudá-lo a contornar o problema.
</p>

#### 3.2 Facilidade de Uso.
<p align="justify">
A aplicação deve ser intuitiva o suficiente para que possa ser utilizada sem nenhum tipo de treinamento. A interatividade da aplicação deve permitir que os usuários baixem e joguem ou utilizem aplicativos, facilitando o acesso a tais produtos visto que todos são vendidos online e não geram a necessidade de estoque, sendo fornecidos à pronta entrega. Além disso, qualquer outra funcionalidade da aplicação deve ser clara e objetiva, de modo que o usuário tenha uma curva de aprendizado mínima e uma experiência agradável desde o primeiro uso.
</p>

### 3. Confiabilidade
#### 3.1 Garantia de Armazenamento de Dados
<p align="justify">
A aplicação deve ser capaz de manter dados pessoais dos usuários, jogos e aplicações oferecidos na loja e dados de configurações feitas pelos usuários.
</p>

#### 3.2 Garantia de Confidencialidade de Dados
<p align="justify">
A aplicação deve manter o controle dos dados de cada usuário de tal forma que as informações privadas não estejam disponíveis para outros usuários.
</p>

#### 3.3 Garantia de Disponibilidade
<p align="justify">
O sistema deve permanecer disponível sempre que possível, tendo o mínimo de interrupções  possível para não prejudicar a experiência de usuário. Apenas problemas no servidor e manutenções podem interromper o fornecimento do serviço. Para o caso de manutenções imprevistas, as mesmas devem ser resolvidas o mais rápido possível.
</p>

### 4. Desempenho
<p align="justify">
A aplicação, sempre que executada em hardware adequado, não deve interferir de forma negativa na experiência do usuário durante o seu uso.
</p>

### 5. Suportabilidade
<p align="justify">
A aplicação deve funcionar nos sistemas operacionais: Windows XP ou superior, MacOS X 10.7 ou superior e Linux.
</p>

### 6. Restrições de Design
<p align="justify">
O design do sistema deverá estar em conformidade com os padrões pré-definidos pela empresa.
</p>

#### 6.1 Navegação web
A aplicação deverá possibilitar a navegação de páginas web para que haja interação direta com o site da Steam.


### 7. Requisitos de Sistema 
#### 7.1 Ajuda e de Documentação de Usuário On-line
<p align="justify">
Além do aplicativo geral, uma página de suporte ao usuário deverá ser mantida para eventuais dúvidas. Essa página deve cobrir dúvidas gerais sobre a aplicação e suas funcionalidades, além de um fórum exclusivo para cada jogo distribuído pela aplicação.
</p>

### 8. Componentes Adquiridos
Não especificado. Atentar para as licenças dos softwares adquiridos para este desenvolvimento.


### 9. Interfaces
<p align="justify">

</p>

#### 9.1 Interfaces de usuário
<p align="justify">
Terá uma interface gráfica que permita que o usuário realize todas as funcionalidades necessárias para o funcionamento da aplicação.
</p>

#### 9.2 Interfaces de hardware
<p align="justify">
O servidor da aplicação deverá ser capaz de manter uma conexão estável com todos os usuários da aplicação.
</p>

#### 9.3 Interfaces de software
<p align="justify">
A aplicação deverá ser construída em C++.
</p>

#### 9.4 Interfaces de comunicação
<p align="justify">
A comunicação entre os usuários da aplicação se dará através de um ambiente gráfico e interativo.
</p>

### 10. Requisitos de Licenciamento
<p align="justify">
Software com linceça exclusiva do proprietário. Neste caso a companhia <a href="http://www.valvesoftware.com/"> Valve </a>
</p>

### 11. Informações Legais
#### Copyright
<p align="justify">
© 2017 Valve Corporation. Todos os direitos reservados. Valve, o logótipo da Valve, Half-Life, o logótipo de Half-Life, o logótipo de Lambda, Steam, o logótipo do Steam, Team Fortress, o logótipo de Team Fortress, Opposing Force, Day of Defeat, o logótipo de Day of Defeat, Counter-Strike, o logótipo de Counter-Strike, Source, o logótipo de Source, Counter-Strike: Condition Zero, Portal, o logótipo de Portal, Dota, o logótipo de Dota 2 e Defense of the Ancients são marcas comerciais e/ou marcas comerciais registadas da Valve Corporation. Todas as outras marcas comerciais são propriedade dos respetivos titulares.
</p>

#### Política da Valve Referente a Vídeos
<p align="justify">
Incentivamos nossos usuários a fazer vídeos usando o conteúdo de jogos da Valve, como detonados e vídeos instrucionais ou filmes SFM. Não temos problemas em publicar esses vídeos em nosso site, YouTube ou serviços semelhantes de compartilhamento de vídeos. Não temos problemas com o uso dos recursos de nossos jogos (ex.: voz, música, itens) e sua distribuição separada.
</p>
<p align="justify">
O uso de nosso conteúdo em vídeos deve ser não comercial. Com isso, queremos dizer que você não pode cobrar para que os usuários assistam ou acessem seus vídeos. Você também não pode vender nem licenciar seus vídeos a terceiros em troca de pagamento de qualquer espécie.
</p>
<p align="justify">
Você tem a liberdade de monetizar seus vídeos por meio do programa de parcerias do YouTube e de programas semelhantes em outros sites de compartilhamento de vídeos. Não peça que escrevamos para o YouTube e que digamos que não temos problemas com a publicação de um vídeo específico que usa conteúdo da Valve. Não é possível responder a todas as solicitações desse tipo. Indique-os para esta página.
</p>
<p align="justify">
É claro que esta política se aplica somente ao conteúdo da Valve. Se você incluir o conteúdo de outra pessoa em seu vídeo, como música, terá que obter permissão de seu proprietário. 
</p>

#### Avisos Legais de Terceiros
<p align="justify">
O Steam e outros produtos da Valve distribuídos pelo Steam utilizam alguns materiais de terceiros que exigem notificações sobre os seus termos de licenciamento. 
Podes encontrar uma lista destas notificações no ficheiro ThirdPartyLegalNotices.doc, distribuído com o cliente Steam e/ou um produto específico da Valve. Nas situações em que os termos de licenciamento exigirem que a Valve disponibilize o código-fonte para redistribuição, o código pode ser encontrado aqui.
</p>

#### Alegações de Violação dos Direitos Autorais
<p align="justify">
A Valve respeita os direitos de propriedade intelectual de terceiros, e nós pedimos a todos os utilizadores dos nossos serviços e sites de internet que procedam da mesma forma. Se o utilizador achar que o seu trabalho foi reproduzido num dos nossos serviços ou sites de internet de maneira que constitua violação de direitos autorais, o utilizador pode notificar a Valve através desta página.

O utilizador pode obter mais informações sobre a lei de direitos autorais dos EUA no Departamento de Direitos Autorais dos Estados Unidos http://lcweb.loc.gov/copyright/ 
</p>

### 12. Padrões Aplicáveis
<p align="justify">
Não há
</p>
