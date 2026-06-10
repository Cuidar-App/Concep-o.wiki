# Teste-CT-AVB-01

## Técnica: Análise de Valor de Borda (AVB)

# CT-01 - Transição de Status do Chamado do Paciente (Aceite)

- **História de Usuário Relacionada:** 1. Sr. Joaquim (Paciente)
- **Tipo de Teste:** Aceite
- **Técnica Aplicada:** Análise de Valor de Borda aplicada aos limites do ciclo de vida do status do chamado.
- **Pré-condições:** Chamado criado pelo paciente com status inicial "Aguardando".

## Limites de Estados Válidos

A análise considera os limites válidos da transição de status do chamado dentro do fluxo operacional do sistema:

```text
[Aguardando] -> [Em atendimento] -> [Concluído]
```

- **Borda inicial:** status "Aguardando".
- **Borda intermediária:** status "Em atendimento".
- **Borda final:** status "Concluído".
- **Condição inválida:** salto direto de "Aguardando" para "Concluído" sem que o chamado tenha sido aceito pela enfermagem.

Qualquer transição fora da sequência definida deve ser bloqueada ou tratada pelo sistema.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|------|-----------------|--------------------|
| 1 | O paciente visualiza a tela de acompanhamento logo após o envio do chamado. | O status exibe o valor exato da borda inicial: "Aguardando". |
| 2 | A enfermagem realiza o "Aceite" do chamado. | O status muda imediatamente para a borda intermediária: "Em atendimento". |
| 3 | A equipe conclui o procedimento no aplicativo. | O status muda para a borda final: "Concluído". |
| 4 | Tentar alterar o status diretamente de "Aguardando" para "Concluído", sem o aceite da enfermagem. | O sistema bloqueia a transição inválida, mantendo a regra do ciclo de vida do chamado. |

## Dados de Teste

- **Entradas:** Gatilhos do sistema: CriarChamado, AceitarChamado e FinalizarChamado.
- **Entrada inválida:** tentativa de FinalizarChamado sem execução anterior de AceitarChamado.
- **Resultados Esperados:** Atualização em tempo real na interface do Sr. Joaquim com os três estados exatos definidos no ciclo de vida do chamado: "Aguardando", "Em atendimento" e "Concluído". O sistema não deve permitir salto direto da borda inicial para a borda final sem passar pela borda intermediária.