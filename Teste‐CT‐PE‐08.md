# Técnica: Partição de Equivalência (PE)

## CT-08 - Exibição de Chamado de Conforto para Enfermagem (Aceite)

- **História de Usuário Relacionada:** 2. Enfª. Cláudia (Enfermagem)
- **Tipo de Teste:** Aceite
- **Técnica Aplicada:** Partição de Equivalência
- **Pré-condições:** Existe um chamado ativo da categoria "Conforto" registrado no sistema.

## Partições Consideradas

| Classe de Equivalência | Dados Representativos | Resultado Esperado |
|------------------------|----------------------|--------------------|
| Classe permitida para Enfermagem | "Dor Forte", "Conforto" | O chamado deve aparecer no painel da enfermagem. |
| Classe proibida para Enfermagem | "Limpeza", "Higienização" | O chamado não deve aparecer no painel da enfermagem, conforme RN01. |

Este caso de teste valida a classe permitida para Enfermagem, utilizando Tipo_Chamado = "Conforto" como representante dos chamados clínicos que devem ser exibidos no painel da equipe de enfermagem.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|:----:|-----------------|--------------------|
| 1 | Atualizar o painel clínico da enfermagem com um chamado ativo de "Conforto". | O chamado de "Conforto" é exibido no painel da enfermagem. |
| 2 | Consultar os detalhes do chamado. | O sistema apresenta corretamente os dados do chamado para atendimento. |
| 3 | Verificar a disponibilidade do chamado no painel. | O chamado permanece disponível para a equipe de enfermagem até que seja aceito ou tratado conforme o fluxo definido. |

## Dados de Teste

- **Entrada válida para o perfil Enfermagem:** Tipo_Chamado = "Conforto".
- **Perfil Visualizador:** Enfermagem.
- **Classe de equivalência validada:** Chamado clínico permitido para Enfermagem.
- **Resultados Esperados:** O chamado de "Conforto" é exibido corretamente no painel da enfermagem, com seus dados disponíveis para atendimento.