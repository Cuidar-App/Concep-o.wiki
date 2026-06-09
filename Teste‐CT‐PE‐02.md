**CT-02 - Filtro de Chamados de Higiene na Visão da Enfermagem (Controle de Falha)**

*   **História de Usuário Relacionada:** 2. Enfª. Cláudia (Enfermagem) e RN01
*   **Tipo de Teste:** Controle de Falha
*   **Técnica Aplicada:** Partição de Equivalência
*   **Pré-condições:** Um paciente abriu um chamado da categoria "Limpeza/Higiene".

Partições consideradas:

- Permitidas para Enfermagem: "Dor Forte", "Conforto".
- Proibidas para Enfermagem (RN01): "Limpeza", "Higienização".

 **Cenário de Teste**

| Passo | Ação do Usuário | Resultado Esperado |
| :---: | :--- | :--- |
| 1 | Um paciente realiza uma solicitação com o motivo "Limpeza". | O chamado é registrado no sistema global. |
| 2 | A Enfermeira Cláudia atualiza sua lista de chamados no dispositivo da área hospitalar. | O chamado de "Limpeza" criado não deve aparecer na lista da enfermagem (conforme RN01). |

 **Dados de Teste**

*   **Entradas:** Chamado gerado com Tipo_Chamado = "Limpeza".
*   **Resultados Esperados:** Lista da enfermagem permanece vazia ou exibe apenas chamados clínicos; barramento de alarmes sonoros/visuais para este perfil.