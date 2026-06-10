# Técnica: Partição de Equivalência (PE)

## CT-09 - Exibição de Chamado de Limpeza para Higiene (Aceite)

- **História de Usuário Relacionada:** Ricardo (Equipe de Higiene)
- **Tipo de Teste:** Aceite
- **Técnica Aplicada:** Partição de Equivalência
- **Pré-condições:** Existe um chamado ativo da categoria "Limpeza" registrado no sistema.

## Partições Consideradas

| Classe de Equivalência | Dados Representativos | Resultado Esperado |
|------------------------|----------------------|--------------------|
| Classe permitida para Higiene | "Limpeza", "Higienização" | O chamado deve aparecer no painel da equipe de Higiene. |
| Classe não permitida para Higiene | "Dor Forte", "Conforto" | O chamado não deve aparecer no painel da equipe de Higiene, pois pertence ao fluxo clínico da Enfermagem. |

Este caso de teste valida a classe permitida para Higiene, utilizando Categoria = "Limpeza" como representante dos chamados operacionais que devem ser exibidos no painel da equipe de Higiene.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|:----:|-----------------|--------------------|
| 1 | Acessar o painel operacional da equipe de Higiene. | O chamado de "Limpeza" é exibido no painel correspondente ao perfil Higiene. |
| 2 | Verificar as informações apresentadas no chamado. | O sistema apresenta corretamente o número do leito e o horário da solicitação. |
| 3 | Verificar se o chamado está disponível para atendimento operacional. | O chamado permanece disponível para a equipe de Higiene até que seja concluído conforme o fluxo definido. |

## Dados de Teste

- **Entrada válida para o perfil Higiene:** Categoria = "Limpeza".
- **Perfil Visualizador:** Higiene.
- **Classe de equivalência validada:** Chamado operacional permitido para Higiene.
- **Resultados Esperados:** O chamado de "Limpeza" é exibido corretamente no painel da equipe de Higiene, apresentando leito, horário da solicitação e disponibilidade para atendimento operacional.