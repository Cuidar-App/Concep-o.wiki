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

* [CT-01: Validação de Categorias de Solicitação do Paciente (Aceite)](#)
* [CT-02: Filtro de Chamados de Higiene na Visão da Enfermagem (Controle de Falha)](#)

**Análise de Valor de Borda (AVB)**

* [CT-03: Transição de Status do Chamado do Paciente (Aceite)](#)
* [CT-04: Registro do Tempo de Atendimento da Higiene (Controle de Falha)](#)

**Tabela de Decisão (TD)**

* [CT-05: Regras de Notificação e Cores para Enfermagem (Aceite)](#)
* [CT-06: Visibilidade e Atendimento de Chamados por Perfil (Controle de Falha)](#)