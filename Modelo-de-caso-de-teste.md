**Instruções de Uso:** Utilize este template padrão para documentar todos os casos de teste individuais do projeto. Substitua os textos entre colchetes [ ] pelas informações específicas do teste.

###  [ID_CT] - [Nome do Caso de Teste]

* **História de Usuário Relacionada:** [ID / Nome da Persona]
* **Tipo de Teste:** [Aceite / Controle de Falha]
* **Técnica Aplicada:** [Partição de Equivalência / Análise de Valor de Borda / Tabela de Decisão]
* **Pré-condições:** [Estado necessário do sistema antes do teste]

###  Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | [Ação executada] | [Resposta esperada do sistema] |

###  Dados de Teste

* **Entradas:** [Dados inseridos ou botões clicados]
* **Resultados Esperados:** [Mensagens, alterações de status ou logs no banco]

---

###  Página Wiki: Modelagem

Esta página centraliza o acesso aos casos de teste individuais modelados para o sistema de chamados hospitalares.

### 🔗 Casos de Teste por Técnica

**Partição de Equivalência (PE)**

* [[Validação de Categorias de Solicitação do Paciente (Aceite)|Teste‐CT‐01]](#)
* [[Filtro de Chamados de Higiene na Visão da Enfermagem (Controle de Falha)|Teste‐CT‐02]](#)

**Análise de Valor de Borda (AVB)**

* [[Transição de Status do Chamado do Paciente (Aceite)|Teste‐CT‐03]](#)
* [[Registro do Tempo de Atendimento da Higiene (Controle de Falha)|Teste‐CT‐04]](#)

**Tabela de Decisão (TD)**

* [[Regras de Notificação e Núcleos para Enfermagem (Aceite)|Teste‐CT‐05]](#)
* [[Visibilidade e Atendimento de Chamados por Perfil (Controle de Falha)|Teste‐CT‐06]](#)