1. Solicitação de Itens de Conforto (Fluxo de Apoio)
Requisito: O sistema deve permitir que o paciente solicite itens que não exigem intervenção clínica, direcionando-os ao setor correto.

* Cenário: Paciente solicita água.
* Dado que o paciente está na interface "Menu de Conforto";
* Quando o paciente clica no ícone "Solicitar Água";
* Então o sistema deve encaminhar a notificação para a equipe de Nutrição/Copa;
* E não deve notificar a equipe de enfermagem;
* E deve exibir na tela do paciente: "Pedido de água enviado à Copa".

2. Triagem de Emergência (Fluxo Crítico)
Requisito: O sistema deve garantir que chamados de alta prioridade interrompam qualquer outra atividade da enfermagem.

* Cenário: Paciente aciona o botão de socorro.
* Dado que o paciente está em uma situação de mal-estar súbito;
* Quando o paciente pressiona o botão físico ou virtual "SOCORRO";
* Então o sistema deve disparar um alerta sonoro de volume máximo em todos os dispositivos da enfermagem da ala;
* E o painel central do posto de enfermagem deve exibir o leito em vermelho pulsante;
* E o sistema deve registrar o horário exato para fins de auditoria.

3. Gestão de Atendimento (Fluxo da Equipe)
Requisito: O sistema deve evitar que dois profissionais se desloquem para atender a mesma solicitação.

* Cenário: Enfermeiro aceita um chamado pendente.
* Dado que há uma lista de 3 chamados pendentes no aplicativo do enfermeiro;
* Quando o enfermeiro seleciona o chamado do "Leito 105" e clica em "Assumir";
* Então o chamado deve mudar o status para "Em Atendimento" imediatamente;
* E o chamado deve sumir da lista de pendentes dos outros membros da equipe;
* E o sistema deve atualizar a tela do paciente com a foto e nome do profissional que está a caminho.

4. Escalonamento por Inatividade (Regra de Segurança)
Requisito: O sistema deve garantir que nenhum paciente fique sem resposta por tempo excessivo.

* Cenário: Chamado de higiene não é atendido no tempo previsto.
* Dado que um chamado de "Limpeza de Leito" foi aberto há 20 minutos;
* E nenhum colaborador da equipe de higiene aceitou a tarefa;
* Quando o sistema verificar o tempo de espera (SLA);
* Então o sistema deve enviar uma notificação de "Alerta de SLA Excedido" para o Supervisor de Hotelaria;
* E o chamado deve mudar de cor (ex: de amarelo para laranja) na fila de prioridades.

5. Finalização e Feedback (Fluxo de Qualidade)
Requisito: O sistema deve coletar dados sobre a resolução do problema e satisfação do usuário.

* Cenário: Profissional encerra o atendimento no leito.
* Dado que o profissional terminou a tarefa solicitada pelo paciente;
Quando o profissional clica em "Concluir Atendimento" no seu dispositivo;
* Então o sistema deve registrar o tempo total de ciclo (da abertura ao fechamento);
* E deve disparar na tela do paciente uma pergunta de satisfação: "Sua solicitação foi atendida corretamente?".

