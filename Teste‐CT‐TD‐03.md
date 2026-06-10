# Teste-CT-TD-03

## Técnica: Tabela de Decisão (TD)

### Matriz de Decisão Base para o Caso 03

| Condições / Variáveis | Regra 2 (Conforto) |
|----------------------|-------------------|
| Tipo de Chamado | Conforto |
| Visualizador de Perfil | Enfermagem |
| Ação: Alerta Visual | Azul / Padrão |
| Ação: Vibração | Desativada |
| Ação: Visível na Enfermagem? | Sim |

---

# CT-03 - Exposição de Chamado de Conforto para Enfermagem

- **História de Usuário Relacionada:** 2. Enfª. Cláudia (Enfermagem)
- **Tipo de Teste:** Aceite
- **Técnica Aplicada:** Tabela de Decisão (Regra 2 – Conforto)
- **Pré-condições:** Aplicativo de enfermagem aberto e conectado.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|------|-----------------|--------------------|
| 1 | Um paciente envia uma solicitação de "Conforto". | O chamado é registrado no sistema. |
| 2 | A enfermeira visualiza a lista operacional de chamados. | O chamado aparece na lista da enfermagem. |
| 3 | Verificar o alerta exibido para o chamado. | O sistema exibe alerta visual azul/padrão e vibração desativada. |

## Dados de Teste

- **Entradas:** Tipo_Chamado = Conforto.
- **Resultados Esperados:** Exibição do chamado para o perfil Enfermagem, alerta visual azul/padrão e vibração desativada.