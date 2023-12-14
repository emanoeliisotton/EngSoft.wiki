# UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ - UNOCHAPECÓ
# ESCOLA POLITÉCNICA

***

# Sistema de gestão de estoque para centros de saúde - GECES

***

### Equipe (engenheiro e desenvolvedores):  

***

**Emanoeli Trindade Isotton**

***

### Chapecó, 15 de outubro de 2023



## 1. Introdução 

***

### 1.1 Resumo do Projeto (Descrição textual)

***

**1.1.1 Descrição textual**

Ao acessar o sistema sua primeira tela é a tela de login solicitando usuário e senha válidos que já vem cadastros no banco de dados. Ao acessar o sistema com o usuário desejado, será possível visualizar as telas na qual o mesmo possui permissões pré definidas no sistema pelo usuário administrador. O usuário irá acessar a aba ‘Estoque’ e após, acessar a aba ‘Compras’. O mesmo inicia a criação de uma nova compra, preenchendo os campos requisitados e os itens aos quais deseja realizar a compra, após o usuário deve finalizar a compra e a nota de compra é enviada ao fornecedor ao qual faz então o registro da compra e o envio dos itens à unidade de saúde que fez a solicitação. Ao receber na unidade de saúde os itens, o almoxarife faz a conferência dos itens recebidos e então finaliza a compra, informando que todos os itens estão corretos.

**1.1.2 Caracteristicas gerais do Sistema de gestão de estoque para centros de saúde - GECES**

***

O principal objetivo deste sistema é permitir uma interação facilitada entre o almoxarife do estabelecimento de saúde e os fornecedores de materiais, automatizando o fluxo de trabalho e reduzindo erros. Os objetivos específicos incluem:

1. Facilitar a solicitação de compra de materiais por parte do almoxarife do estabelecimento de saúde.
2. Permitir que os fornecedores recebam e processem as solicitações de compra de materiais.
3. Rastrear o status das solicitações de compra em tempo real.
4. Automatizar o processo de separação e envio de materiais por parte dos fornecedores.
5. Simplificar a conferência de materiais no estabelecimento de saúde ao recebê-los.
6. Garantir a precisão e integridade dos registros relacionados aos materiais recebidos.
7. Fornecer relatórios e análises para ajudar na tomada de decisões relacionadas à gestão de materiais.

O sistema de gestão de solicitação e recebimento de materiais em estabelecimentos de saúde oferece uma variedade de funcionalidades para atender às necessidades dos usuários. Alguns dos recursos-chave incluem:

**Para o Almoxarife:**

- **Solicitação de Compra:** Permite ao almoxarife criar solicitações de compra para os materiais necessários, especificando quantidades e outros detalhes relevantes.
- **Acompanhamento em Tempo Real:** Fornece informações em tempo real sobre o status das solicitações de compra.
- **Conferência de Materiais:** Facilita a verificação dos materiais recebidos e a atualização do status no sistema.
- **Relatórios e Histórico:** Permite ao almoxarife acessar relatórios detalhados e um histórico das solicitações de compra.

**Para o Fornecedor:**

- **Recebimento de Solicitações:** Os fornecedores recebem as solicitações de compra e podem processá-las por meio do sistema.
- **Separação e Envio de Materiais:** Permite que os fornecedores selecionem, embalem e enviem os materiais solicitados.
- **Notificações em Tempo Real:** Recebe notificações sobre atualizações no status das solicitações.
- **Relatórios de Desempenho:** Fornece dados sobre o desempenho das entregas e pedidos atendidos.

### 1.2 Plataforma de desenvolvimento (O equipamento dos desenvolvedores e ferramentas de software)
***

Nesta seção, discutiremos a plataforma de desenvolvimento necessária para trabalhar no sistema. Isso inclui os equipamentos dos desenvolvedores e as ferramentas de software necessárias para contribuir para o projeto.

**1.2.1 Equipamentos dos Desenvolvedores**

Para colaborar efetivamente no desenvolvimento do sistema, os desenvolvedores devem ter acesso a hardware adequado. Recomenda-se o seguinte conjunto de equipamentos:

1. **Computador Pessoal**: Um computador pessoal (PC) ou laptop é essencial para o desenvolvimento. Ele deve ser capaz de executar as ferramentas de desenvolvimento e proporcionar um ambiente de trabalho confortável.

2. **Conexão à Internet**: É necessário ter uma conexão à Internet estável para clonar o repositório, baixar dependências e colaborar com a equipe de desenvolvimento.

