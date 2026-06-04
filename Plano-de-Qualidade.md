# Plano de Qualidade – AppCuidar+

Este documento define os atributos de qualidade relevantes para o AppCuidar+, com base no modelo de qualidade de produto estabelecido pela norma **ISO/IEC 25010:2023**. Para cada atributo são apresentados: justificativa de seleção, meta quantitativa mensurável, metodologia de medição e procedimento de validação.

---

## 1. Adequação Funcional

**Subcaracterísticas aplicadas:** Completude Funcional, Correção Funcional.

**Justificativa:** Cobertura integral dos fluxos de abertura, triagem automatizada e encerramento de chamados. A ausência de qualquer função impacta negativamente a assistência e o tempo de resposta ao paciente internado.

**Meta quantitativa:** Atingimento de 100% de conformidade operacional nas funcionalidades principais (abertura de chamado, triagem automatizada e encerramento) na versão de entrega, sem desvios em relação aos requisitos especificados.

**Critério de aceitação:** Roteamento automatizado de pedidos de "Limpeza" para a equipe de Higiene e "Pedido de Água" para a Copa, sem interceptação ou necessidade de atuação da equipe de enfermagem.

### Metodologia de Medição e Validação

| Campo | Descrição |
|---|---|
| **Métrica** | Percentual de funcionalidades implementadas e validadas em relação ao total especificado nos requisitos funcionais (RF01 a RF05). |
| **Fórmula** | (Funcionalidades aprovadas nos testes / Total de funcionalidades especificadas) × 100 |
| **Ferramenta** | Execução de casos de teste manuais com registro em planilha de rastreamento de requisitos. |
| **Procedimento** | Execução e registro de resultado (aprovado/reprovado) para cada RF listado na Wiki. A meta é consolidada com o índice de aprovação em 100%. |
| **Aplicabilidade Acadêmica** | Em cenário industrial, a execução ocorre de forma automatizada por meio de ferramentas como JUnit ou Postman Collection Runner integradas ao pipeline de CI/CD. |

---

## 2. Confiabilidade

**Subcaracterísticas aplicadas:** Disponibilidade, Tolerância a Falhas, Recuperabilidade.

**Justificativa:** A descontinuidade ou interrupção do sistema em ambiente hospitalar acarreta atrasos na assistência a pacientes em estado crítico, configurando a confiabilidade como fator crítico de segurança.

**Meta quantitativa:**
* Disponibilidade operacional mínima de 99,9% calculada mensalmente (limite máximo de 43 minutos de indisponibilidade tolerada no período).
* Tempo de restauração da integridade dos dados e do estado dos chamados pendentes inferior a 30 segundos após ocorrência de falha crítica de execução.
* Tolerância zero (0) para falhas críticas internas mensais que provoquem a interrupção total do fluxo de abertura de chamados.

### Metodologia de Medição e Validação

| Campo | Descrição |
|---|---|
| **Métrica** | Tempo total de indisponibilidade mensal (em minutos) e tempo de recuperação sistêmica pós-falha (em segundos). |
| **Fórmula** | Disponibilidade (%) = ((Tempo total do período − Tempo de indisponibilidade) / Tempo total do período) × 100 |
| **Ferramenta** | Monitoramento contínuo via UptimeRobot ou equivalente; análise de logs de reinicialização do servidor. |
| **Procedimento** | Injeção de falha controlada (interrupção forçada do serviço de banco de dados) com cronometragem do tempo decorrido até a restauração completa dos chamados ativos. |
| **Aplicabilidade Acadêmica** | Em cenário industrial, o monitoramento adota ferramentas como Grafana, Prometheus ou AWS CloudWatch com acionamento automático de alertas. |

---

## 3. Capacidade de Interação

**Subcaracterísticas aplicadas:** Operabilidade, Proteção contra Erros do Usuário, Engajamento do Usuário, Inclusividade.

**Justificativa:** O perfil de usuários finais abrange pacientes idosos com limitações motoras ou visuais e profissionais de saúde sob alta carga de trabalho, exigindo operação intuitiva e sem necessidade de treinamentos extensos (alinhado a PR04, PR05 e RE03).

