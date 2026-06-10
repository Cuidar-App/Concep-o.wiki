# Técnica: Partição de Equivalência (PE)

## CT-10 - Ocultação de Chamado Clínico para Higiene (Controle de Falha)

- **História de Usuário Relacionada:** Ricardo (Equipe de Higiene)
- **Tipo de Teste:** Controle de Falha
- **Técnica Aplicada:** Partição de Equivalência
- **Pré-condições:** Existe um chamado clínico ativo da categoria "Dor Forte" registrado no sistema.

## Partições Consideradas

| Classe de Equivalência | Dados Representativos | Resultado Esperado |
|------------------------|----------------------|--------------------|
| Classe permitida para Higiene | "Limpeza", "Higienização" | O chamado deve aparecer no painel da equipe de Higiene. |
| Classe não permitida para Higiene | "Dor Forte", "Conforto" | O chamado não deve aparecer no painel da equipe de Higiene, pois pertence ao fluxo clínico da Enfermagem. |

Este caso de teste valida a classe não permitida para Higiene, utilizando Tipo_Chamado = "Dor Forte" como representante dos chamados clínicos que não devem ser exibidos no painel operacional da equipe de Higiene.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|:----:|-----------------|--------------------|
| 1 | Gerar um chamado clínico com Tipo_Chamado = "Dor Forte". | O chamado é registrado corretamente no sistema global. |
| 2 | Acessar o painel operacional da equipe de Higiene. | O chamado de "Dor Forte" não é exibido para o perfil Higiene. |
| 3 | Verificar a lista de chamados disponível para Higiene. | A lista exibe apenas chamados operacionais permitidos, como "Limpeza" ou "Higienização". |
| 4 | Verificar se houve notificação no painel de Higiene. | O sistema não gera alerta visual, sonoro ou vibração para o perfil Higiene em relação ao chamado clínico. |

## Dados de Teste

- **Entrada inválida para o perfil Higiene:** Tipo_Chamado = "Dor Forte".
- **Perfil Visualizador:** Higiene.
- **Classe de equivalência validada:** Chamado clínico não permitido para Higiene.
- **Resultados Esperados:** O chamado de "Dor Forte" é registrado no sistema, mas não é exibido no painel da equipe de Higiene. O sistema não deve gerar notificação, alerta ou disponibilidade de atendimento para esse perfil.