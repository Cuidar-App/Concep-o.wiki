#  Modelagem de Casos de Teste - AppCuidar+

Índice central de modelagem de testes. Esta página documenta as estratégias de validação de qualidade, agrupando os casos de teste pelas técnicas de caixa preta aplicadas no escopo do projeto.

Selecione um caso de teste abaixo para visualizar suas pré-condições, cenários, passos e dados de entrada detalhados.

--- 

###  Particionamento de Equivalência (PE)

* [[Validação de Categorias de Solicitação do Paciente (Aceite)|Teste‐CT‐TD‐01]]
* [[Filtro de Chamados de Higiene na Visão da Enfermagem (Controle de Falha)|Teste‐CT‐PE‐02]]
* [[Solicitação de Conforto pelo Paciente (Aceite)|Teste‐CT‐PE‐03]]
* [[Solicitação de Dúvidas pelo Paciente (Aceite)|Teste‐CT‐PE‐04]]
* [[Bloqueio de Categoria Inexistente (Controle de Falha)|Teste‐CT‐PE‐05]]
* [[Bloqueio de Categoria Nula (Controle de Falha)|Teste‐CT‐PE‐06]]
* [[Exibição de Chamado de Dor Forte para Enfermagem (Aceite)|Teste‐CT‐PE‐07]]
* [[Exibição de Chamado de Conforto para Enfermagem (Aceite)|Teste‐CT‐PE‐08]]
* [[Exibição de Chamado de Limpeza para Higiene (Aceite)|Teste‐CT‐AVB‐09]]
* [[Ocultação de Chamado Clínico para Higiene (Controle de Falha)|Teste‐CT‐AVB‐10]]
* [[Exibição do Número do Leito para Higiene (Aceite)|Teste‐CT‐AVB‐11]]
* [[Ocultação de Dados Clínicos para Higiene (Controle de Falha)|Teste‐CT‐PE‐12]]

###  Análise de Valor de Borda (AVB)

* [[Transição de Status do Chamado do Paciente (Aceite)|Teste‐CT‐AVB‐01]]
* [[Registro do Tempo de Atendimento da Higiene (Controle de Falha)|Teste‐CT‐AVB‐02]]
* [[Aceite do Chamado na Borda Inicial do Atendimento (Aceite)|Teste‐CT‐AVB‐03]]
* [[Conclusão na Borda Final do Fluxo (Aceite)|Teste‐CT‐AVB‐04]]
* [[Validação do Menor Número de Leito Permitido (Aceite)|Teste‐CT‐AVB‐05]]
* [[Validação da Primeira Atualização de Status (Aceite)|Teste‐CT‐AVB‐06]]
* [[Tempo de Atendimento na Borda de 1 Segundo (Aceite)|Teste‐CT‐AVB‐07]]
* [[Tempo de Atendimento na Borda Superior de SLA (Controle de Falha)|Teste‐CT‐AVB‐08]]
* [[Validação de Horário Cronológico Mínimo (Controle de Falha)|Teste‐CT‐AVB‐09]]
* [[Sincronização no Limite de RNF01 (Aceite)|Teste‐CT‐AVB‐10]]
* [[Sincronização Exatamente no Limite Máximo (Controle de Falha)|Teste‐CT‐AVB‐11]]
* [[Transição Imediata para Concluído sem Estado Intermediário (Controle de Falha)|Teste‐CT‐AVB‐12]]

###  Tabela de Decisão (TD)

* [[Regras de Notificação e Núcleos para Enfermagem (Aceite)|Teste‐CT‐TD‐01]]
* [[Visibilidade e Atendimento de Chamados por Perfil (Controle de Falha)|Teste‐CT‐TD‐02]]
* [[Exposição de Chamado de Conforto para Enfermagem|Teste‐CT‐TD‐03]]
* [[Ausência de Vibração para Chamado de Conforto|Teste‐CT‐TD‐04]]
* [[Ocultação de Chamado de Limpeza para Enfermagem|Teste‐CT‐TD‐05]]
* [[Visualização Exclusiva de Limpeza para Higiene|Teste‐CT‐TD‐06]]
* [[Tratamento de Tipo de Chamado Desconhecido|Teste‐CT‐TD‐07]]
* [[Ausência de Alerta para Dados Inválidos|Teste‐CT‐TD‐08]]
* [[Priorização Visual de Dor Forte|Teste‐CT‐TD‐09]]
* [[Encerramento de Alerta após Aceite|Teste‐CT‐TD‐10]]
* [[Separação de Chamados por Perfil|Teste‐CT‐TD‐11]]
* [[Validação Simultânea das Quatro Regras da Matriz|Teste‐CT‐TD‐12]]