**Meta quantitativa:**
* Interface do paciente configurada com área mínima de toque de 44×44 pixels para elementos interativos, tipografia com tamanho mínimo de 16pt e taxa de contraste de cor mínima de 4,5:1 (aderência estrita ao padrão WCAG 2.1 AA).
* Exibição de confirmação visual do chamado aceito no terminal do paciente em tempo máximo de 5 segundos pós-envio.
* Conclusão de 100% das tarefas-chave sem erros críticos ou necessidade de suporte externo por todos os participantes do teste de usabilidade.

**Critério de aceitação:** Apresentação imediata de feedback visual na tela do paciente confirmando o aceite do chamado e explicitando a identificação do profissional responsável pelo atendimento.

### Metodologia de Medição e Validação

| Campo | Descrição |
|---|---|
| **Métrica** | Conformidade geométrica e cromática com parâmetros WCAG 2.1 AA; tempo de resposta visual da interface; taxa de sucesso na conclusão de tarefas. |
| **Ferramenta** | Inspeção automatizada de contraste (Colour Contrast Analyser); cronometragem do tempo de resposta de tela; roteiro de testes de usabilidade. |
| **Procedimento** | Condução de testes de usabilidade com amostragem de 3 a 5 participantes inseridos na faixa do público-alvo (acima de 60 anos), registrando a eficácia na execução de tarefas sem auxílio. |
| **Aplicabilidade Acadêmica** | Em cenário industrial, adota-se a avaliação heurística de Nielsen conduzida por especialistas associada a testes A/B com grupos massivos de usuários. |

---

## 4. Eficiência de Desempenho

**Subcaracterísticas aplicadas:** Comportamento Temporal, Capacidade.

**Justificativa:** Elevadas latências de processamento degradam a percepção de segurança do usuário e geram atrasos operacionais crônicos na triagem de chamados prioritários, podendo ocasionar retrabalho.

**Meta quantitativa:**
* Tempo de processamento interno do servidor (latência fim a fim do software) para o roteamento de solicitações limitado ao teto de 200 milissegundos.
* Suporte a uma carga de até 200 requisições simultâneas de abertura de chamados sem ocorrência de degradação do tempo de resposta ou estouro de pilha.

### Metodologia de Medição e Validação

| Campo | Descrição |
|---|---|
| **Métrica** | Tempo médio de resposta da API de criação de chamados (ms); volume de requisições concorrentes suportadas sem falhas. |
| **Fórmula** | Média aritmética das latências coletadas nas requisições bem-sucedidas. |
| **Ferramenta** | Software de testes de carga e estresse k6 ou Apache JMeter. |
| **Procedimento** | Execução de 10 ciclos de teste simulando a concorrência de 200 usuários virtuais simultâneos realizando abertura de chamados, validando a ausência de respostas de erro da família HTTP 5xx. |
| **Aplicabilidade Acadêmica** | A ferramenta de código aberto k6 viabiliza a execução local do cenário de carga estabelecido e a consequente exportação de relatórios estatísticos de latência. |

---

## 5. Segurança

**Subcaracterísticas aplicadas:** Confidencialidade, Autenticidade, Integridade, Responsabilização.

**Justificativa:** Manipulação de dados de saúde, categorizados como dados sensíveis pela Lei Geral de Proteção de Dados (Lei nº 13.709/2018 - LGPD). Vulnerabilidades de acesso ou a possibilidade de adulteração de registros invalidam auditorias e violam obrigações legais.

**Meta quantitativa:**
* Restrição de visualização de dados nominais, leitos e informações clínicas exclusivamente a usuários autenticados e autorizados.
* Obrigatoriedade de autenticação via credenciais institucionais válidas (ou tokens validados via hardware) para a execução de aceites de chamados.
* Imutabilidade absoluta do registro cronológico de atendimento (SLA) pós-encerramento do chamado, inviabilizando edições manuais retroativas.
* Índice zero (0) de registros de acessos não autorizados nos logs de auditoria interna.

### Metodologia de Medição e Validação

