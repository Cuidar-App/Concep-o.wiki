# Técnica: Partição de Equivalência (PE)

## CT-11 - Exibição do Número do Leito para Higiene (Aceite)

- **História de Usuário Relacionada:** Ricardo (Equipe de Higiene)
- **Tipo de Teste:** Aceite
- **Técnica Aplicada:** Partição de Equivalência
- **Pré-condições:** Existe um chamado de limpeza registrado no sistema com número de leito preenchido.

## Partições Consideradas

| Classe de Equivalência | Dados Representativos | Resultado Esperado |
|------------------------|----------------------|--------------------|
| Classe válida | Número de leito preenchido: 1, 12, 205 | O sistema deve exibir o número do leito no painel da equipe de Higiene. |
| Classe inválida | Número de leito vazio, nulo ou não retornado pela API | O sistema não deve exibir chamado com leito em branco sem tratamento adequado. |

Este caso de teste valida a classe válida de equivalência, utilizando Leito = 12 como representante dos chamados com número de leito preenchido corretamente.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|:----:|-----------------|--------------------|
| 1 | Abrir o painel operacional da equipe de Higiene. | O sistema carrega a lista de chamados disponíveis para o perfil Higiene. |
| 2 | Selecionar um chamado de limpeza associado ao Leito 12. | O sistema exibe os detalhes do chamado selecionado. |
| 3 | Verificar o campo de identificação do leito. | O número do leito é exibido corretamente como "Leito 12". |
| 4 | Verificar se o campo de leito está vazio ou ausente. | O campo não deve aparecer vazio, nulo ou sem identificação do destino. |

## Dados de Teste

- **Entrada válida:** Leito = 12.
- **Categoria do chamado:** Limpeza.
- **Perfil Visualizador:** Higiene.
- **Classe de equivalência validada:** Número de leito preenchido.
- **Resultados Esperados:** O chamado de limpeza é exibido no painel da equipe de Higiene com o número do leito preenchido corretamente, permitindo que o colaborador identifique o local de atendimento.