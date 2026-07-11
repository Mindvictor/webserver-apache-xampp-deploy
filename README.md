# webserver-apache-xampp-deploy

# Projeto de Simulação de Servidor Web e Hospedagem Local

Projeto prático desenvolvido para a disciplina de Server and Data Center Administration. O objetivo principal foi a criação, configuração e validação de um servidor web local para hospedagem e disponibilização de uma página interativa.

## Contexto e Resolução de Problemas
O planejamento inicial previa a utilização de uma máquina virtual executando Windows Server. Contudo, devido a restrições estritas de hardware do ambiente de desenvolvimento (equipamento dotado de 2GB de memória RAM e sistema operacional Windows Lite), a virtualização convencional mostrou-se instável.

Para contornar essa limitação e garantir a viabilidade do projeto, foi adotada uma abordagem baseada no software XAMPP. A escolha fundamentou-se na leveza da ferramenta, permitindo a simulação fidedigna de um ambiente real de produção com o servidor web Apache sem comprometer os recursos computacionais disponíveis.

## Ferramentas Utilizadas
* Sistema Operacional: Windows 10 (Versão Lite)
* Servidor Web: Apache (via stack XAMPP)
* Editor de Código: Visual Studio Code
* Tecnologias Front-end: HTML5, CSS3 e JavaScript
* Navegador de Validação: Google Chrome

## Processo de Desenvolvimento e Implementação

### 1. Configuração do Servidor HTTP
* Instalação do pacote de serviços XAMPP e inicialização do servidor Apache via painel de controle.
* Validação inicial do loopback de rede através do acesso ao endereço local (http://localhost) para confirmação de escuta na porta HTTP padrão.

### 2. Desenvolvimento da Aplicação Web
* Construção de uma interface utilizando HTML5 para a estruturação dos elementos.
* Estilização centralizada com CSS3 (aplicação de fontes, alinhamentos, pseudo-classes como hover e paleta de cores escura).
* Implementação de interatividade no lado do cliente (client-side) via JavaScript, utilizando manipulação de eventos (onclick) e funções para exibição de mensagens de status em tela.

### 3. Deploy e Homologação
* Migração dos arquivos fonte para o diretório de publicação do Apache (htdocs).
* Teste de requisição e resposta HTTP via navegador, confirmando o carregamento correto dos scripts, folhas de estilo e a integridade da hospedagem local.

## Desafios Mitigados
* Contorno de limitação física de memória RAM (2GB).
* Incompatibilidade do sistema operacional modificado com o Internet Information Services (IIS).
* Organização estrutural e correção de sintaxe na árvore de arquivos HTML.

## Estrutura do Repositório
* index.html: Código-fonte contendo a estrutura estrutural, estilização incorporada e lógica em JavaScript da página hospedada.
* Relatorio_Server_Administration.pdf: Documentação técnica oficial detalhando as etapas de instalação, os testes de validação no navegador e as considerações sobre a arquitetura do projeto.
