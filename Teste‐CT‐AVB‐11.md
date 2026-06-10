# Teste-CT-AVB-11

## Técnica: Análise de Valor de Borda (AVB)

# CT-11 - Sincronização Exatamente no Limite Máximo (Controle de Falha)

- **História de Usuário Relacionada:** RNF01
- **Tipo de Teste:** Controle de Falha
- **Técnica Aplicada:** Análise de Valor de Borda aplicada ao limite máximo de sincronização do chamado no painel da enfermagem.
- **Pré-condições:** Serviço de mensageria ativo e painel da enfermagem conectado ao sistema.

## Limites Temporais

A análise considera o limite máximo permitido para propagação de um novo chamado até o painel da enfermagem.

```text
Tempo de Propagação <= 5 segundos
```

- **Valor imediatamente antes da borda superior:** t = 4,99 segundos.
- **Borda limite válida:** t = 5,00 segundos.
- **Valor inválido acima da borda:** t = 5,01 segundos.
- **Regra esperada:** a atualização deve chegar ao painel da enfermagem em até 5 segundos. Valores acima desse limite caracterizam falha no atendimento ao RNF01.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|------|-----------------|--------------------|
| 1 | Gerar um novo chamado no sistema. | O registro do chamado é criado corretamente. |
| 2 | Aguardar a atualização no painel da enfermagem com tempo de propagação de 4,99 segundos. | O chamado aparece corretamente no painel, pois está antes da borda limite. |
| 3 | Aguardar a atualização no painel da enfermagem com tempo de propagação exatamente igual a 5,00 segundos. | O chamado aparece corretamente no painel, pois o limite máximo ainda é considerado válido. |
| 4 | Simular tempo de propagação de 5,01 segundos. | O sistema deve registrar ou sinalizar falha no atendimento ao RNF01, pois o tempo ultrapassou a borda permitida. |
| 5 | Verificar a disponibilidade do chamado no painel. | O chamado deve estar disponível quando o tempo for menor ou igual a 5 segundos. |

## Dados de Teste

- **Entrada válida antes da borda:** Tempo_Propagacao = 4,99 segundos.
- **Entrada válida na borda limite:** Tempo_Propagacao = 5,00 segundos.
- **Entrada inválida acima da borda:** Tempo_Propagacao = 5,01 segundos.

## Resultados Esperados

- O sistema deve considerar válida a propagação realizada em 4,99 segundos.
- O sistema deve considerar válida a propagação realizada exatamente em 5,00 segundos.
- O sistema deve sinalizar falha quando o tempo de propagação for superior a 5 segundos.
- O chamado deve aparecer corretamente no painel da enfermagem quando o tempo estiver dentro do limite do RNF01.
- O tempo de propagação deve ser registrado para permitir verificação do requisito não funcional.