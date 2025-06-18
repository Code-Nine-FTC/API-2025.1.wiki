

| Id | Requisitos Funcionais |
| --- | --- |
| RF01 | O sistema deve possibilitar o gerenciamento de estações metereológicas de variados tipos, por meio de cadastro, visualização, edição e exclusão. Adaptando-se aos possíveis sensores e suas métricas relacionadas.  |
| RF02 | O sistema deve possibilitar o gerenciamento de parâmetros metereológicos, por meio de cadastro, visualização, edição e exclusão. Definindo seus dados e possibilitando a vinculação com uma estação.  |
| RF03 | O sistema deve possibilitar o gerenciamento de alertas, por meio de cadastro, visualização, edição e exclusão. Inserindo valores-limite relativos a cada tipo de parâmetro e o grau de perigo de cada alerta.  |
| RF04 | O sistema deve possibilitar o gerenciamento de usuários, por meio de cadastro, visualização, edição e exclusão. |
| RF05 | O sistema deve receber dados de estações metereológicas, armazená-los e posteriormente realizar o processamento e sincronização entre os bancos de dados. |
| RF06 | O sistema deve conter uma seção de análise de dados (Dashboard), contendo estatísticas sobre as métricas realizadas em cada estação, quantidade de alertas, dentre outros dados relevantes. |
| RF07 | A cada métrica adicionada ao banco de dados seus valores devem ser comparados por meio do parâmetro correspondente, verificando se essa aferição representa um alerta de risco e criando uma notificação com detalhes mais especificos sobre o tipo e nível de perigo do alerta. |
| RF08 | O sistema deve conter um Datalogger, permitindo o registro em tempo real das aferições climáticas no sistema, provendo dados para análises históricas. |
| RF09 | Deve-se montar uma estação metereológica com os componentes eletrônicos necessários, permitindo realizar aferições. |
| RF10 | O sistema deve conter informações educativas acerca de cada parâmetro metereológico presente. |

---

| Id | Requisitos não Funcionais |
| --- | --- |
| RNF01 | As interfaces do sistema devem seguir as melhores práticas de UX (Experiência do usuário), tornando melhor a visualização de conteúdo e a retenção de usuários.  |
| RNF02 | O sistema deve trazer temas educativos de maneira intuitiva e atrativa para alunos do ensino médio, utilizando o aprendizado baseado em problemas e de maneira prática. |
| RNF03 | A documentação do produto deve conter informações sobre todas as rotas presentes no serviço, incluindo exemplos de uso e informações adicionais que podem ser pertinentes. |
| RNF04 | O ambiente de desenvolvimento deve conter uma pipeline voltada para IC (Integração contínua) que possui a execução de testes e validação de código. |
| RNF05 | O sistema deve conter a configuração de processos automatizados de deploy, permitindo que as atualizações do sistema sejam entregues para o ambiente final após serem verificadas e aprovadas. |