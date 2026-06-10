# Técnica: Partição de Equivalência (PE)

## CT-10 - Bloqueio de Categoria Nula (Controle de Falha)

- **História de Usuário Relacionada:** 1. Sr. Joaquim (Paciente)
- **Tipo de Teste:** Controle de Falha
- **Técnica Aplicada:** Partição de Equivalência
- **Pré-condições:** O aplicativo está aberto e o paciente está autenticado no sistema.

## Partições Consideradas

| Classe de Equivalência | Dados Representativos | Resultado Esperado |
|------------------------|----------------------|--------------------|
| Classe válida | Categorias cadastradas: "Dor", "Higiene", "Conforto", "Dúvidas" | O sistema deve aceitar a solicitação e criar o chamado. |
| Classe inválida | Categoria nula, vazia ou inexistente | O sistema deve rejeitar a solicitação e não criar chamado inválido. |

Este caso de teste valida a classe inválida de equivalência, utilizando Categoria = NULL como representante de uma entrada sem categoria informada.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|:----:|-----------------|--------------------|
| 1 | Tentar enviar uma solicitação sem selecionar categoria. | O sistema identifica ausência de categoria obrigatória. |
| 2 | Verificar a resposta apresentada ao usuário. | O sistema exibe uma mensagem de validação informando que a categoria deve ser selecionada. |
| 3 | Consultar a criação do chamado no sistema. | Nenhum chamado é criado para a entrada nula. |
| 4 | Verificar o painel de acompanhamento do paciente. | Nenhum status de chamado é exibido, pois a solicitação inválida não deve gerar registro. |

## Dados de Teste

- **Entrada inválida:** Categoria = NULL.
- **Classe de equivalência validada:** Categoria nula.
- **Resultados Esperados:** O sistema bloqueia o envio da solicitação, exibe mensagem de validação, não cria registro de chamado e não exibe status de acompanhamento para a entrada inválida.