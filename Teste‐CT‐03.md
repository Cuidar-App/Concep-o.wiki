🔵 **Técnica: Análise de Valor de Borda (AVB)**

### CT-03 - Transição de Status do Chamado do Paciente (Aceite)

* **História de Usuário Relacionada:** 1. Sr. Joaquim (Paciente)
* **Tipo de Teste:** Aceite
* **Técnica Aplicada:** Análise de Valor de Borda (Focada nos limites de transição de estados válidos do ciclo de vida)
* **Pré-condições:** Chamado criado pelo paciente com status inicial "Aguardando".

Limites de Estados Válidos:

[Aguardando] -> [Em atendimento] -> [Concluído]

Qualquer salto (ex: direto de Aguardando para Concluído sem assumir responsabilidade) deve ser validado.

###  Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O paciente visualiza a tela de acompanhamento logo após o envio. | O status exibe o valor exato de borda inicial: "Aguardando". |
| 2 | A enfermagem dá o "Aceite" no chamado. | O status muda imediatamente para a borda intermediária: "Em atendimento". |
| 3 | A equipe conclui o procedimento no app. | O status muda para a borda final: "Concluído". |

###  Dados de Teste

* **Entradas:** Gatilhos do sistema (CriarChamado, AceitarChamado, FinalizarChamado).
* **Resultados Esperados:** Atualização em tempo real na interface do Sr. Joaquim com as três strings exatas descritas no critério de aceite.