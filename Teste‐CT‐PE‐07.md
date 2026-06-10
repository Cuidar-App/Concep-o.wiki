# Técnica: Partição de Equivalência (PE)

## CT-07 - Exibição de Chamado de Dor Forte para Enfermagem (Aceite)

- **História de Usuário Relacionada:** 2. Enfª. Cláudia (Enfermagem)
- **Tipo de Teste:** Aceite
- **Técnica Aplicada:** Partição de Equivalência
- **Pré-condições:** Existe um chamado ativo da categoria "Dor Forte" registrado no sistema.

## Partições Consideradas

| Classe de Equivalência | Dados Representativos | Resultado Esperado |
|------------------------|----------------------|--------------------|
| Classe permitida para Enfermagem | "Dor Forte", "Conforto" | O chamado deve aparecer no painel da enfermagem. |
| Classe não permitida para Enfermagem | "Limpeza", "Higienização" | O chamado não deve aparecer no painel da enfermagem, conforme RN01. |

Este caso de teste valida a classe permitida para Enfermagem, utilizando Tipo_Chamado = "Dor Forte" como representante dos chamados clínicos que devem ser exibidos no painel da equipe de enfermagem.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|:----:|-----------------|--------------------|
| 1 | Atualizar o painel da enfermagem com um chamado ativo de "Dor Forte". | O chamado de "Dor Forte" é exibido no painel clínico da enfermagem. |
| 2 | Verificar a identificação visual do chamado no painel. | O chamado aparece com prioridade adequada para atendimento clínico. |
| 3 | Verificar se o chamado permanece disponível para a equipe de enfermagem. | O sistema mantém o chamado visível para o perfil Enfermagem até que seja aceito ou tratado conforme o fluxo definido. |

## Dados de Teste

- **Entrada válida para o perfil Enfermagem:** Tipo_Chamado = "Dor Forte".
- **Perfil Visualizador:** Enfermagem.
- **Classe de equivalência validada:** Chamado clínico permitido para Enfermagem.
- **Resultados Esperados:** O chamado de "Dor Forte" é exibido corretamente no painel clínico da enfermagem, com prioridade adequada e visibilidade para o perfil responsável pelo atendimento.