# Teste-CT-AVB-04

## Técnica: Análise de Valor de Borda (AVB)

# CT-04 - Conclusão na Borda Final do Fluxo (Aceite)

- **História de Usuário Relacionada:** 2. Enfª. Cláudia (Enfermagem)
- **Tipo de Teste:** Aceite
- **Técnica Aplicada:** Análise de Valor de Borda aplicada ao limite final do ciclo de vida do chamado.
- **Pré-condições:** Existe um chamado em status "Em Atendimento".

## Limites de Estados Válidos

A análise considera a borda final do fluxo de atendimento, em que o chamado deixa o estado de atendimento ativo e passa para o estado encerrado.

```text
[Em Atendimento] -> [Concluído]
```

- **Borda intermediária válida:** status "Em Atendimento".
- **Borda final válida:** status "Concluído".
- **Condição inválida anterior à borda:** tentativa de concluir um chamado ainda em status "Aguardando".
- **Condição inválida após a borda:** tentativa de concluir novamente um chamado já em status "Concluído".
- **Regra esperada:** somente chamados em status "Em Atendimento" podem ser finalizados.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|------|-----------------|--------------------|
| 1 | A enfermeira visualiza um chamado com status "Em Atendimento". | O sistema exibe corretamente o chamado na borda intermediária do ciclo. |
| 2 | A enfermeira executa a ação "Concluído". | O sistema realiza a transição válida de "Em Atendimento" para "Concluído". |
| 3 | Consultar o acompanhamento do chamado. | O status exibido corresponde exatamente à borda final: "Concluído". |
| 4 | Tentar finalizar um chamado ainda em status "Aguardando". | O sistema bloqueia a transição inválida, pois o chamado não passou pela etapa "Em Atendimento". |
| 5 | Tentar executar novamente a ação "Concluído" em um chamado já finalizado. | O sistema bloqueia a duplicidade de conclusão, mantendo o status "Concluído". |

## Dados de Teste

- **Entrada válida:** Evento FinalizarChamado com Status_Atual = "Em Atendimento".
- **Entrada inválida anterior à borda:** Evento FinalizarChamado com Status_Atual = "Aguardando".
- **Entrada inválida após a borda:** Evento FinalizarChamado com Status_Atual = "Concluído".
- **Resultados Esperados:** O sistema deve permitir a conclusão apenas quando o chamado estiver na borda intermediária "Em Atendimento". Após a finalização, o status deve ser atualizado para "Concluído". Tentativas de finalizar chamados em "Aguardando" ou já "Concluído" devem ser bloqueadas para preservar a sequência correta do ciclo de vida do chamado.