# Teste-CT-AVB-03

## Técnica: Análise de Valor de Borda (AVB)

# CT-03 - Aceite do Chamado na Borda Inicial do Atendimento (Aceite)

- **História de Usuário Relacionada:** 2. Enfª. Cláudia (Enfermagem)
- **Tipo de Teste:** Aceite
- **Técnica Aplicada:** Análise de Valor de Borda aplicada ao limite de transição inicial do ciclo de atendimento.
- **Pré-condições:** Existe um chamado registrado no sistema com status inicial "Aguardando".

## Limites de Estados Válidos

A análise considera a borda inicial do ciclo de atendimento, em que o chamado deixa o estado de espera e passa a ser assumido pela enfermagem.

```text
[Aguardando] -> [Em Atendimento]
```

- **Borda inicial válida:** status "Aguardando".
- **Borda seguinte válida:** status "Em Atendimento".
- **Condição inválida próxima da borda:** tentativa de aceitar novamente um chamado que já está em "Em Atendimento".
- **Regra esperada:** somente chamados com status "Aguardando" podem ser aceitos pela enfermagem.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|------|-----------------|--------------------|
| 1 | A enfermeira visualiza um chamado com status "Aguardando". | O sistema exibe corretamente o chamado na borda inicial do atendimento. |
| 2 | A enfermeira executa o aceite do chamado. | O sistema realiza a transição válida de "Aguardando" para "Em Atendimento". |
| 3 | Consultar o status atualizado do chamado. | O valor exibido corresponde exatamente à borda seguinte: "Em Atendimento". |
| 4 | Tentar executar novamente o aceite no mesmo chamado já em "Em Atendimento". | O sistema bloqueia a duplicidade de aceite, mantendo o status atual e evitando nova transição indevida. |

## Dados de Teste

- **Entrada válida:** Evento AceitarChamado com Status_Atual = "Aguardando".
- **Entrada inválida próxima da borda:** Evento AceitarChamado com Status_Atual = "Em Atendimento".
- **Resultados Esperados:** O sistema deve permitir a transição apenas quando o chamado estiver na borda inicial "Aguardando". Após o aceite, o status deve ser atualizado para "Em Atendimento". Qualquer tentativa de novo aceite sobre chamado já assumido deve ser bloqueada para evitar duplicidade no atendimento.