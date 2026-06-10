# Teste-CT-AVB-07

## Técnica: Análise de Valor de Borda (AVB)

# CT-07 - Tempo de Atendimento na Borda de 1 Segundo (Aceite)

- **História de Usuário Relacionada:** 3. Ricardo (Equipe de Higiene)
- **Tipo de Teste:** Aceite
- **Técnica Aplicada:** Análise de Valor de Borda aplicada ao menor tempo válido de atendimento.
- **Pré-condições:** Existe um chamado de limpeza aberto, com hora de abertura registrada pelo sistema.

## Limites de Tempo

A análise considera o menor tempo válido permitido para registrar a conclusão de um atendimento de higiene.

```text
Tempo de Atendimento = Hora_Conclusao - Hora_Abertura
```

- **Valor inválido abaixo da borda válida:** t = 0 segundos.
- **Borda inferior válida:** t = 1 segundo.
- **Valor imediatamente acima da borda inferior:** t = 2 segundos.
- **Regra esperada:** o tempo de atendimento deve ser positivo, ou seja, maior que 0 segundo.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|------|-----------------|--------------------|
| 1 | Abrir um chamado de limpeza às 15:00:00. | O sistema cria o registro do chamado com Hora_Abertura = 15:00:00. |
| 2 | Concluir o chamado às 15:00:01. | O sistema aceita a conclusão, pois o tempo calculado é de 1 segundo, representando a borda inferior válida. |
| 3 | Consultar o registro de auditoria. | O sistema registra Tempo_Atendimento = 1 segundo. |
| 4 | Tentar registrar a conclusão no mesmo horário da abertura, às 15:00:00. | O sistema rejeita ou sinaliza o registro como inválido, pois t = 0 segundos não representa tempo de atendimento positivo. |
| 5 | Concluir um chamado às 15:00:02, considerando abertura às 15:00:00. | O sistema aceita a conclusão, pois t = 2 segundos está imediatamente acima da borda inferior válida. |

## Dados de Teste

- **Entrada inválida abaixo da borda:** Hora_Abertura = 15:00:00; Hora_Conclusao = 15:00:00; Tempo_Atendimento = 0 segundos.
- **Entrada válida na borda inferior:** Hora_Abertura = 15:00:00; Hora_Conclusao = 15:00:01; Tempo_Atendimento = 1 segundo.
- **Entrada válida acima da borda inferior:** Hora_Abertura = 15:00:00; Hora_Conclusao = 15:00:02; Tempo_Atendimento = 2 segundos.

## Resultados Esperados

- O sistema deve rejeitar ou sinalizar registros com Tempo_Atendimento = 0 segundos.
- O sistema deve aceitar o registro com Tempo_Atendimento = 1 segundo, por ser a menor borda válida.
- O sistema deve aceitar o registro com Tempo_Atendimento = 2 segundos, por estar acima da borda inferior.
- O banco de dados deve registrar corretamente Hora_Abertura, Hora_Conclusao e Tempo_Atendimento.
- O tempo registrado deve ser sempre positivo para fins de auditoria.