# Técnica: Partição de Equivalência (PE)

## CT-04 - Solicitação de Dúvidas pelo Paciente (Aceite)

- **História de Usuário Relacionada:** 1. Sr. Joaquim (Paciente)
- **Tipo de Teste:** Aceite
- **Técnica Aplicada:** Partição de Equivalência
- **Pré-condições:** O paciente está autenticado no aplicativo móvel e acessa a tela principal de solicitações.

## Partições Consideradas

| Classe de Equivalência | Dados Representativos | Resultado Esperado |
|------------------------|----------------------|--------------------|
| Classe válida | Categorias existentes: "Dor", "Higiene", "Conforto", "Dúvidas" | O sistema deve aceitar a solicitação e criar o chamado. |
| Classe inválida | Categoria inexistente, vazia ou nula | O sistema deve rejeitar a solicitação e não criar chamado inválido. |

Este caso de teste valida a classe válida de equivalência, utilizando a categoria "Dúvidas" como representante das categorias existentes.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|:----:|-----------------|--------------------|
| 1 | Acessar o painel principal do aplicativo. | O sistema exibe as categorias disponíveis para solicitação do paciente. |
| 2 | Selecionar a categoria "Dúvidas". | O sistema registra a solicitação como uma entrada válida. |
| 3 | Verificar o retorno apresentado ao usuário. | O sistema exibe mensagem de sucesso informando que a solicitação foi enviada. |
| 4 | Consultar a tela de acompanhamento do chamado. | O chamado é exibido com status inicial "Aguardando". |

## Dados de Teste

- **Entrada válida:** Categoria = "Dúvidas".
- **Classe de equivalência validada:** Categoria existente.
- **Resultados Esperados:** O sistema cria o chamado com sucesso, registra a categoria "Dúvidas", exibe mensagem de sucesso e apresenta o status inicial "Aguardando".