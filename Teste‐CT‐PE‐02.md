# Técnica: Partição de Equivalência (PE)

## CT-02 - Filtro de Chamados de Higiene na Visão da Enfermagem (Controle de Falha)

- **História de Usuário Relacionada:** 2. Enfª. Cláudia (Enfermagem) e RN01
- **Tipo de Teste:** Controle de Falha
- **Técnica Aplicada:** Partição de Equivalência
- **Pré-condições:** Um paciente abriu um chamado da categoria "Limpeza/Higiene".

## Partições Consideradas

| Classe de Equivalência | Dados Representativos | Resultado Esperado |
|------------------------|----------------------|--------------------|
| Classe permitida para Enfermagem | "Dor Forte", "Conforto" | O chamado deve aparecer na lista da enfermagem. |
| Classe proibida para Enfermagem | "Limpeza", "Higienização" | O chamado não deve aparecer na lista da enfermagem, conforme RN01. |

Este caso de teste valida a classe proibida para Enfermagem, utilizando o Tipo_Chamado = "Limpeza" como representante da partição inválida para esse perfil.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|:----:|-----------------|--------------------|
| 1 | Um paciente realiza uma solicitação com o motivo "Limpeza". | O chamado é registrado corretamente no sistema global. |
| 2 | A Enfermeira Cláudia atualiza a lista de chamados no dispositivo da área hospitalar. | O chamado de "Limpeza" não é exibido na lista da enfermagem, conforme a RN01. |
| 3 | Verificar se houve geração de notificação para a enfermagem. | O sistema não gera alerta visual, sonoro ou vibração para o perfil Enfermagem. |
| 4 | Verificar se a lista da enfermagem contém apenas chamados permitidos. | A lista permanece vazia ou exibe somente chamados clínicos permitidos, como "Dor Forte" e "Conforto". |

## Dados de Teste

- **Entrada da classe proibida:** Tipo_Chamado = "Limpeza".
- **Perfil Visualizador:** Enfermagem.
- **Classe de equivalência validada:** Chamado operacional não permitido para Enfermagem.
- **Resultados Esperados:** O chamado de limpeza é registrado no sistema, mas não é exibido no painel da enfermagem. O sistema também não deve gerar alerta visual, sonoro ou vibração para esse perfil.