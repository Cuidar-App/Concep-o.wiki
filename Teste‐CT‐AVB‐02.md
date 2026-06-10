# Teste-CT-AVB-02

## Técnica: Análise de Valor de Borda (AVB)

# CT-02 - Registro do Tempo de Atendimento da Higiene (Controle de Falha)

- **História de Usuário Relacionada:** 3. Ricardo (Equipe de Apoio e Higiene)
- **Tipo de Teste:** Controle de Falha
- **Técnica Aplicada:** Análise de Valor de Borda aplicada ao tempo de atendimento registrado para auditoria.
- **Pré-condições:** Um chamado de limpeza de leito está ativo no painel do Ricardo, contendo hora de abertura registrada pelo sistema.

## Limites de Tempo de Auditoria

A análise considera os limites mínimos e máximos permitidos para o tempo de atendimento do chamado de higienização.

```text
Tempo de Atendimento = Hora_Conclusao - Hora_Abertura
```

- **Borda inferior inválida:** t = 0 segundos.
- **Menor valor válido acima da borda inferior:** t = 1 segundo.
- **Borda superior válida:** t = 86400 segundos, equivalente a 24 horas.
- **Valor inválido acima da borda superior:** t = 86401 segundos.

O sistema deve impedir registros com tempo negativo ou nulo e deve identificar estouro de SLA quando o tempo ultrapassar 24 horas.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|------|-----------------|--------------------|
| 1 | O colaborador Ricardo visualiza a solicitação de higienização contendo o número do leito e a hora exata de abertura. | O sistema exibe corretamente os dados do chamado, incluindo leito e hora de abertura. |
| 2 | Ricardo clica em "Concluído" exatamente 1 segundo após a abertura do chamado. | O sistema processa a conclusão com sucesso, pois t = 1 segundo representa o menor valor válido acima da borda inferior. |
| 3 | Verificar o registro gerado no banco de dados para auditoria. | O banco de dados registra Hora_Abertura, Hora_Conclusao e Tempo_Atendimento = 1 segundo. |
| 4 | Tentar registrar conclusão com Hora_Conclusao igual à Hora_Abertura, resultando em t = 0 segundos. | O sistema deve bloquear ou sinalizar o registro como inválido, pois o tempo de atendimento não pode ser nulo. |
| 5 | Simular um chamado concluído exatamente após 86400 segundos. | O sistema deve aceitar o registro como limite superior válido do SLA de 24 horas. |
| 6 | Simular um chamado concluído após 86401 segundos. | O sistema deve registrar o atendimento como estouro de SLA, pois ultrapassa o limite superior permitido. |

## Dados de Teste

- **Entrada válida na borda inferior:** Hora_Abertura = 14:00:00; Hora_Conclusao = 14:00:01; Tempo_Atendimento = 1 segundo.
- **Entrada inválida na borda inferior:** Hora_Abertura = 14:00:00; Hora_Conclusao = 14:00:00; Tempo_Atendimento = 0 segundos.
- **Entrada válida na borda superior:** Hora_Abertura = 14:00:00; Hora_Conclusao = 14:00:00 do dia seguinte; Tempo_Atendimento = 86400 segundos.
- **Entrada acima da borda superior:** Hora_Abertura = 14:00:00; Hora_Conclusao = 14:00:01 do dia seguinte; Tempo_Atendimento = 86401 segundos.

## Resultados Esperados

- O sistema deve aceitar registros com tempo de atendimento maior que zero.
- O sistema deve rejeitar ou sinalizar registros com tempo de atendimento igual a zero.
- O sistema deve aceitar o tempo de 86400 segundos como limite máximo válido do SLA.
- O sistema deve sinalizar estouro de SLA quando o tempo de atendimento for superior a 86400 segundos.
- O banco de dados deve manter os campos Hora_Abertura, Hora_Conclusao e Tempo_Atendimento consistentes para fins de auditoria.