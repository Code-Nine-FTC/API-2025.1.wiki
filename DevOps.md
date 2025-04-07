<h1 align="center"> DevOps <h1>

# 📑 Integração Contínua:

* A Integração Contínua (Continuous Integration - CI) é uma prática de desenvolvimento de software na qual os desenvolvedores frequentemente integram seu código em um repositório compartilhado, permitindo detecção rápida de erros. O processo geralmente envolve automação para compilação, testes e validação do código antes da integração final.

* Segundo o artigo de Martin Fowler, a CI não se trata apenas de rodar um servidor de integração, mas sim de uma disciplina que exige que os desenvolvedores enviem alterações pequenas e frequentes, garantindo que o sistema esteja sempre em um estado funcional. Isso reduz riscos, melhora a qualidade do software e facilita a entrega contínua de novas versões.

# Objetivo da CI no Projeto

* O processo de Integração Contínua (CI) para o projeto de estação meteorológica tem como objetivo assegurar que todas as atualizações de código na branch “develop” sejam automaticamente verificadas quanto à qualidade, consistência e integridade. Para isso, utilizamos o GitHub Actions para configurar uma pipeline que realiza etapas essenciais, verificação de ruffer (formatação do código esta certo) , verificação de commits.

**Iniciando ruff e mypy**:

**Antes de cada commit, foi usado os seguintes comandos:**

- Para rodar o `ruff` e corrigir os problemas encontrados:

- Formate o código para o padrão configurado:

      ruff format .

- Verifique se o código possui algum problema relatado:

      ruff check .
     
- Caso possua:

      ruff check . --fix

- Para rodar o `mypy` e corrigir problemas encontrados:

      mypy .


<h2> Fluxo de Desenvolvimento <h2>
O fluxo de desenvolvimento é organizado em uma estratégia de branches para garantir um processo eficiente e seguro:

 Branch “main”: Representa a versão estável do código, pronto para ser usada em produção.

* Branch “develop”: Serve como o ambiente principal de desenvolvimento onde as novas funcionalidades e correções são integradas.
* Branches de Features: Criadas a partir da “develop” para implementar novas funcionalidades ou corrigir bugs. Após a conclusão, um pull request é feito 
 para mesclar na “develop”.

## 📌 Fluxo de Desenvolvimento

1. 🎯 **Atribuição de Tarefa**  
   - A tarefa é atribuída no **Github Projects**.  

2. 🛠️ **Implementação e Testes Locais**  
   - Desenvolver a funcionalidade e realizar **testes locais** para garantir o funcionamento.  

3. ✅ **Commits Padronizados**  
   - Seguir a documentação de **Padrão de Commit** e **Rastreamento de Requisitos** ao realizar commits.  

4. 🔀 **Criação de Pull Request**  
   - Criar um **Pull Request** para a branch `develop`.  

5. ⚙️ **Execução de Pipelines**  
   - O GitHub Actions executa **pipelines de CI** e **Testes de Integração**.  

6. 👀 **Revisão de Código**  
   - O código é revisado por outros membros da equipe antes da aprovação.  

# 📢 Comunicação da Equipe
* O WhatsApp e Discord foram nossa ferramenta principal pela praticidade e agilidade na troca de informações. Para facilitar o acesso a recursos importantes, a descrição do grupo contém links para a documentação DevOps, padrões de commit, exemplos de rotas e diretrizes do projeto.

# 📑 Rastreabilidade de requisitos:

