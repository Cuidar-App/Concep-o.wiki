## Restrições: As regras definem como o software se comportar em situações específicas.

* RN01 - Triagem Automática - Solicitações de infraestrutura (ex: lâmpada, ar-condicionado) devem ser enviadas diretamente à Manutenção, sem passar pela triagem da Enfermagem.
* RN02 - Escalonamento de Alerta - Se um chamado de "Emergência/Dor Forte" não for aceito em até 3 minutos, o sistema deve notificar automaticamente o Supervisor da ala.
* RN03 - Exclusividade de Chamado - Um chamado só pode ser "aceito" por um profissional por vez, evitando que dois enfermeiros se desloquem para a mesma tarefa.
* RN04 - Encerramento de Ciclo - O chamado só é considerado "Finalizado" quando o profissional confirma o atendimento no dispositivo (podendo exigir uma confirmação opcional do paciente).
* RN05 - Priorização Clínica - Chamados classificados como "Saúde/Socorro" sempre aparecerão no topo da lista da equipe, independentemente da ordem de chegada.

## As limitações que o projeto deve respeitar (técnicas, legais ou operacionais).

* RE01 (Segurança de Dados): O sistema deve estar em conformidade com a LGPD (Lei Geral de Proteção de Dados), garantindo que dados sensíveis do paciente não fiquem expostos em telas públicas.
* RE02 (Infraestrutura): A aplicação deve funcionar exclusivamente na rede Wi-Fi interna do hospital por questões de segurança cibernética.
* RE03 (Interface): O terminal do paciente deve ter interface de alta acessibilidade (ícones grandes e alto contraste) para atender pessoas com limitações visuais ou motoras.
* RE04 (Dispositivos): A versão para a equipe deve ser compatível com sistemas Android e iOS, cobrindo os modelos de smartphones e tablets homologados pelo hospital.

## Premissas: O que acreditamos ser verdade para que o projeto tenha sucesso.

* PR01 (Conectividade): Assume-se que o hospital possui cobertura de Wi-Fi estável em todas as áreas de internação e postos de enfermagem.
* PR02 (Adesão da Equipe): Parte-se do princípio de que os profissionais utilizarão dispositivos móveis (corporativos ou próprios) durante todo o turno de trabalho.
* PR03 (Integração): Premissa de que o sistema poderá consultar a base de dados do hospital (HIS) para identificar qual paciente ocupa qual leito, evitando cadastros manuais.
* PR04 (Treinamento): Assume-se que haverá um programa de capacitação para que pacientes e acompanhantes saibam operar o terminal no momento da internação.
