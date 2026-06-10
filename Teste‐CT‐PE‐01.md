# Técnica: Partição de Equivalência (PE)

## CT-01 - Validação de Categorias de Solicitação do Paciente (Aceite)

- **História de Usuário Relacionada:** 1. Sr. Joaquim (Paciente)
- **Tipo de Teste:** Aceite
- **Técnica Aplicada:** Partição de Equivalência
- **Pré-condições:** O paciente está logado no aplicativo móvel em seu leito.

## Partições Consideradas

| Classe de Equivalência | Dados Representativos | Resultado Esperado |
|------------------------|----------------------|--------------------|
| Classe válida | Categorias existentes: "Dor", "Higiene", "Conforto", "Dúvidas" | O sistema deve aceitar a solicitação e criar o chamado. |
| Classe inválida | Categoria inexistente, código inválido ou valor nulo | O sistema deve rejeitar a solicitação e não criar chamado inválido. |

> Este caso de teste valida a classe válida de equivalência, utilizando a categoria "Dor" como representante das categorias existentes.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|:----:|-----------------|--------------------|
| 1 | Visualizar a tela inicial do aplicativo no dispositivo móvel. | O sistema exibe pelo menos 4 botões grandes com ícones e textos claros para as categorias disponíveis. |
| 2 | Tocar no botão "Dor". | O sistema registra a categoria selecionada como uma entrada válida e exibe a mensagem: "Solicitação enviada com sucesso". |
| 3 | Verificar o painel de status do paciente. | O status do chamado é exibido como "Aguardando". |

## Dados de Teste

- **Entrada válida:** ID_Categoria = CAT_01; Categoria = "Dor".
- **Classe de equivalência validada:** Categoria existente.
- **Resultados Esperados:** Mensagem de sucesso em tela, criação do registro do chamado e exibição do status inicial "Aguardando".