3. **Navegador da Web**: Um navegador da web moderno, como Google Chrome, Mozilla Firefox ou Safari, é necessário para testar o sistema e verificar sua compatibilidade.

4. **Sistema Operacional**: O sistema é baseado em PHP e MySQL e é compatível com uma variedade de sistemas operacionais, incluindo Windows, macOS e Linux. Certifique-se de ter um sistema operacional compatível.

**1.2.2 Ferramentas de Software**

O desenvolvimento do sistema requer a instalação de várias ferramentas de software e tecnologias. Aqui estão as principais ferramentas necessárias:

1. **Servidor Web**: Você precisará de um servidor web para executar o sistema localmente. 

2. **PHP**: O sistema é escrito em PHP, portanto, é necessário ter o PHP instalado no seu servidor. Recomenda-se usar a versão 7.x ou superior.

3. **MySQL**: O banco de dados é alimentado pelo MySQL. Certifique-se de ter o MySQL instalado e configurado com as credenciais apropriadas no arquivo de configuração do sistema.

4. **Git**: O controle de versão é gerenciado usando o Git. Certifique-se de ter o Git instalado para clonar o repositório, fazer contribuições e acompanhar as atualizações.

5. **Ambiente de Desenvolvimento Integrado (IDE)**: Embora você possa usar um editor de texto simples, recomenda-se o uso de um IDE para PHP, como o Visual Studio Code, PHPStorm ou NetBeans, para facilitar o desenvolvimento.

6. **Gerenciador de Dependências**: O sistema pode depender de bibliotecas e componentes externos. Use um gerenciador de dependências, como o Composer, para instalar e gerenciar essas dependências automaticamente.

7. **Navegador da Web para Testes**: Tenha um navegador da web moderno instalado para testar o sistema e verificar a experiência do usuário.

**1.2.3 Configuração do Ambiente de Desenvolvimento**

Após instalar as ferramentas e configurar o ambiente de desenvolvimento, você pode clonar o repositório do projeto e começar a colaborar. Certifique-se de seguir as instruções de instalação no README do projeto para configurar o sistema localmente e iniciar o desenvolvimento.

Lembre-se de manter seu ambiente de desenvolvimento atualizado, acompanhar as dependências do projeto e colaborar de acordo com as diretrizes da equipe de desenvolvimento. Isso garantirá uma experiência de desenvolvimento suave e produtiva.

**1.2.4 Suporte e Dúvidas**

Se você encontrar problemas com a configuração do ambiente de desenvolvimento ou tiver dúvidas específicas sobre as ferramentas de desenvolvimento, não hesite em entrar em contato com a equipe de desenvolvimento ou utilizar os canais de suporte disponíveis para obter ajuda.

### 1.3 Plataforma de operação (O equipamento do cliente/usuário do sistema)

***

A plataforma de operação refere-se ao ambiente em que o sistema ou aplicativo é executado no equipamento do cliente ou usuário. Para o sistema de controle estoque definido anteriormente, inicialmente o sistema será disponibilizado apenas em servidores WEB.

**Operação para Servidores Web:**
Hardware: Servidores em nuvem. Sistema Operacional: Linux Ubuntu Server. Servidor Web: Nginx, Apache. Banco de Dados: MySQL. Linguagens de Programação: PHP, JavaScript. Frameworks e Bibliotecas: Zend (Python), Node.js (JavaScript). A plataforma de operação deve ser suficiente para atender a uma variedade de dispositivos, garantindo a acessibilidade e a usabilidade do sistema para o maior número possível de usuários.

### 1.4 Definições e siglas (quaisquer siglas utilizadas no domínio, do vocabulário do usuário)

***

- Não se aplica.

### 1.5 Perspectiva do produto

***
#### 1.5.1 Modos de operação (Meios de acesso ao sistema/Arquitetura do sistema)

***

O Sistema de gestão de estoque para centros de saúde opera principalmente como uma aplicação baseada em navegador web. Esta abordagem oferece flexibilidade e acessibilidade a partir de diferentes dispositivos com acesso à internet. Abaixo, detalhamos o modo de operação baseado em navegador web.

**Acesso via Navegador Web**

Os clientes/usuários podem acessar o sistema por meio de um navegador da web padrão em qualquer dispositivo compatível com uma conexão à Internet. As principais características deste modo de operação incluem:

