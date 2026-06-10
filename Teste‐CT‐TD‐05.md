# Teste-CT-TD-05

## Técnica: Tabela de Decisão (TD)

### Matriz de Decisão Base para o Caso 05

| Condições / Variáveis | Regra 3 (Limpeza) |
|----------------------|-------------------|
| Tipo de Chamado | Limpeza |
| Visualizador de Perfil | Higiene |
| Ação: Alerta Visual | Painel Lista |
| Ação: Vibração | Desativada |
| Ação: Visível na Enfermagem? | Não (RN01) |

---

# CT-05 - Ocultação de Chamado de Limpeza para Enfermagem

- **História de Usuário Relacionada:** Enfª. Cláudia (Enfermagem)
- **Tipo de Teste:** Controle de Falha
- **Técnica Aplicada:** Tabela de Decisão (Regra 3 e RN01)
- **Pré-condições:** Enfermeira autenticada no sistema.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|------|-----------------|--------------------|
| 1 | Um paciente realiza uma solicitação de "Limpeza". | O chamado é criado e registrado no sistema. |
| 2 | A enfermeira atualiza o painel de chamados. | O chamado de limpeza não é exibido para o perfil Enfermagem. |
| 3 | Verificar a lista de chamados apresentada. | Apenas chamados clínicos autorizados para a enfermagem permanecem visíveis. |

## Dados de Teste

- **Entradas:** Tipo_Chamado = Limpeza.
- **Resultados Esperados:** O chamado não é exibido para o perfil Enfermagem, conforme definido pela Regra 3 da matriz de decisão e pela RN01. A visualização permanece restrita ao perfil responsável pelo atendimento operacional da solicitação.