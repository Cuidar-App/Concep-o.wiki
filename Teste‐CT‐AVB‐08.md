# Teste-CT-AVB-08

## Técnica: Análise de Valor de Borda (AVB)

# CT-08 - Tempo de Atendimento na Borda Superior de SLA (Controle de Falha)

- **História de Usuário Relacionada:** 3. Ricardo (Equipe de Higiene)
- **Tipo de Teste:** Controle de Falha
- **Técnica Aplicada:** Análise de Valor de Borda aplicada ao limite superior de tempo de atendimento para controle de SLA.
- **Pré-condições:** Existe um chamado de limpeza ativo, com hora de abertura registrada pelo sistema.

## Limites de Tempo

A análise considera o limite máximo permitido para o tempo de atendimento de um chamado, utilizado para controle de SLA e auditoria.

```text
Tempo de Atendimento = Hora_Conclusao - Hora_Abertura
```

- **Valor imediatamente antes da borda superior:** t = 86399 segundos.
- **Borda superior válida:** t = 86400 segundos, equivalente a 24 horas.
- **Valor inválido acima da borda superior:** t = 86401 segundos.
- **Regra esperada:** o sistema deve registrar corretamente o tempo de atendimento e sinalizar estouro de SLA quando o tempo ultrapassar 86400 segundos.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|------|-----------------|--------------------|
| 1 | Abrir um chamado de limpeza às 08:00:00. | O sistema cria o registro do chamado com Hora_Abertura = 08:00:00. |
| 2 | Simular a conclusão do chamado após 86399 segundos. | O sistema registra o encerramento como tempo ainda dentro do limite de SLA. |
| 3 | Simular a conclusão exatamente às 08:00:00 do dia seguinte. | O sistema registra Tempo_Atendimento = 86400 segundos, correspondente à borda superior válida. |
| 4 | Verificar o registro de auditoria do atendimento concluído em 86400 segundos. | O registro deve conter Hora_Abertura, Hora_Conclusao e Tempo_Atendimento = 86400 segundos. |
| 5 | Simular a conclusão após 86401 segundos. | O sistema registra o atendimento como estouro de SLA, pois ultrapassou a borda superior permitida. |

## Dados de Teste

- **Entrada válida antes da borda superior:** Hora_Abertura = 08:00:00; Hora_Conclusao = 07:59:59 do dia seguinte; Tempo_Atendimento = 86399 segundos.
- **Entrada válida na borda superior:** Hora_Abertura = 08:00:00; Hora_Conclusao = 08:00:00 do dia seguinte; Tempo_Atendimento = 86400 segundos.
- **Entrada acima da borda superior:** Hora_Abertura = 08:00:00; Hora_Conclusao = 08:00:01 do dia seguinte; Tempo_Atendimento = 86401 segundos.

## Resultados Esperados

- O sistema deve aceitar e registrar corretamente o atendimento com Tempo_Atendimento = 86399 segundos.
- O sistema deve aceitar e preservar para auditoria o atendimento com Tempo_Atendimento = 86400 segundos, por representar a borda superior válida do SLA.
- O sistema deve sinalizar estouro de SLA quando o Tempo_Atendimento for igual a 86401 segundos.
- O banco de dados deve manter os campos Hora_Abertura, Hora_Conclusao e Tempo_Atendimento consistentes.
- O registro deve permitir análise posterior do SLA pela equipe responsável.