1. **Multiplataforma**: O sistema é compatível com diversos sistemas operacionais, incluindo Windows, macOS, Linux, iOS e Android.

2. **Navegadores Compatíveis**: O sistema é projetado para funcionar com uma variedade de navegadores da web modernos, como Google Chrome, Mozilla Firefox, Safari e Microsoft Edge.

3. **Interface de Usuário Amigável**: A interface de usuário é otimizada para proporcionar uma experiência intuitiva e eficaz, independentemente do tamanho da tela do dispositivo utilizado.

4. **Acesso Seguro**: Os usuários acessam o sistema por meio de autenticação segura, garantindo a proteção de dados e informações sensíveis.

5. **Atualizações Contínuas**: O sistema pode ser atualizado de forma transparente e regular para fornecer novas funcionalidades e melhorias de segurança.

O modo de operação baseado em navegador web é uma abordagem eficaz para garantir que os clientes/usuários tenham acesso ao sistema de forma conveniente, segura e flexível. Ele atende às demandas de acessibilidade, escalabilidade e compatibilidade cruzada.

### 1.6 Funções do Produto

***

Nesta seção, descreveremos as funções do produto, ou seja, as principais capacidades e características que o Sistema de Gestão de Solicitação e Recebimento de Materiais em Estabelecimentos de Saúde deve oferecer. Cada função será detalhada por meio de requisitos específicos, identificados como R1.1, R1.2, etc.

**R1.1 - Solicitação de Compra de Materiais**

**Descrição**: O sistema deve permitir que o almoxarife do estabelecimento de saúde crie solicitações de compra de materiais necessários, fornecendo detalhes, como nome do material, quantidade, descrição e prioridade.

**R1.2 - Gerenciamento de Solicitações de Compra**

**Descrição**: O sistema deve ser capaz de gerenciar as solicitações de compra de forma eficiente, permitindo que os almoxarifes visualizem, editem, cancelem ou acompanhem o status de suas solicitações em tempo real.

**R1.3 - Recebimento de Solicitações pelos Fornecedores**

**Descrição**: Os fornecedores devem receber as solicitações de compra dos almoxarifes por meio do sistema. Eles devem ser capazes de visualizar todas as solicitações pendentes e aceitar ou recusar os pedidos.

**R1.4 - Separação e Envio de Materiais pelos Fornecedores**

**Descrição**: Os fornecedores devem ser capazes de separar os itens solicitados, empacotá-los adequadamente e enviá-los para o estabelecimento de saúde de acordo com as solicitações de compra aceitas.

**R1.5 - Rastreamento em Tempo Real**

**Descrição**: O sistema deve oferecer rastreamento em tempo real das solicitações de compra, permitindo que os almoxarifes e os fornecedores saibam o status atual das solicitações, desde a criação até o recebimento.

**R1.6 - Conferência de Materiais**

**Descrição**: Após o recebimento dos materiais, o estabelecimento de saúde deve ser capaz de conferir os itens no sistema, indicando quais itens foram recebidos corretamente e quais estão em falta. Isso atualizará o status da solicitação.

**R1.7 - Relatórios e Análises**

**Descrição**: O sistema deve gerar relatórios detalhados sobre as solicitações de compra, o desempenho dos fornecedores, os materiais mais frequentemente solicitados e outras métricas úteis. Esses relatórios ajudarão na tomada de decisões e no gerenciamento de materiais.

**R1.8 - Notificações e Comunicação**

**Descrição**: O sistema deve permitir a comunicação eficaz entre os almoxarifes e os fornecedores por meio de notificações automatizadas e mensagens internas no sistema. Isso garantirá uma colaboração eficiente.

**R1.9 - Segurança e Autenticação**

**Descrição**: O sistema deve garantir a segurança dos dados e informações confidenciais. Os usuários devem ser autenticados de forma segura e ter acesso somente às funções relevantes às suas atribuições.

**R1.11 - Personalização**

**Descrição**: O sistema deve permitir a personalização das preferências e configurações dos usuários, como notificações, idioma e layout.

### 1.7 Características dos Usuários
***

O Sistema de Gestão de Solicitação e Recebimento de Materiais em Estabelecimentos de Saúde é projetado para atender a uma variedade de usuários com diferentes níveis de formação e especializações. A seguir, descreveremos as principais características dos usuários que interagem com o sistema:

1. **Almoxarifes**:
   - **Formação**: A formação dos almoxarifes pode variar, indo desde profissionais com ensino médio até aqueles com formação técnica ou superior em áreas relacionadas à gestão de materiais e logística.
   - **Especializações**: Almoxarifes podem possuir especializações em áreas como administração de materiais, gestão de estoque ou logística hospitalar.
   - **Experiência**: Muitos almoxarifes têm experiência prévia na gestão de materiais em estabelecimentos de saúde.
   - **Funções**: Os almoxarifes são responsáveis pela criação, gerenciamento e rastreamento de solicitações de compra de materiais no sistema. Eles também realizam a conferência dos materiais recebidos.

2. **Fornecedores**:
   - **Formação**: Os fornecedores podem incluir equipes de logística e atendimento ao cliente com formação variada, desde ensino médio até especializações em áreas relacionadas ao fornecimento de materiais de saúde.
   - **Especializações**: Muitos fornecedores têm experiência em gerenciamento de estoque e logística de materiais médicos.
   - **Experiência**: Fornecedores geralmente possuem experiência na entrega de materiais de saúde para estabelecimentos de saúde.
   - **Funções**: Os fornecedores recebem, processam, separam e enviam os materiais solicitados pelos almoxarifes. Eles atualizam o status das solicitações no sistema.

3. **Administradores do Sistema**:
   - **Formação**: Administradores do sistema geralmente possuem formação técnica ou superior em tecnologia da informação ou administração.
   - **Especializações**: Eles podem ter experiência em administração de sistemas, segurança da informação e gerenciamento de bases de dados.
   - **Experiência**: Administradores do sistema têm conhecimento técnico avançado em manutenção e gerenciamento de sistemas de software.
   - **Funções**: Administradores do sistema são responsáveis pela manutenção, segurança e atualizações do sistema, além de gerenciar contas de usuários e fornecer suporte técnico.

4. **Usuários Finais**:
   - **Formação**: Usuários finais incluem profissionais de saúde, como médicos, enfermeiros, técnicos de laboratório e outros funcionários que não têm uma especialização em gestão de materiais.
   - **Especializações**: Os usuários finais se especializam em áreas médicas e de saúde específicas.
   - **Experiência**: Eles têm experiência em suas respectivas áreas de atuação no estabelecimento de saúde.
   - **Funções**: Os usuários finais podem criar solicitações de compra de materiais de acordo com as necessidades de suas unidades e departamentos.

O sistema é projetado levando em consideração a diversidade de conhecimento, experiência e especializações dos usuários. A interface de usuário é intuitiva e amigável, facilitando o uso por parte de pessoas com diferentes níveis de formação. Além disso, recursos de treinamento e documentação são fornecidos para auxiliar os usuários na utilização eficaz do sistema.

### 1.8 Restrições (Lei Geral de proteção de dados, etc...)

***

- Não se aplica.

### 1.9 Hipóteses de trabalho (Sistema operacional, versão de ferramentas de software, licenças de bibliotecas e de sub-sistemas)
***
- Não se aplica.

## 2 Requisitos específicos

***
### 2.1 Interfaces externas
***
#### 2.1.1 Visão geral (Tipos de interface, relatórios, gráficos, dashboards)
***
- Em planejamento.

#### 2.1.2 Requisitos para interfaces gráficas de usuário (mokups/wireframes)
***
- Em planejamento.

### 2.2 Requisitos funcionais

***

#### 2.2.1 Diagramas de casos de uso (Modelo UML de Casos de Uso)

***

**DESCRIÇÃO TEXTUAL DOS CASOS DE USO (Ver: 1.1.1 Descrição Textual.)** SISTEMA DE GESTÃO DE ESTOQUE EM CENTROS DE SAÚDE: Ao acessar o sistema sua primeira tela é a tela de login solicitando usuário e senha válidos que já vem cadastros no banco de dados. Ao acessar o sistema com o usuário desejado, será possível visualizar as telas na qual o mesmo possui permissões pré definidas no sistema pelo usuário administrador. O usuário irá acessar a aba ‘Estoque’ e após, acessar a aba ‘Compras’. O mesmo inicia a criação de uma nova compra, preenchendo os campos requisitados e os itens aos quais deseja realizar a compra, após o usuário deve finalizar a compra e a nota de compra é enviada ao fornecedor ao qual faz então o registro da compra e o envio dos itens à unidade de saúde que fez a solicitação. Ao receber na unidade de saúde os itens, o almoxarife faz a conferência dos itens recebidos e então finaliza a compra, informando que todos os itens estão corretos.

