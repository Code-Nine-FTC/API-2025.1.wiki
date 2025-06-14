# Sumário

- [DevOps](#devops)
- [Integração Contínua](#integração-contínua)
- [Objetivo da CI no Projeto](#objetivo-da-ci-no-projeto)
- [Fluxo de Desenvolvimento](#fluxo-de-desenvolvimento)
- [Comunicação da Equipe](#comunicação-da-equipe)
- [Rastreabilidade de Requisitos](#rastreabilidade-de-requisitos)
- [Git Workflow](#git-workflow)
- [Commits e Branches](#commits-e-branches)
- [Processo de Criação de Tarefas](#processo-de-criação-de-tarefas)
- [Identificação das Tarefas](#identificação-das-tarefas)
- [Estimativa de Esforço](#estimativa-de-esforço)
- [Conclusão](#conclusão)
- [Referências Bibliográficas](#referências-bibliográficas)


# DevOps

* Product Backlog: [Acesse aqui!](https://github.com/Code-Nine-FTC/API-2025.1/wiki/Product-Backlog)
* Requisitos: [Acesse aqui!](https://github.com/Code-Nine-FTC/API-2025.1/blob/main/docs/Requisitos_Sistema.pdf)
* Andamento da equipe: [Acesse aqui!](https://github.com/orgs/Code-Nine-FTC/projects/1/views/1)
* Gráficos das sprints: [Acesse aqui!](https://github.com/orgs/Code-Nine-FTC/projects/1/insights/12)

# Integração Contínua:

* A Integração Contínua (Continuous Integration - CI) é uma prática de desenvolvimento de software na qual os desenvolvedores frequentemente integram seu código em um repositório compartilhado, permitindo detecção rápida de erros. O processo geralmente envolve automação para compilação, testes e validação do código antes da integração final.

...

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

## Fluxo de Desenvolvimento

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

## Rastreabilidade de Requisitos

A **rastreabilidade de requisitos** garante o acompanhamento de cada requisito ao longo do ciclo de desenvolvimento, conectando-os diretamente às atividades de implementação e validação.

### Estrutura

- **Requisitos:**
  - **RF** – Requisitos Funcionais  
  - **RNF** – Requisitos Não-Funcionais  

- **Product Backlog:**  
  Cada item referencia um requisito, usando seu número e título.  
  **Formato:**  
  `RF/RNF<numero> - <título-do-item>`  
  **Exemplo:**  
  `RF02 - Gerenciamento de tipos de alerta`

- **Sprint Backlog:**  
  Itens divididos por **sprint**, representando tarefas relacionadas ao Product Backlog.  
  **Formato:**  
  `#<id-product-backlog> - <nome-da-tarefa>`  
  **Exemplo:**  
  `#1 - Cadastro de tipos de alerta`

---
## Git Workflow

<img src="https://github.com/user-attachments/assets/a82a4dca-93a4-4bfd-a813-7c7738ee557c" alt="Gitflow" width="600"/>

## Commits e Branches

Para manter a rastreabilidade, siga os padrões abaixo:

## Criação de Branches

### Feature

Usado para o desenvolvimento de **novas funcionalidades**.

- **Padrão:**  
  `feature/nome-da-funcionalidade`

- **Exemplo:**  
  `feature/adicionar-alerta-de-erro`

---

### Hotfix

Utilizado para **correções rápidas** em produção.

- **Padrão:**  
  `hotfix/descricao-da-correcao`

- **Exemplo:**  
  `hotfix/corrigir-carregamento-dashboard`

---

### Develop

Branch principal de desenvolvimento.  
Todas as branches de `feature` e `hotfix` devem ser **mergeadas aqui primeiro**.

- **Padrão:**  
  `develop`

---

### Release

Utilizado para preparar uma **nova versão** para produção.  
Permite realizar ajustes finais como correções, testes e documentações.

- **Padrão:**  
  `release/versao`

- **Exemplo:**  
  `release/1.2.0`

---

### Main

Contém o código da **versão estável e em produção**.  
Não deve receber commits diretos. Apenas merges aprovados vindos de `release` ou `hotfix`.

- **Padrão:**  
  `main`

---


### Tags e Releases

- Ao finalizar uma sprint ou entrega:
- Criar uma **tag** na branch `main` (ex: `v1.0.0`)
- Criar uma **release** correspondente no repositório
- Adicionar as **tags também nos submódulos**, se houver

---

## Padrão de Commits

Utilize os seguintes _types_ no início da mensagem do commit:

| Tipo       | Descrição                                                |
|------------|----------------------------------------------------------|
| `feat`     | Nova funcionalidade                                      |
| `fix`      | Correção de bug                                          |
| `docs`     | Atualizações de documentação                             |
| `style`    | Mudanças visuais/estilo (sem impacto no funcionamento)  |
| `refactor` | Refatoração (melhoria de código sem alterar comportamento)|
| `test`     | Adição ou ajuste de testes                               |
| `chore`    | Tarefas de manutenção (ex: scripts, configs)             |
| `build`    | Configuração de build e dependências                     |

---

| Tipo | Repositório correspondente |
|------|-----------------------------|
| F    | Frontend |
| WS   | Weather Service (Gerenciamento de entidades) |
| DP  | Data Processor Service (Processamento de dados) |
| SD   | Shared Database (Banco compartilhado) |

*Formato do commit*

- `<Requisito(N)> - #<Repositório(N)> - <Título do commit>`

Onde: 

Requisito = Tipo do requisito (funcional/não funcional)

N = Número do requisito

- `Exemplo: RF03`

Repositório = Prefixo do repositório (F/WS/DPS/SD)

N = Número da tarefa correspondente no repositório

- `Exemplo: #WS3`

*Exemplo de commit*

- `feat: RF01 - #F2 - Tela de listagem de estações criada`

## Fluxo de Branches

<img src="https://github.com/user-attachments/assets/5d34b1c5-db31-4cb2-aae7-f4afd34805c9" alt="fluxo de branches" width="600"/>

## Processo de Criação de Tarefas  

As tarefas são criadas com base em requisitos previamente identificados e devem conter:  

- **Nome**: Descrição clara do que a tarefa visa realizar.  
- **Objetivo**: Define o propósito da tarefa e o que deve ser alcançado.  
- **Critério de Aceitação**: Especifica as condições que a tarefa precisa atender para ser considerada concluída e validada.  

## Identificação das Tarefas  

Para manter a conexão entre tarefas e requisitos, cada tarefa recebe uma referência ao requisito correspondente no seu nome, no formato **R:N**, onde N representa o número do requisito associado.  

## Estimativa de Esforço  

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

<h1> Conclusão <h1>

<h4> A implementação da Integração Contínua (CI) e a adoção de um fluxo de desenvolvimento bem estruturado são essenciais para a entrega de software de alta qualidade e com maior agilidade. Ao integrar automaticamente as mudanças e realizar testes contínuos, conseguimos identificar erros rapidamente e garantir que o sistema esteja sempre em um estado funcional. O uso de ferramentas como GitHub Actions, ruff, e mypy contribui para a automação e melhoria da qualidade do código, além de promover boas práticas de rastreabilidade de requisitos e commits padronizados.<h4>

<h4>A comunicação eficiente dentro da equipe, com o apoio de plataformas como WhatsApp e Discord, também tem sido um fator chave para o sucesso do projeto, facilitando o compartilhamento de informações importantes e a colaboração em tempo real. O processo de criação de tarefas e a estimativa de esforço utilizando Planning Poker garantem que o trabalho seja realizado de forma organizada e com previsibilidade.<h4> 

<h4>Em resumo, a aplicação dessas práticas e ferramentas não só facilita o desenvolvimento de novas funcionalidades e correções, mas também torna o processo mais transparente, eficiente e colaborativo.<h4>


## Referências bibliográficas 

FOWLER,	Martin.	Continuous	Integration.	2006.	Disponível	em: 

- 🫱 [Clique aqui!](https://martinfowler.com/articles/continuousIntegration.html)

[🔝 Voltar ao topo](#sumário)