A rastreabilidade de requisitos permite monitorar cada requisito ao longo do ciclo de desenvolvimento, ligando-os diretamente às atividades de implementação e validação. No nosso projeto, cada requisito é identificado por um nome e um ID único, seguindo uma hierarquia entre requisitos, itens do Product Backlog e tarefas do Sprint Backlog. Onde:
   - Requisitos: Divididos entre requisitos funcionais e não-funcionais
   - Product Backlog: Referenciam um requisito, utilizando seu número seguido de um titulo referente ao item, com detalhes em sua descrição. </br>
   Exemplo: <RF/RNF>(numero)<titulo-do-item> / RF02 - Gerenciamento de tipos de alerta.
   - Sprint Backlog: Divididos por iteração do projeto (Sprints), pertencem à um item do Product Backlog e representam tarefas a serem feitas. Seguindo o formato: (#id-product-backlog) - <Nome da tarefa> / #1 - Cadastro de tipos de alerta, contendo mais detalhes na sua descrição.

 Para garantir rastreabilidade, todo commit deve seguir o padrão: 

* Criação de branch de feature ->
  - <p> <nome_da_mudança>/(#numerodatask)<nome-da-task>
  - <p> feat/#1-atualizacao-banco 

* Criação de branch de hotfix ->
hotfix/(#1)atualizacao-banco Número da Task no Repositório Remover parenteses

Colocar Tags e criar uma release na branch main, e nos seus submodulos correspondentes.

Tipos de Commit -> (feat|fix|docs|style|refactor|test|chore|build)
  - feat -> Nova feature implementada
  - fix -> Arrumando código implementado
  - docs -> Documentação do Projeto
  - style -> Mudanças no estilo do projeto, não mudanças que corrigem o estilo do projeto
  - refactor -> Alteração do Código sem alterar o funcionamento da funcionalidade
  - chore -> Código que não altera nada no projeto
  - build -> Inicialização de um ambiente

## 📝 Processo de Criação de Tarefas  

As tarefas são criadas com base em requisitos previamente identificados e devem conter:  

- **Nome**: Descrição clara do que a tarefa visa realizar.  
- **Objetivo**: Define o propósito da tarefa e o que deve ser alcançado.  
- **Critério de Aceitação**: Especifica as condições que a tarefa precisa atender para ser considerada concluída e validada.  

## 🔗 Identificação das Tarefas  

Para manter a conexão entre tarefas e requisitos, cada tarefa recebe uma referência ao requisito correspondente no seu nome, no formato **R:N**, onde N representa o número do requisito associado.  

## 📊 Estimativa de Esforço  

A estimativa de esforço de cada tarefa é realizada utilizando a técnica do **Planning Poker**. A equipe define os pontos de complexidade e o tempo necessário para concluir a tarefa, com base na tabela de pesos a seguir:

| Peso | Dias           | 
|------|----------------|
| 1    | 1h             | 
| 2    | 3h             | 
| 3    | 4h30min        | 
| 5    | 5h50min        | 
| 8    | 7h             | 
| 13   | 9h30min        | 
| 21   | 13h            | 
| 34   | 20h            | 
| 55   | Quase impossível | 

<h1> 🏁 Conclusão <h1>

<h4> A implementação da Integração Contínua (CI) e a adoção de um fluxo de desenvolvimento bem estruturado são essenciais para a entrega de software de alta qualidade e com maior agilidade. Ao integrar automaticamente as mudanças e realizar testes contínuos, conseguimos identificar erros rapidamente e garantir que o sistema esteja sempre em um estado funcional. O uso de ferramentas como GitHub Actions, ruff, e mypy contribui para a automação e melhoria da qualidade do código, além de promover boas práticas de rastreabilidade de requisitos e commits padronizados.<h4>

<h4>A comunicação eficiente dentro da equipe, com o apoio de plataformas como WhatsApp e Discord, também tem sido um fator chave para o sucesso do projeto, facilitando o compartilhamento de informações importantes e a colaboração em tempo real. O processo de criação de tarefas e a estimativa de esforço utilizando Planning Poker garantem que o trabalho seja realizado de forma organizada e com previsibilidade.<h4> 

<h4>Em resumo, a aplicação dessas práticas e ferramentas não só facilita o desenvolvimento de novas funcionalidades e correções, mas também torna o processo mais transparente, eficiente e colaborativo.<h4>











