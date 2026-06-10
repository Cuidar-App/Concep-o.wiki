# Técnica: Partição de Equivalência (PE)

## CT-03 - Solicitação de Conforto pelo Paciente (Aceite)

- **História de Usuário Relacionada:** 1. Sr. Joaquim (Paciente)
- **Tipo de Teste:** Aceite
- **Técnica Aplicada:** Partição de Equivalência
- **Pré-condições:** O paciente está autenticado no aplicativo móvel e acessa a tela de solicitações.

## Partições Consideradas

| Classe de Equivalência | Dados Representativos | Resultado Esperado |
|------------------------|----------------------|--------------------|
| Classe válida | Categorias existentes: "Dor", "Higiene", "Conforto", "Dúvidas" | O sistema deve aceitar a solicitação e criar o chamado. |
| Classe inválida | Categoria inexistente, vazia ou nula | O sistema deve rejeitar a solicitação e não criar chamado inválido. |

Este caso de teste valida a classe válida de equivalência, utilizando a categoria "Conforto" como representante das categorias existentes.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|:----:|-----------------|--------------------|
| 1 | Acessar a tela de solicitações no aplicativo. | O sistema exibe as categorias disponíveis para solicitação do paciente. |
| 2 | Selecionar a categoria "Conforto". | O sistema registra a solicitação como uma entrada válida. |
| 3 | Consultar a tela de acompanhamento do chamado. | O status do chamado é exibido como "Aguardando". |

## Dados de Teste

- **Entrada válida:** Categoria = "Conforto".
- **Classe de equivalência validada:** Categoria existente.
- **Resultados Esperados:** O sistema cria o chamado com sucesso, registra a categoria "Conforto" e exibe o status inicial "Aguardando".