# Plano de Qualidade: Sistema de Gestão de Chamados Hospitalares

### 1. Funcionalidade e Completude (Adequação Funcional): O objetivo aqui é garantir que o sistema faça tudo o que foi planejado no levantamento de requisitos.

* Meta: 100% das funcionalidades principais (abertura de chamado, triagem automática e encerramento) devem estar operacionais na versão de entrega.
* Critério de Aceitação: O sistema deve direcionar corretamente um pedido de "Limpeza" para a equipe de Higiene e um "Pedido de Água" para a Copa, sem passar pela enfermagem.

### 2. Confiabilidade e Tolerância a Falhas: Em um hospital, o sistema não pode simplesmente "parar".
* Disponibilidade: O sistema deve limitar o tempo total de "estado de indisponibilidade" (travamentos de banco de dados, falhas de autenticação ou crash do app - saída inesperada) a no máximo 43 minutos por mês (equivalente a 99,9%).
* Recuperabilidade: Após uma falha de execução que leve ao reinício do serviço, o sistema deve restaurar a integridade dos dados e o estado dos chamados pendentes em menos de 30 segundos.
* Métrica: Máximo de 0 falhas críticas (erros graves) internas por mês que resultem em interrupção total das operações de abertura de chamados.

### 3. Usabilidade e Adesão: O software precisa ser útil e fácil, especialmente para pacientes idosos e enfermeiros sob estresse.

* Estética e Operação: A interface do paciente deve ter botões grandes, acessíveis e ícones claros (Ex.: um ícone de gota para água).
* Feedback: O paciente deve receber uma confirmação visual imediata de que seu chamado foi aceito ("Enfermeiro João está a caminho").

### 4. Desempenho e Eficiência: O tempo de resposta é crucial para evitar a ansiedade do paciente.

* Tempo de Resposta: O tempo de processamento interno do servidor (latência de software) para o roteamento de um chamado não deve exceder 200ms (milissegundos).
* Capacidade: O software deve processar até 200 requisições de chamados simultâneas mantendo o tempo de resposta interno estável, sem degradação da performance da aplicação.

### 5. Segurança da Informação: Dados de pacientes são sensíveis e exigem cuidado rigoroso.

* Confidencialidade: Apenas a equipe logada pode ver o nome e o leito do paciente ou outro tipo de dados.
* Autenticidade: O sistema deve exigir login biométrico ou por crachá (Cartão de identificação - NFC) para os profissionais assumirem chamados.
* Integridade: O registro de tempo de atendimento (SLA - Service Level Agreement, Acordo de Nível de Serviço) não pode ser editado manualmente para "maquiar" resultados.

### 6. Manutenibilidade e Correção: O código precisa ser limpo para que correções sejam rápidas.

* Correção de Bugs: Bugs de prioridade alta (que afetam o fluxo de atendimento) devem ser corrigidos em até 24 horas.
* Modularidade: O sistema deve ser construído de forma que a adição de um novo setor (Ex.: Manutenção) não afete o funcionamento dos setores já existentes.