# Teste-CT-AVB-09

## Técnica: Análise de Valor de Borda (AVB)

# CT-09 - Validação de Horário Cronológico Mínimo (Controle de Falha)

- **História de Usuário Relacionada:** US21 – Registrar Tempo
- **Tipo de Teste:** Controle de Falha
- **Técnica Aplicada:** Análise de Valor de Borda aplicada ao limite cronológico mínimo entre abertura e conclusão do chamado.
- **Pré-condições:** Existe um chamado aberto, com Hora_Abertura registrada pelo sistema.

## Limites Temporais

A análise considera a regra mínima de integridade temporal para registro do atendimento:

```text
Hora_Conclusao > Hora_Abertura
```

- **Valor inválido abaixo da borda:** Hora_Conclusao anterior à Hora_Abertura, resultando em t = -1 segundo.
- **Valor inválido na borda nula:** Hora_Conclusao igual à Hora_Abertura, resultando em t = 0 segundos.
- **Menor valor válido acima da borda:** Hora_Conclusao 1 segundo após Hora_Abertura, resultando em t = 1 segundo.
- **Regra esperada:** o sistema deve permitir apenas registros em que o tempo de atendimento seja maior que zero.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|------|-----------------|--------------------|
| 1 | Registrar a abertura do chamado às 10:00:00. | O sistema cria o chamado com Hora_Abertura = 10:00:00. |
| 2 | Tentar concluir o chamado às 09:59:59. | O sistema rejeita a operação, pois a conclusão está anterior à abertura. |
| 3 | Tentar concluir o chamado às 10:00:00. | O sistema rejeita a operação, pois o tempo de atendimento é igual a zero. |
| 4 | Concluir o chamado às 10:00:01. | O sistema aceita a operação, pois o tempo de atendimento é de 1 segundo, menor valor válido acima da borda. |
| 5 | Consultar o registro de auditoria. | O banco de dados registra corretamente Hora_Abertura, Hora_Conclusao e Tempo_Atendimento apenas para a conclusão válida. |

## Dados de Teste

- **Entrada inválida abaixo da borda:** Hora_Abertura = 10:00:00; Hora_Conclusao = 09:59:59; Tempo_Atendimento = -1 segundo.
- **Entrada inválida na borda nula:** Hora_Abertura = 10:00:00; Hora_Conclusao = 10:00:00; Tempo_Atendimento = 0 segundos.
- **Entrada válida acima da borda:** Hora_Abertura = 10:00:00; Hora_Conclusao = 10:00:01; Tempo_Atendimento = 1 segundo.

## Resultados Esperados

- O sistema deve rejeitar conclusão com horário anterior à abertura do chamado.
- O sistema deve rejeitar conclusão com horário igual ao horário de abertura.
- O sistema deve aceitar conclusão apenas quando Hora_Conclusao for maior que Hora_Abertura.
- O banco de dados não deve gravar registros de auditoria com tempo negativo ou igual a zero.
- O registro válido deve preservar Hora_Abertura, Hora_Conclusao e Tempo_Atendimento para rastreabilidade.