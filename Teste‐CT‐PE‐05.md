# Técnica: Partição de Equivalência (PE)

## CT-05 - Bloqueio de Categoria Inexistente (Controle de Falha)

- **História de Usuário Relacionada:** 1. Sr. Joaquim (Paciente)
- **Tipo de Teste:** Controle de Falha
- **Técnica Aplicada:** Partição de Equivalência
- **Pré-condições:** O aplicativo está em funcionamento e o paciente está autenticado no sistema.

## Partições Consideradas

| Classe de Equivalência | Dados Representativos | Resultado Esperado |
|------------------------|----------------------|--------------------|
| Classe válida | Categorias existentes: "Dor", "Higiene", "Conforto", "Dúvidas" | O sistema deve aceitar a solicitação e criar o chamado. |
| Classe inválida | Categoria inexistente, código inválido, valor vazio ou valor nulo | O sistema deve rejeitar a solicitação e não criar chamado inválido. |

Este caso de teste valida a classe inválida de equivalência, utilizando a categoria "CAT_99" como representante de uma categoria inexistente no sistema.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|:----:|-----------------|--------------------|
| 1 | Enviar uma solicitação com categoria inexistente. | O sistema identifica que a categoria informada não pertence à lista de categorias válidas. |
| 2 | Verificar o retorno apresentado pelo sistema. | O sistema exibe uma mensagem de erro informando que a categoria é inválida ou inexistente. |
| 3 | Consultar a criação do chamado no sistema. | Nenhum chamado é criado para a categoria inválida. |
| 4 | Verificar o painel de acompanhamento do paciente. | Nenhum status de chamado é exibido, pois a solicitação inválida não deve gerar registro. |

## Dados de Teste

- **Entrada inválida:** Categoria = "CAT_99".
- **Classe de equivalência validada:** Categoria inexistente.
- **Resultados Esperados:** O sistema rejeita a solicitação, apresenta mensagem de erro, não cria registro de chamado e não exibe status de acompanhamento para a entrada inválida.