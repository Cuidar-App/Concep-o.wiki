# Teste-CT-AVB-12

## Técnica: Análise de Valor de Borda (AVB)

# CT-12 - Transição Imediata para Concluído sem Estado Intermediário (Controle de Falha)

- **História de Usuário Relacionada:** RN03 – Ciclo de Vida
- **Tipo de Teste:** Controle de Falha
- **Técnica Aplicada:** Análise de Valor de Borda aplicada aos limites de transição do ciclo de vida do chamado.
- **Pré-condições:** Existe um chamado criado no sistema com status inicial "Aguardando".

## Limites de Estados Válidos

A análise considera os limites válidos de transição entre os estados do chamado:

```text
[Aguardando] -> [Em Atendimento] -> [Concluído]
```

- **Borda inicial válida:** status "Aguardando".
- **Borda intermediária obrigatória:** status "Em Atendimento".
- **Borda final válida:** status "Concluído".
- **Condição inválida:** tentativa de alterar diretamente de "Aguardando" para "Concluído".
- **Regra esperada:** o chamado só pode ser concluído após passar obrigatoriamente pelo estado "Em Atendimento".

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|------|-----------------|--------------------|
| 1 | Criar um chamado com status inicial "Aguardando". | O registro é criado corretamente na borda inicial do ciclo de vida. |
| 2 | Tentar alterar diretamente o status de "Aguardando" para "Concluído". | O sistema bloqueia a transição inválida, pois houve tentativa de salto da borda intermediária. |
| 3 | Consultar o status do chamado após a tentativa inválida. | O chamado permanece em um estado válido, sem ser finalizado indevidamente. |
| 4 | Alterar o status corretamente de "Aguardando" para "Em Atendimento". | O sistema permite a transição válida para a borda intermediária. |
| 5 | Após o status "Em Atendimento", alterar para "Concluído". | O sistema permite a transição para a borda final do ciclo de vida. |

## Dados de Teste

- **Entrada inválida:** Status_Atual = "Aguardando"; Próximo_Status = "Concluído".
- **Entrada válida intermediária:** Status_Atual = "Aguardando"; Próximo_Status = "Em Atendimento".
- **Entrada válida final:** Status_Atual = "Em Atendimento"; Próximo_Status = "Concluído".

## Resultados Esperados

- O sistema deve rejeitar a transição direta de "Aguardando" para "Concluído".
- O sistema deve exigir a passagem obrigatória pelo status "Em Atendimento".
- O chamado deve permanecer em estado válido após a tentativa de salto de borda.
- O sistema deve permitir a transição para "Concluído" somente quando o status atual for "Em Atendimento".
- A regra RN03 – Ciclo de Vida deve ser preservada, impedindo encerramentos indevidos sem atendimento registrado.