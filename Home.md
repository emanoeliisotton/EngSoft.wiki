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

### 1.4 Funções do Produto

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

## Conclusão

Este projeto de gestão de solicitação e recebimento de materiais em estabelecimentos de saúde é uma ferramenta valiosa para melhorar a eficiência e a eficácia na gestão de materiais médicos e de saúde. Ao otimizar o processo de compra e recebimento, ele contribui para a qualidade e segurança dos serviços de saúde prestados.

Lembre-se de que esta é apenas uma introdução inicial para a WIKI do projeto. É importante expandir cada seção com informações mais detalhadas, instruções de uso e documentação técnica. Além disso, certifique-se de manter a WIKI atualizada à medida que o projeto evolui e se expande.
