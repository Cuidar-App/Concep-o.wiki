# Teste-CT-AVB-06

## Técnica: Análise de Valor de Borda (AVB)

# CT-06 - Validação da Primeira Atualização de Status (Aceite)

- **História de Usuário Relacionada:** 1. Sr. Joaquim
- **Tipo de Teste:** Aceite
- **Técnica Aplicada:** Análise de Valor de Borda aplicada à borda inicial do ciclo de vida do chamado.
- **Pré-condições:** O paciente está autenticado no aplicativo e não possui chamado ativo em andamento.

## Limites de Estado

A análise considera a primeira borda válida do ciclo de vida do chamado, que deve ser exibida imediatamente após a criação da solicitação.

```text
[CriarChamado] -> [Aguardando] -> [Em Atendimento] -> [Concluído]
```

- **Borda inicial válida:** status "Aguardando".
- **Condição inválida após a criação:** chamado recém-criado ser exibido diretamente como "Em Atendimento".
- **Condição inválida após a criação:** chamado recém-criado ser exibido diretamente como "Concluído".
- **Regra esperada:** todo chamado recém-criado deve iniciar obrigatoriamente com status "Aguardando".

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|------|-----------------|--------------------|
| 1 | O paciente cria um novo chamado pelo aplicativo. | O registro do chamado é criado corretamente no sistema. |
| 2 | Consultar imediatamente a tela de acompanhamento do chamado. | O sistema exibe o status inicial exatamente como "Aguardando". |
| 3 | Verificar se houve avanço automático indevido para "Em Atendimento". | O sistema não deve exibir o chamado como "Em Atendimento" antes do aceite da enfermagem. |
| 4 | Verificar se houve encerramento automático indevido para "Concluído". | O sistema não deve exibir o chamado como "Concluído" sem execução da etapa de atendimento. |

## Dados de Teste

- **Entrada válida:** Evento CriarChamado.
- **Status esperado na borda inicial:** Status_Chamado = "Aguardando".
- **Status inválido após criação:** Status_Chamado = "Em Atendimento".
- **Status inválido após criação:** Status_Chamado = "Concluído".

## Resultados Esperados

- O sistema deve criar o chamado com status inicial "Aguardando".
- O sistema não deve permitir que um chamado recém-criado seja exibido diretamente como "Em Atendimento".
- O sistema não deve permitir que um chamado recém-criado seja exibido diretamente como "Concluído".
- A interface do Sr. Joaquim deve apresentar a primeira borda do ciclo de vida corretamente, sem avanço automático de estado.