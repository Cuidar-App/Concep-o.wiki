## Tabela FMEA

| Ref. | Função / Critério de Aceite | Modo de Falha do Produto | Efeito da Falha | Causa Potencial | S | O | D | RPN | Ação Recomendada |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| F01 | Renderizar 4 categorias com ícones. | O aplicativo não carrega os ícones visuais nos botões. | Paciente não consegue identificar a opção correta. | Falha no carregamento dos ativos estáticos no frontend. | 7 | 3 | 2 | 42 | Testes de regressão visual. |
| F02 | Seleção de motivo de assistência. | O toque no botão não registra a seleção. | A solicitação não é processada. | Erro no mapeamento de eventos de clique (onClick). | 8 | 4 | 3 | 96 | Testes automatizados de interface. |
| F03 | Exibição de textos grandes. | Os textos descritivos aparecem cortados. | Dificuldade de leitura. | Falta de adaptação responsiva para fontes maiores. | 6 | 5 | 2 | 60 | Testes exploratórios de acessibilidade. |
| F04 | Seleção de categoria única. | O sistema permite selecionar múltiplas categorias simultaneamente. | Envio de carga de dados corrompida ao backend. | Ausência de bloqueio de estado (debounce). | 5 | 4 | 3 | 60 | Testes unitários no componente de estado. |
| F05 | Exibição da interface principal. | A tela do aplicativo congela ao renderizar botões. | Impossibilidade total de uso pelo paciente. | Vazamento de memória no componente principal. | 8 | 3 | 4 | 96 | Testes de performance e análise de memória. |
| F06 | Confirmação de envio. | A mensagem de sucesso não é exibida na tela. | Paciente clica repetidamente, gerando duplicidade. | Falha de retorno assíncrono da API para a interface. | 7 | 4 | 2 | 56 | Testes de integração de API (retornos assíncronos). |
| F07 | Atualização de status. | O status do chamado congela em "Aguardando". | Quebra de confiança no sistema. | Falha na conexão WebSocket de escuta de estado. | 8 | 5 | 3 | 120 | Testes de resiliência de conexão. |
| F08 | Transição para Concluído. | O status não transita para "Concluído" no app. | Paciente acredita que o fluxo falhou. | Erro de lógica no gerenciador de estados local. | 5 | 3 | 2 | 30 | Testes unitários no gerenciador de estado. |
| F09 | Tratamento de falha de rede. | App exibe sucesso no envio mesmo sem conexão. | Falso positivo: aguarda socorro não registrado. | Ausência de validação de código HTTP e timeout. | 10 | 4 | 4 | 160 | Testes exploratórios simulando queda de rede. |
| F10 | Prevenção de duplicidade. | Envio de múltiplos chamados em toques rápidos. | Poluição da fila de atendimento no painel. | Falta de idempotência na API de recebimento. | 6 | 6 | 2 | 72 | Testes de automação de API (envios concorrentes). |
| F11 | Alerta visual de urgência. | Chamado de "Dor Forte" exibido na cor padrão. | Atraso no socorro crítico por falha na priorização. | Falha no mapeamento de marcadores no frontend. | 10 | 3 | 3 | 90 | Testes ponta a ponta (renderização condicional). |
| F12 | Vibração contínua. | O dispositivo não vibra em chamados de urgência. | Profissional não percebe o chamado. | API nativa de vibração não invocada corretamente. | 9 | 4 | 3 | 108 | Testes de integração com hardware físico. |
| F13 | Aceite em um toque. | A função "Aceite" falha ao ser tocada. | Atraso no fluxo operacional. | Conflito de renderização desativando eventos. | 7 | 5 | 3 | 105 | Testes de usabilidade e ciclo de vida de componentes. |
| F14 | Exibição de chamados. | Alerta urgente sobrepõe outro alerta crítico. | Perda de visibilidade de paciente solicitante. | Lógica de empilhamento (Z-index) mal configurada. | 9 | 3 | 4 | 108 | Testes de layout simulando fila de chamados. |
| F15 | Sincronização em tempo real. | Painel não recebe chamados sem atualização manual. | Perda do monitoramento em tempo real. | Queda do serviço de mensageria contínua. | 10 | 4 | 5 | 200 | Testes de carga no servidor de mensageria. |
| F16 | RN01: Filtro de Higiene. | Chamados de "Limpeza" aparecem para enfermagem. | Equipe perde tempo triando demandas operacionais. | Falha na consulta de filtragem do banco de dados. | 6 | 5 | 3 | 90 | Testes de integração (consultas com restrição). |
| F17 | Roteamento de Urgência. | Urgências são classificadas erroneamente como "Conforto". | Subnotificação de caso crítico. | Falha no algoritmo de parametrização da requisição. | 10 | 3 | 4 | 120 | Testes unitários no microsserviço de roteamento. |
| F18 | Aceite Concorrente. | Dois profissionais aceitam o mesmo chamado simultaneamente. | Duplicidade de esforço operacional. | Ausência de controle de concorrência no banco. | 5 | 6 | 4 | 120 | Testes de concorrência com acessos simultâneos. |
| F19 | Cancelamento automático. | Chamado incompleto gerado se a tela é desligada. | Sobrecarga de alarmes falsos na equipe. | Tratamento incorreto de conexões abortadas. | 6 | 4 | 3 | 72 | Testes de robustez com interrupções de ciclo. |
| F20 | Ocultação de chamado assumido. | Chamado aceito não desaparece do painel dos demais. | Poluição visual permanente nos dispositivos. | Falha na transmissão de atualização para outros clientes. | 7 | 5 | 3 | 105 | Testes de mensageria com múltiplos subscritos. |
| F21 | Identificação do leito. | Campo "Número do Leito" aparece em branco. | Colaborador não identifica o destino. | Falha no cruzamento de tabelas no backend. | 8 | 4 | 2 | 64 | Automação de testes de contrato de API. |
| F22 | Exibição da hora exata. | Fuso horário divergente do local. | Confusão na organização cronológica da fila. | Falta de formatação de localidade no frontend. | 5 | 6 | 2 | 60 | Testes unitários de formatação de data/hora. |
| F23 | Ação de Conclusão. | Botão "Concluído" fica inativo. | Fila de limpeza acumula chamados resolvidos. | Falha de controle de acesso (perfil operacional). | 7 | 4 | 3 | 84 | Testes de autorização (perfis não-clínicos). |
| F24 | Proteção de Dados. | Informações clínicas aparecem no painel da Higiene. | Exposição indevida de dados sensíveis. | Uso de endpoint genérico (sem segmentação). | 9 | 2 | 4 | 72 | Testes de segurança e verificação de objetos (DTOs). |
| F25 | Responsividade do Painel. | Painel não se ajusta a monitores antigos. | Dificuldade de operação em equipamentos legados. | Folhas de estilo sem regras de adaptação. | 5 | 5 | 2 | 50 | Testes exploratórios de resolução. |
| F26 | Registro de abertura. | Hora de abertura não é gravada no banco. | Impossibilidade de auditar o tempo de espera. | Ausência do parâmetro de marcação temporal na inserção. | 7 | 4 | 4 | 112 | Testes de integração direta no banco. |
| F27 | Registro de conclusão (SLA). | Tempo registrado baseia-se no relógio do dispositivo. | Inconsistência e manipulação de métricas. | Uso de função temporal local em vez do banco. | 8 | 5 | 4 | 160 | Testes de validação de origem de metadados temporais. |
| F28 | Integridade temporal. | Conclusão salva com data anterior à abertura. | Corrupção de relatórios e cálculos. | Ausência de restrição de ordem cronológica no banco. | 6 | 2 | 3 | 36 | Testes de violação de restrições do banco de dados. |
| F29 | Sincronização de encerramento. | Ação offline nunca é sincronizada com o servidor. | Chamado ativo permanentemente, distorcendo métricas. | Falta de armazenamento local e fila de sincronização. | 8 | 5 | 5 | 200 | Testes de transição de estado da rede (Service Workers). |
| F30 | Duplicação de logs. | Múltiplos registros inseridos por atualizações de tela. | Crescimento descontrolado do banco de dados. | Falha na validação de unicidade da chave primária. | 5 | 6 | 4 | 120 | Testes de estresse de inserção de registros. |

Matriz FMEA:

Representação gráfica da criticidade baseada no cruzamento de Severidade e Ocorrência dos modos de falha identificados.

| Ocorrência \ Severidade | Baixa (1-3) | Média (4-6) | Alta (7-8) | Crítica (9-10) |
| :--- | :--- | :--- | :--- | :--- |
| **Frequente (7-10)** | | | | |
| **Ocasional (4-6)** | | F03, F04, F10, F16, F18, F19, F22, F25, F30 | F02, F06, F07, F13, F20, F21, F23, F26, F27, F29 | F09, F12, F15 |
| **Rara (1-3)** | | F08, F28 | F01, F05 | F11, F14, F17, F24 |

