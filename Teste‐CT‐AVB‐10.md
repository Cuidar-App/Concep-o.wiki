# Teste-CT-AVB-10

## Técnica: Análise de Valor de Borda (AVB)

# CT-10 - Sincronização no Limite de RNF01 (Aceite)

- **História de Usuário Relacionada:** RNF01
- **Tipo de Teste:** Aceite
- **Técnica Aplicada:** Análise de Valor de Borda aplicada ao limite máximo de sincronização em tempo real.
- **Pré-condições:** Serviço de mensageria ativo e painéis conectados em tempo real.

## Limites Temporais

A análise considera o tempo máximo permitido para que a abertura de um chamado seja refletida no painel da enfermagem, conforme RNF01.

```text
Tempo de Sincronização <= 5 segundos
```

- **Valor imediatamente antes da borda superior:** t = 4,99 segundos.
- **Borda superior permitida:** t = 5,00 segundos.
- **Valor acima da borda superior:** t = 5,01 segundos.
- **Regra esperada:** a atualização do chamado deve ocorrer em até 5 segundos após sua abertura.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|------|-----------------|--------------------|
| 1 | O paciente abre um chamado pelo aplicativo. | O sistema cria o registro do chamado corretamente. |
| 2 | Monitorar o painel da enfermagem após a criação do chamado. | O painel deve receber a atualização do chamado em tempo real. |
| 3 | Medir uma sincronização ocorrida em 4,99 segundos. | O sistema atende ao RNF01, pois a atualização ocorreu antes da borda superior. |
| 4 | Medir uma sincronização ocorrida exatamente em 5,00 segundos. | O sistema ainda atende ao RNF01, pois a atualização ocorreu no limite máximo permitido. |
| 5 | Medir uma sincronização ocorrida em 5,01 segundos. | O sistema deve registrar ou sinalizar falha de atendimento ao RNF01, pois ultrapassou o limite permitido. |

## Dados de Teste

- **Entrada válida antes da borda:** Evento CriarChamado; Tempo_Sincronizacao = 4,99 segundos.
- **Entrada válida na borda superior:** Evento CriarChamado; Tempo_Sincronizacao = 5,00 segundos.
- **Entrada inválida acima da borda:** Evento CriarChamado; Tempo_Sincronizacao = 5,01 segundos.

## Resultados Esperados

- O sistema deve considerar válida a sincronização realizada em 4,99 segundos.
- O sistema deve considerar válida a sincronização realizada exatamente em 5,00 segundos.
- O sistema deve sinalizar falha de RNF01 quando a sincronização ocorrer em 5,01 segundos.
- O painel da enfermagem deve receber o chamado dentro do tempo máximo permitido.
- O tempo de sincronização deve ser registrado para fins de auditoria e validação do requisito não funcional.