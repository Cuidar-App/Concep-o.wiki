# Técnica: Partição de Equivalência (PE)

## CT-12 - Ocultação de Dados Clínicos para Higiene (Controle de Falha)

- **História de Usuário Relacionada:** Ricardo (Equipe de Higiene)
- **Tipo de Teste:** Controle de Falha
- **Técnica Aplicada:** Partição de Equivalência
- **Pré-condições:** Existe um chamado de limpeza registrado no sistema e Ricardo está autenticado no painel da equipe de Higiene.

## Partições Consideradas

| Classe de Equivalência | Dados Representativos | Resultado Esperado |
|------------------------|----------------------|--------------------|
| Classe permitida para Higiene | Dados logísticos: número do leito, horário da solicitação, categoria do chamado e status operacional | O sistema deve exibir apenas as informações necessárias para execução do atendimento de Higiene. |
| Classe proibida para Higiene | Dados clínicos do paciente: diagnóstico, sintomas, observações clínicas, medicações ou informações sensíveis | O sistema não deve exibir dados clínicos no painel da equipe de Higiene, conforme RNF06. |

Este caso de teste valida a classe proibida para o perfil Higiene, verificando se os dados clínicos do paciente são ocultados quando o chamado visualizado pertence ao fluxo operacional de limpeza.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|:----:|-----------------|--------------------|
| 1 | Ricardo acessa os detalhes de um chamado de limpeza no painel da equipe de Higiene. | O sistema exibe apenas informações operacionais necessárias ao atendimento. |
| 2 | Verificar os dados apresentados no chamado. | O sistema apresenta dados logísticos, como número do leito, horário da solicitação, categoria e status. |
| 3 | Verificar se há dados clínicos do paciente no painel. | Nenhum dado clínico é exibido para o perfil Higiene. |
| 4 | Confirmar a segregação das informações exibidas. | O painel mantém a separação entre informações operacionais e informações clínicas, garantindo conformidade com a RNF06. |

## Dados de Teste

- **Entrada:** Chamado de Limpeza.
- **Perfil Visualizador:** Higiene.
- **Classe de equivalência validada:** Dados clínicos proibidos para o perfil Higiene.
- **Dados permitidos esperados:** Número do leito, horário da solicitação, categoria do chamado e status operacional.
- **Dados proibidos esperados:** Diagnóstico, sintomas, observações clínicas, medicações ou qualquer informação sensível do paciente.
- **Resultados Esperados:** O sistema exibe apenas dados logísticos para o perfil Higiene e oculta qualquer dado clínico do paciente, mantendo conformidade com a RNF06 e com a segregação de informações por perfil.