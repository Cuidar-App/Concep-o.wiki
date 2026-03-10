O QUE FOI SOLICITADO PELO PROFESSOR: A página deverá obrigatoriamente conter:

1. Índice pretendido para os atributos de qualidade relevantes

* Identificação dos atributos relevantes para o projeto, com uma breve justificativa
* Definição de metas quantitativas ou critérios mensuráveis para cada atributo.

2. Metodologia para validação do índice obtido

* Descrição das métricas utilizadas.
* Ferramentas ou procedimentos de medição.

## Plano de Qualidade: Sistema de Gestão de Chamados Hospitalares

1. Funcionalidade e Completude (Adequação Funcional): O objetivo aqui é garantir que o sistema faça tudo o que foi planejado no levantamento de requisitos.

* Meta: 100% das funcionalidades principais (abertura de chamado, triagem automática e encerramento) devem estar operacionais na versão de entrega.
* Critério de Aceitação: O sistema deve direcionar corretamente um pedido de "Limpeza" para a equipe de Higiene e um "Pedido de Água" para a Copa, sem passar pela enfermagem.

2. Confiabilidade e Tolerância a Falhas: Em um hospital, o sistema não pode simplesmente "parar".
* Disponibilidade: O sistema deve estar ativo 99.9% do tempo.
* Recuperabilidade: Caso ocorra uma queda de conexão, o sistema deve retomar o status exato dos chamados pendentes em menos de 30 segundos após a reconexão.
* Métrica: Máximo de 0 falhas críticas (aquelas que impedem a abertura de chamados) por mês.

3. Usabilidade e Adesão: O software precisa ser útil e fácil, especialmente para pacientes idosos e enfermeiros sob estresse.

* Estética e Operação: A interface do paciente deve ter botões grandes e ícones claros (Ex.: um ícone de gota para água).
* Feedback: O paciente deve receber uma confirmação visual imediata de que seu chamado foi aceito ("Enfermeiro João está a caminho").

4. Desempenho e Eficiência: O tempo de resposta é crucial para evitar a ansiedade do paciente.

* Tempo de Resposta: A notificação no dispositivo da equipe deve chegar em até 2 segundos após o clique do paciente.
* Capacidade: O sistema deve suportar até 200 chamados simultâneos sem apresentar lentidão (latência).

5. Segurança da Informação: Dados de pacientes são sensíveis e exigem cuidado rigoroso.

* Confidencialidade: Apenas a equipe logada pode ver o nome e o leito do paciente.
* Autenticidade: O sistema deve exigir login biométrico ou por crachá (NFC) para os profissionais assumirem chamados.
* Integridade: O registro de tempo de atendimento (SLA) não pode ser editado manualmente para "maquiar" resultados.

6. Manutenibilidade e Correção: O código precisa ser limpo para que correções sejam rápidas.

* Correção de Bugs: Bugs de prioridade alta (que afetam o fluxo de atendimento) devem ser corrigidos em até 24 horas.
* Modularidade: O sistema deve ser construído de forma que a adição de um novo setor (Ex.: Manutenção) não afete o funcionamento dos setores já existentes.