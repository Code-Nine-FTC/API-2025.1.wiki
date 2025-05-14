## Quality Assurance (QA)

### O que é QA?

**QA (Quality Assurance)**, ou Garantia de Qualidade, é um conjunto de práticas sistemáticas e organizadas com o objetivo de assegurar que o software desenvolvido atenda aos requisitos funcionais e não funcionais definidos, além de garantir sua confiabilidade, desempenho e segurança.

Em metodologias ágeis, o papel do QA vai além da simples detecção de erros. Ele é responsável por acompanhar todo o ciclo de desenvolvimento, validando continuamente os processos e entregas, garantindo que cada funcionalidade esteja de acordo com as expectativas do usuário final.

---

### Indicativos de Qualidade no Processo:

As indicativos de qualidade são fundamentais para o processo de QA, pois ajudam a medir, monitorar e avaliar a eficácia dos processos de desenvolvimento e garantir que o produto final atenda aos requisitos estabelecidos. Elas fornecem dados quantificáveis para analisar a qualidade do software e identificar áreas que necessitam de melhorias.

#### 🔹 Indicador de Desempenho de Sprint

Gráficos são utilizados para monitorar o andamento das sprints e verificar possíveis atrasos.

- **Gráfico 1: Repositório x Sprint**  
  *Objetivo:* Este gráfico mostra a distribuição de tarefas de cada repositório dentro das sprints.

- **Gráfico 2: Sprint x Status**  
  *Objetivo:* Este gráfico apresenta o status das tarefas em cada sprint, mostrando a quantidade de tarefas em diferentes estágios.

#### 🔹 Cobertura de Testes

- **Descrição:** Mede a porcentagem do código coberta por testes automatizados.
- **Métrica:** `coverage`
- **Fórmula:**  
  `Cobertura (%) = (Linhas executadas / Total de linhas) * 100`
- **Indicador de Qualidade:**  
  Uma alta cobertura indica que o código foi bem testado, o que reduz o risco de bugs. Cobertura baixa pode indicar pontos frágeis no sistema.

#### 🔹 Vulnerabilidades

- **Descrição:** Número de falhas de segurança no código que podem ser exploradas por atacantes.
- **Métrica:** `vulnerabilities`
- **Indicador de Qualidade:**  
  Manter o número de vulnerabilidades baixo é essencial para garantir a segurança do sistema. Qualquer aumento deve ser tratado com prioridade.

#### 🔹 Quality Gate (SonarCloud)

- **Descrição:** Conjunto de critérios definidos no SonarCloud para verificar se o código atende aos padrões mínimos de qualidade antes de ser promovido (por exemplo, para produção).
- **Indicador de Qualidade:**  
  O código deve passar no Quality Gate para seguir para os próximos ambientes, garantindo que apenas entregas com qualidade aceitável sejam liberadas.

#### 🔹 Second Look

Um processo adicional de revisão, chamado Second Look, acontece depois da avaliação inicial, onde outro profissional ou equipe faz uma análise detalhada do código. Isso aumenta as chances de identificar problemas que passaram despercebidos na primeira avaliação.

#### 🔹 QA de desenvolvimento

Após o pull request, o código passa por uma avaliação mais detalhada do QA de Desenvolvimento, onde a funcionalidade é testada em um ambiente mais controlado para detectar erros e validar se a solução atende aos requisitos do projeto. 

#### 🔹 On Commit

A cada commit, o código passa por uma validação inicial. Isso pode incluir processos de Build, Linter/Mypy (para garantir que o código siga os padrões de estilo e qualidade) e Testes (para detectar falhas de funcionalidade ou lógica).

---

### 🛠️ Ferramentas Utilizadas

- **GitHub Projects** — organização e acompanhamento de tarefas.
- **SonarCloud** — análise estática de código e definição de Quality Gates.
- **Pytest** — testes automatizados para projetos Python.
- **Jest** — testes automatizados para projetos JavaScript/TypeScript.



