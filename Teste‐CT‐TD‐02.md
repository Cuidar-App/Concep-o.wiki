 **Técnica: Tabela de Decisão (TD)**

**Matriz de Decisão Base para os Casos 02**

| Condições / Variáveis | Regra 1 (Urgência) | Regra 2 (Conforto) | Regra 3 (Limpeza) | Regra 4 (Dados Inválidos) |
| :--- | :--- | :--- | :--- | :--- |
| **Tipo de Chamado** | Dor Forte | Conforto | Limpeza | Desconhecido |
| **Perfil Visualizador** | Enfermagem | Enfermagem | Higiene | Qualquer Perfil |
| **Ação: Alerta Visual** | Vermelho | Azul / Padrão | Painel Lista | Sem Alerta |
| **Ação: Vibração** | Contínua | Desativada | Desativada | Desativada |
| **Ação: Visível na Enfermagem?** | Sim | Sim | Não (RN01) | Não |

### CT-02 - Visibilidade e Atendimento de Chamados por Perfil (Controle de Falha)

* **História de Usuário Relacionada:** 3. Ricardo (Equipe de Apoio e Higiene)
* **Tipo de Teste:** Controle de Falha
* **Técnica Aplicada:** Tabela de Decisão (Foco nas Regras 3 e 4)
* **Pré-condições:** Ricardo está logado no painel do aplicativo da equipe de apoio.

###  Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Um paciente solicita "Limpeza" do Leito 12 às 14:30. | O chamado é direcionado ao sistema. |
| 2 | Ricardo acessa o painel de Higiene. | O sistema exibe textualmente: "Leito 12" e "Hora da Solicitação: 14:30". Chamados clínicos (ex: Dor) não aparecem para ele. |
| 3 | Ricardo clica em "Concluído". | O chamado some do painel operacional e o status no banco de dados muda para finalizado. |

###  Dados de Teste

* **Entradas:** Registro de chamado com IdLeito = 12, Hora = 14:30:00, Categoria = Limpeza.
* **Resultados Esperados:** Exibição exclusiva no painel do Ricardo (Higiene), sem intermediação ou dependência de ações do perfil da Enfermagem.