![](https://github.com/emanoeliisotton/EngSoft/blob/main/Diagrama%20UML.png)
```
@startuml
top to bottom direction
!define BACKGROUND_COLOR white 
skinparam backgroundColor BACKGROUND_COLOR
actor Almoxarife as Almox                                                #black;line:black;line.bold;text:black 
actor Fornecedor as Forn                                                 #black;line:black;line.bold;text:black
rectangle "SISTEMA DE GESTÃO DE ESTOQUE EM CENTROS DE SAÚDE" as Sistema  #white;line:black;line.bold;text:black; { 
usecase "Acessar a tela de compras" as Comp                              #lightblue;line:blue;line.bold;text:blue 
usecase "Criar a nova compra" as Criar                                   #lightblue;line:blue;line.bold;text:blue 
usecase "Incluir os itens desejados" as Itens                            #lightblue;line:blue;line.bold;text:blue 
usecase "Finalizar a compra" as Finalizar                              #lightblue;line:blue;line.bold;text:blue 
usecase "Enviar compra ao fornecedor" as EnvComp                       #lightblue;line:blue;line.bold;text:blue 
usecase "Aguardar entrega" as Ent                                      #lightblue;line:blue;line.bold;text:blue 
usecase "Receber a solicitação da compra" as RecComp                   #lightblue;line:blue;line.bold;text:blue 
usecase "Separar os itens" as Separar                                  #lightblue;line:blue;line.bold;text:blue 
usecase "Enviar os itens" as Enviar                                    #lightblue;line:blue;line.bold;text:blue 
usecase "Receber os itens" as Rec                                      #lightblue;line:blue;line.bold;text:blue 
usecase "Conferir os itens" as Conf                                    #lightblue;line:blue;line.bold;text:blue  
} 
Almox -left- Comp                         #blue;line:blue;line.bold;text:blue  
Almox -- Criar                            #blue;line:blue;line.bold;text:blue  
Almox -- Itens                            #blue;line:blue;line.bold;text:blue  
Almox -- EnvComp                          #blue;line:blue;line.bold;text:blue  
Almox -- Ent                              #blue;line:blue;line.bold;text:blue  
Forn -left- EnvComp                       #blue;line:blue;line.bold;text:blue  
Forn -left- RecComp                       #blue;line:blue;line.bold;text:blue  
Forn -left- Separar                       #blue;line:blue;line.bold;text:blue  
Forn -left- Enviar                        #blue;line:blue;line.bold;text:blue  
Almox -- Rec                              #blue;line:blue;line.bold;text:blue  
Almox -- Conf                             #blue;line:blue;line.bold;text:blue  
Almox -- Finalizar                        #blue;line:blue;line.bold;text:blue  
Comp ..> Criar                            #red;line:red;text:red 
Criar ..> Itens                           #red;line:red;text:red  
Itens <.. EnvComp                         #red;line:red;text:red : <<include>>  
RecComp ..> Separar                       #red;line:red;text:red 
Separar <.. Enviar                        #red;line:red;text:red : <<include>>  
Rec ..> Conf                              #red;line:red;text:red 
Conf ..> Finalizar                        #red;line:red;text:red  
@enduml 
```

#### 2.2.2 Fluxos dos casos de uso (Casos de Uso Expandidos e Diagramas de Atividades)

***

##### 2.2.2.1 Caso de Uso expandido "Solicitar compra":

***

**Caso 1**

Caso de Uso: Solicitar compra.

Atores: Almoxarife.

Propósito: Registrar uma solicitação de medicamentos.

Descrição: O almoxarife cria uma compra no sistema, insere os itens desejados e envia a compra para o fornecedor.

Tipo: Primário, essencial.

Referência (as funções básicas): R1.1, R1.2, R1.5, R1.7, R1.8, R1.9.

Sequências Típicas de Eventos:
|                 Ação do Ator                        |               Resposta do Sistema             |
| --------------------------------------------------  | --------------------------------------------- |
| 1 - Acessar o sistema e a tela de compra            | _                                             |
| 2 - Criar um nova compra                            | _                                             | 
| 3 - Inserir itens desejados                         | _                                             |
| 4 - Enviar pedido compra                            | 5 - O sistema gera um impresso da solicitação |
| Exceções:                                                                                           |
| 6 - No passo 2 e 4 o almoxarife desiste do pedido.  | _                                             |
| 7 - No passo 3 o usuário apaga um item inserido.    | _                                             |
| 8 - No passo 4 o usuário não envia a compra.        | _                                             |
| 9 - No passo 3 o usuário apaga todos os itens       | _                                             |
| 10 - No passo 4 o usuário envia a compra em branco  | 11 - Informa a necessidade de iserção do item |

##### 2.2.2.2 Modelagem com o diagrama de Atividades UML do Caso de Uso expandido Solicitar Compra, Item 2.2.2.1:


***

![](https://github.com/emanoeliisotton/EngSoft/blob/main/expandedusecase1.png)

```
@startuml
!theme cloudscape-design
<style>
activityDiagram {
  FontName arial
  FontSize 18
  diamond {
    BackgroundColor #007FFF
    FontColor White
    FontName arial
    FontSize 25
  }
  arrow {
    FontColor #FF0000
    FontName arial
    FontSize 15
  }
  partition {
    FontSize 25
    RoundCorner 10
    BackgroundColor #F8F8FF
  }
  note {
    FontColor #000000
    LineColor #20B2AA
    BackgroundColor transparent
  }
  document {
    LineColor #000000
    RoundCorner 30
    BackgroundColor #F8F8FF
  }
}
</style>

' --- Diagrama de Atividades ---

|Almoxarife(ator)|
start

partition SCL-SCMP{
  :1 - Acessar o sistema e a tela de compra;
  :2 - Criar um novo pedido de compra;
  :3 - Inserir itens desejados;

  |Almoxarife(ator)|
  :4 - Enviar pedido de compra;

  if (Inseriu os itens?) then ([Sim])
    |Sistema|
    :5 - O sistema gera um documento da solicitação;
  else ([Não])
    |Sistema|
    stop
    note right: Informa a necessidade de inserção do item
  endif
}

|Almoxarife(ator)|
stop
note right: Almoxarife desiste do pedido

|Almoxarife(ator)|
stop
note right: Almoxarife apaga um item inserido

|Almoxarife(ator)|
stop
note right: Usuário não envia o pedido

|Almoxarife(ator)|
stop
note right: Usuário apaga todos os itens

@enduml
```

##### 2.2.2.3 Caso de Uso expandido "Receber solicitação":

***

**Caso 2**

Caso de Uso: Receber solicitação.

Atores: Fornecedor.

Propósito: Enviar itens para o solicitante da compra.

Descrição: O fornecedor recebe a solicitação da compra do almoxarife, separa os itens, envia os itens, envia a nota da compra.

Tipo: Primário, essencial.

Referência (as funções básicas): R1.2, R1.3, R1.4, R1.5, R1.7, R1.8, R1.9.

Sequências Típicas de Eventos:
|                 Ação do Ator                        |               Resposta do Sistema                   |
| --------------------------------------------------- | --------------------------------------------------- |
| 1 - Acessar o sistema e a tela de compra            | _                                                   |
| 2 - Visualizar a solicitação                        | _                                                   | 
| 3 - Realizar a separação dos itens                  | _                                                   |
| 4 - Seleciona os itens separados                    | _                                                   |
| 5 - Descreve as quantias enviadas                   | _                                                   |
| 6 - Enviar os itens                                 | _                                                   |
| 7 - Finalizar compra                                | 8 - O sistema envia a nota fiscal para o almoxarife |
| Exceções:                                                                                                 |
| 9 - No passo 3 o fornecedor não possui os itens.    | _                                                   |
| 10 - No passo 5 o fornecedor não finaliza a compra. | _                                                   |

##### 2.2.2.4 Modelagem com o diagrama de Atividades UML do Caso de Uso expandido Receber solicitação, Item 2.2.2.3:

***
![](https://github.com/emanoeliisotton/EngSoft/blob/main/expandedusecase2.png)
```
@startuml
!theme cloudscape-design
<style>
activityDiagram {
  FontName arial
  FontSize 18
  diamond {
    BackgroundColor #007FFF
    FontColor White
    FontName arial
    FontSize 25
  }
  arrow {
    FontColor #FF0000
    FontName arial
    FontSize 15
  }
  partition {
    FontSize 25
    RoundCorner 10
    BackgroundColor #F8F8FF
  }
  note {
    FontColor #000000
    LineColor #20B2AA
    BackgroundColor transparent
  }
  document {
    LineColor #000000
    RoundCorner 30
    BackgroundColor #F8F8FF
  }
}
</style>

' --- Diagrama de Atividades ---

|Fornecedor(ator)|
start

partition SCL-SCMP{
  :1 - Acessar o sistema e a tela de compra;
  :2 - Visualizar a solicitação;
  :3 - Realizar a separação dos itens;
  :4 - Seleciona os itens separados;
if (Possui todos os itens?) then ([Sim])
  |Fornecedor(ator)|
  :5 - Descreve as quantias enviadas;
  :6 - Enviar os itens;
  :7 - Finalizar compra;
  |Fornecedor(ator)|
  if (Finalizou a compra?) then ([Sim])
    |Sistema|
    :8 - O sistema envia a nota fiscal para o almoxarife;
  else ([Não])
    |Sistema|
    stop
    note right: Necessário finalizar a compra
    endif 
else ([Não])
  |Sistema|
  stop
  note right: Necessário informar justificativa para enviar número menor de itens
  endif
}

|Fornecedor(ator)|
stop
@enduml
```

##### 2.2.2.5 Caso de Uso expandido "Conferir itens":

***

**Caso 3**

Caso de Uso: Conferir itens

Atores: Almoxarife

Propósito: Verificar se todos os itens foram recebidos corretamente.

Descrição: O almoxarife recebe a nota fiscal da compra, recebe os itens, realiza a conferência e inclusão dos itens no estoque e finaliza a compra.

Tipo: Primário, essencial.

Referência (as funções básicas): R1.5, R1.6, R1.7, R1.8, R1.9

Sequências Típicas de Eventos:
|                     Ação do Ator                        |               Resposta do Sistema                   |
| ------------------------------------------------------- | --------------------------------------------------- |
| 1 - Acessar o sistema e a tela de compra                | _                                                   |
| 2 - Visualizar a compra com status 'Enviada'            | _                                                   | 
| 3 - Confere cada item recebido                          | _                                                   |
| 4 - Descreve as quantias de cada item recebido          | _                                                   |
| 5 - Confirma o recebimento                              | _                                                   |
| 6 - Finaliza a compra                                   | 7. Informa que a compra foi recebida                |
| Exceções:                                                                                                     |
| 8 - No passo 4 o almoxarife não recebeu todos os itens. | 9 - Informa um alerta para criar uma nova compra    |
| 10 - No passo 5 o almoxarife não finaliza a compra.     | _                                                   |

##### 2.2.2.6 Modelagem com o diagrama de Atividades UML do Caso de Uso expandido Conferir itens, Item 2.2.2.5:

![](https://github.com/emanoeliisotton/EngSoft/blob/main/expandedusecase.png)
```
@startuml
!theme cloudscape-design
<style>
activityDiagram {
  FontName arial
  FontSize 18
  diamond {
    BackgroundColor #007FFF
    FontColor White
    FontName arial
    FontSize 25
  }
  arrow {
    FontColor #FF0000
    FontName arial
    FontSize 15
  }
  partition {
    FontSize 25
    RoundCorner 10
    BackgroundColor #F8F8FF
  }
  note {
    FontColor #000000
    LineColor #20B2AA
    BackgroundColor transparent
  }
  document {
    LineColor #000000
    RoundCorner 30
    BackgroundColor #F8F8FF
  }
}
</style>

' --- Diagrama de Atividades ---

|Almoxarife(ator)|
start

partition SCL-SCMP{
  :1 - Acessar o sistema e a tela de compra;
  :2 - Visualizar a compra com status 'Enviada';
  :3 - Conferir cada item recebido;
  :4 - Descreve as quantias de cada item recebido;
if (Recebeu todos os itens?) then ([Sim])
  |Almoxarife(ator)|
  :5 - Confirma o recebimento;
  :6 - Finaliza a compra;
  |Almoxarife(ator)|
  if (Finalizou a compra?) then ([Sim])
    |Sistema|
    :7 - O sistema envia notificação informando que a compra foi recebida;
  else ([Não])
    |Sistema|
    stop
    note right: Necessário finalizar a compra
    endif 
else ([Não])
  |Sistema|
  stop
  note right: Crie uma nova compra para solicitar os itens faltantes
  endif
}

|Almoxarife(ator)|
stop
@enduml
```
***

***
### 2.3 Diagrama de Atividades
***

![](ttps://github.com/emanoeliisotton/EngSoft/blob/main/Diagrama%20de%20Atividades.png)

***
### 2.4 Objetos/Classes

***

#### 2.4.1 Modelo Conceitual/Classes de Análise/Modelo de Domínio (Classes, Associações, nomes das associações, Multiplicidades e Atributos)

![](https://github.com/emanoeliisotton/EngSoft/blob/main/PlantUML%20-%20Modelo%20de%20Dom%C3%ADnio.png)

```
@startuml

!theme carbon-gray
!define BACKGROUND_COLOR white
skinparam backgroundColor BACKGROUND_COLOR

' Definindo as classes

class almoxarife{
  - nome: String
  - cargo: String
  - estabelecimento: String
}

class solicitarCompra{
  - usuarioSolicitante: String
  - dataCriacao: Date
  - fornecedor: String
  - estabelecimentoSolicitante: String
  - status: String
  - material: String
  - quantidade: Int 
  - valorTotal: Float
  - valorPorMaterial: Float
}


class conferencia{
  - dataRecebimento: Date
  - fornecedor: String
  - localRecebimento: String
  - materialRecebido: String
  - qtdRecebida: Int
  - valorTotal: Float
  - valorPorMaterial: Float
}

class relatorioCompras{
  - usuarioSolicitante: String
  - dataCriacao: Date
  - fornecedor: String
  - estabelecimentoSolicitante: String
  - material: String
  - quantidade: Int
  - dataRecebimento: Date
  - localRecebimento: String
  - materialEnviado: String
  - quantidadeEnviada: Int
  - valorTotal: Float
  - valorPorMaterial: Float
}

class historicoCompras{
  - usuarioSolicitante: String
  - dataCriacao: Date
  - dataRecebimento: Date
  - fornecedor: String
  - material: String
  - quantidade: Int
  - valorTotal: Float
  - valorPorMaterial: Float
}

class fornecedor{
  - nome: String
  - endereco: String
  - tipoMaterial: String 
  - tabelaPrecos: String
}

class recebimentoSolicitacao{
  - usuarioSolicitante: String
  - estabelecimentoSolicitante: String
  - dataSolicitacao: Date
  - status: String
  - material: String
  - quantidade: Int
  - materialDisponivel: String
  - quantidadeDisponivel: String
  - valorTotal: Float
  - valorPorMaterial: Float
}

class envioMateriais{
  - usuarioSolicitante: String
  - estabelecimentoSolicitante: String
  - dataEnvio: Date
  - fornecedor: String
  - materialEnviado: String
  - quantidadeEnviada: Int
  - valorTotal: Float
  - valorPorMaterial: Float
}


class relatorioDesempenhoForn{
  - fornecedor: String
  - competencia: Int
  - qtdComprasFinalizadas: Int
  - qtdComprasRecusadas: Int
  - qtdComprasEmProcessamento: Int
  - valorPorMaterialNaCompt: Float
  - valorTotalNaCompt: Float
  - valorTotalGeral: Float
  - valorGeralPorMaterial: Float
}

' Relações de associação com multiplicidades e direções


almoxarife "*" -left-* "0..*" solicitarCompra #line:black;text:blue : Cria solicitação <
almoxarife "*" -- "0..*" fornecedor #line:black;text:blue : Envia solicitação <
recebimentoSolicitacao "1" -left-* "0..1" solicitarCompra #line:black;text:blue : Recebe solicitacao <
fornecedor "*" -left-o "0..*" recebimentoSolicitacao #line:black;text:blue : Recebe solicitação <
recebimentoSolicitacao "*" *-- "0..*" envioMateriais #line:black;text:blue : Envia os materias >
fornecedor "1" -- "0..*" envioMateriais #line:black;text:blue : Envia para o solicitante <
almoxarife "*" -- "0..1" conferencia #line:black;text:blue : Confere e atualiza status <
envioMateriais "*" --* "0..1" conferencia #line:black;text:blue : Recebe materiais >
almoxarife "*" -up- "0..*" historicoCompras #line:black;text:blue : Visualiza solicitações feitas <
almoxarife "*" -right- "0..*" relatorioCompras #line:black;text:blue : Emite relatorio <
fornecedor "*" -up- "0..*" relatorioDesempenhoForn #line:black;text:blue : Emite relatorio <



@enduml

```

***

### 3 Análise de UCP

https://github.com/emanoeliisotton/EngSoft/blob/main/Estimativa%20de%20Valor%20do%20Projeto%20Com%20Use%20Case%20Points.xlsx%20-%20P%C3%A1gina1.pdf