| Campo | Descrição |
|---|---|
| **Métrica** | Volume de acessos não autorizados identificados; taxa de sucesso em tentativas de modificação de dados protegidos. |
| **Ferramenta** | Inspeção manual de logs de transações e ferramentas para simulação de requisições HTTP (Postman/cURL). |
| **Procedimento** | Submissão de requisições de teste simuladas: tentativa de consumo de endpoints protegidos sem o envio de token JWT válido e tentativa de alteração do SLA de chamados encerrados por meio de requisições HTTP PUT/PATCH, validando o retorno dos códigos de estado 401 Unauthorized ou 403 Forbidden. |
| **Aplicabilidade Acadêmica** | Em ambiente industrial, implementam-se varreduras automatizadas de vulnerabilidades em APIs utilizando softwares como OWASP ZAP ou SonarQube. |

---

## 6. Manutenibilidade

**Subcaracterísticas aplicadas:** Modularidade, Modificabilidade, Testabilidade.

**Justificativa:** O ecossistema hospitalar demanda evolução constante para a inclusão de novas especialidades e setores. A arquitetura modular mitiga o acoplamento, garantindo que manutenções em um setor não propaguem erros colaterais para módulos estabilizados.

**Meta quantitativa:**
* Prazo máximo de 24 horas para correção e reimplantação em produção de falhas de severidade alta (bloqueantes).
* Arquitetura configurada para permitir a adição de novas verticais de atendimento (ex: setor de Manutenção) sem necessidade de refatoração, modificação ou recompilação dos módulos preexistentes.

### Metodologia de Medição e Validação

| Campo | Descrição |
|---|---|
| **Métrica** | Tempo médio de reparo (MTTR) para anomalias críticas; contagem de módulos afetados por alterações evolutivas. |
| **Ferramenta** | Histórico de controle de versão (Git) com carimbo de data/hora de abertura de issues e deploy de correções; ferramentas de análise estática de código. |
| **Procedimento** | Implementação simulada de uma nova categoria de serviço periférico no sistema, realizando a validação de que as regras e módulos de chamados legados (Enfermagem e Hotelaria) permanecem operacionais sem alterações em seus respectivos códigos-fonte. |
| **Aplicabilidade Acadêmica** | Em ambiente corporativo, a testabilidade é assegurada pela verificação automatizada de cobertura de código (Code Coverage) via JaCoCo ou equivalentes, estipulando meta mínima de 80% de cobertura. |

---

## 7. Características Não Aplicáveis (Limitações de Escopo)

Para fins de delimitação de escopo deste projeto acadêmico, as seguintes características da norma não são mapeadas de forma ativa neste plano:

* **Compatibilidade:** O software opera de forma isolada sobre sua própria API, não prevendo coexistência em memória com outros sistemas de prontuário eletrônico nesta versão.
* **Portabilidade:** A execução do terminal do paciente está restrita ao hardware e sistema operacional homologado e fornecido pela instituição hospitalar (conforme RE04), eliminando o requisito de adaptabilidade multiplataforma irrestrita.

---

## Tabela Resumo – Índice de Qualidade (ISO/IEC 25010:2023)

| Nº | Característica | Subcaracterísticas Aplicadas | Meta Quantitativa Principal | Prioridade |
|---|---|---|---|---|
| 1 | **Adequação Funcional** | Completude e Correção Funcional | 100% das funcionalidades especificadas operacionais na entrega. | Alta |
| 2 | **Confiabilidade** | Disponibilidade, Tolerância a Falhas e Recuperabilidade | Disponibilidade ≥ 99,9% mensal; tempo de recuperação < 30 segundos. | Alta |
| 3 | **Capacidade de Interação** | Operabilidade, Proteção contra Erros, Engajamento e Inclusividade | Parâmetros WCAG 2.1 AA atingidos; conclusão de 100% das tarefas no teste. | Alta |
| 4 | **Eficiência de Desempenho** | Comportamento Temporal e Capacidade | Latência interna ≤ 200 ms; suporte a 200 requisições simultâneas. | Média |
| 5 | **Segurança** | Confidencialidade, Autenticidade, Integridade e Responsabilização | Zero acessos não autorizados; registros de SLA imutáveis pós-fechamento. | Alta |
| 6 | **Manutenibilidade** | Modularidade, Modificabilidade e Testabilidade | MTTR máximo de 24 horas para falhas altas; isolamento de novos módulos. | Média |