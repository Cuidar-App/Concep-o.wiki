## Ações de controle baseadas em teste

### Testes de Regressão Visual

* **Descrição sucinta do teste:** Execução automatizada de verificação de interface garantindo que ícones e ativos estáticos sejam renderizados corretamente em variados tamanhos de tela.


* **Referência ao modo de falha:** Controla a falha F01 (Aplicativo não carrega os ícones visuais nos botões).



### Testes Automatizados de Interface (Responsividade de Clique)

* **Descrição sucinta do teste:** Simulação automatizada de interações de toque (*onClick/onTap*) nos botões para garantir que a seleção de assistência seja registrada pelo estado da aplicação.


* **Referência ao modo de falha:** Controla a falha F02 (Toque no botão não registra a seleção).



### Testes Exploratórios de Acessibilidade

* **Descrição sucinta do teste:** Validação manual e exploratória da interface com as configurações de "Fonte Grande" ativadas no sistema operacional do dispositivo.
* **Referência ao modo de falha:** Controla a falha F03 (Textos descritivos aparecem cortados ou sobrepostos).

### Testes Unitários no Componente de Estado (*Debounce*)

* **Descrição sucinta do teste:** Execução de suíte de testes unitários para confirmar que a interface bloqueia seleções simultâneas de múltiplas categorias durante o tempo de processamento.
* **Referência ao modo de falha:** Controla a falha F04 (Sistema permite selecionar múltiplas categorias simultaneamente).

### Testes de Performance e Análise de Memória

* **Descrição sucinta do teste:** Monitoramento contínuo (*profiling*) do consumo de memória do aplicativo durante a renderização da tela principal para identificar e corrigir vazamentos.
* **Referência ao modo de falha:** Controla a falha F05 (Tela do aplicativo congela ao renderizar botões).

### Testes de Integração de API (Retornos Assíncronos)

* **Descrição sucinta do teste:** Verificação automatizada garantindo que a resposta de sucesso (*callback*) enviada pelo backend é corretamente interpretada e exibida pelo frontend.
* **Referência ao modo de falha:** Controla a falha F06 (Mensagem de sucesso não é exibida na tela).

### Testes de Resiliência de Conexão WebSocket

* **Descrição sucinta do teste:** Simulação de interrupções curtas na conexão de rede para assegurar que a escuta de atualização de status do chamado se recupere automaticamente.
* **Referência ao modo de falha:** Controla a falha F07 (Status do chamado congela em "Aguardando").

### Testes Unitários no Gerenciador de Estado Local

* **Descrição sucinta do teste:** Validação da lógica interna do frontend para garantir que a alteração do banco de dados reflita a transição para "Concluído" no aplicativo do paciente.
* **Referência ao modo de falha:** Controla a falha F08 (Status não transita para "Concluído" no app).

### Testes Exploratórios Simulando Queda de Rede

* **Descrição sucinta do teste:** Desativação intencional da rede (Modo Avião) durante o envio de um pedido, validando a exibição obrigatória da mensagem de erro e validação de *timeout*.
* **Referência ao modo de falha:** Controla a falha F09 (App exibe sucesso no envio mesmo sem conexão).

### Testes de Automação de API (Idempotência)

* **Descrição sucinta do teste:** Disparo de múltiplas requisições simultâneas idênticas para a mesma rota de abertura de chamado, assegurando que o backend processe apenas a primeira.
* **Referência ao modo de falha:** Controla a falha F10 (Envio de múltiplos chamados em toques rápidos).

### Testes Ponta a Ponta de Renderização Condicional

* **Descrição sucinta do teste:** Automação validando se a classe CSS de cor vermelha é estritamente aplicada no painel quando o *payload* do chamado contiver a flag de prioridade clínica máxima.
* **Referência ao modo de falha:** Controla a falha F11 (Chamado de "Dor Forte" exibido na cor padrão).

### Testes de Integração com Hardware Físico (Vibração)

* **Descrição sucinta do teste:** Execução de chamados de urgência utilizando um *farm* de dispositivos móveis reais para confirmar o acionamento da API nativa de vibração.
* **Referência ao modo de falha:** Controla a falha F12 (Dispositivo não vibra em chamados de urgência).

### Testes de Usabilidade e Ciclo de Vida de Componentes

* **Descrição sucinta do teste:** Rastreamento do ciclo de vida dos componentes React/Angular para assegurar que eventos de re-renderização não desativem os botões de aceite da interface.
* **Referência ao modo de falha:** Controla a falha F13 (Função "Aceite" falha ao ser tocada).

### Testes de Layout Simulando Fila de Chamados

* **Descrição sucinta do teste:** Injeção de múltiplos chamados críticos simultâneos via automação para validar se a estrutura de empilhamento visual da interface mantém todos os itens visíveis.
* **Referência ao modo de falha:** Controla a falha F14 (Alerta urgente sobrepõe outro alerta crítico).

### Testes de Carga no Servidor de Mensageria

* **Descrição sucinta do teste:** Aplicação de estresse no serviço responsável pela comunicação em tempo real, validando o envio ininterrupto de atualizações sem necessidade de recarregamento da página.
* **Referência ao modo de falha:** Controla a falha F15 (Painel não recebe chamados sem atualização manual).

### Testes de Integração de Consultas (Filtro por Setor)

* **Descrição sucinta do teste:** Validação da extração de dados no banco, garantindo que usuários com perfil "Enfermagem" recebam listas excluindo sumariamente chamados com a categoria "Limpeza".
* **Referência ao modo de falha:** Controla a falha F16 (Chamados de "Limpeza" aparecem para enfermagem).

### Testes Unitários no Microsserviço de Roteamento

* **Descrição sucinta do teste:** Execução de matriz de testes cobrindo todas as categorias de entrada para atestar que os algoritmos direcionam o fluxo de urgência exclusivamente para o painel clínico adequado.
* **Referência ao modo de falha:** Controla a falha F17 (Urgências classificadas erroneamente como "Conforto").

### Testes de Concorrência de Acesso a Banco de Dados

* **Descrição sucinta do teste:** Simulação de duas requisições de "Aceite" no exato mesmo milissegundo para validar a implementação de bloqueios (*locks*) otimistas ou pessimistas no banco de dados.
* **Referência ao modo de falha:** Controla a falha F18 (Dois profissionais aceitam o mesmo chamado simultaneamente).

### Testes de Robustez com Interrupções de Ciclo

* **Descrição sucinta do teste:** Abortar abruptamente a conexão do cliente durante o fluxo de criação do chamado, validando o *rollback* da transação para impedir a criação de registros incompletos.
* **Referência ao modo de falha:** Controla a falha F19 (Chamado incompleto gerado se a tela é desligada).

### Testes de Mensageria com Múltiplos Subscritos

* **Descrição sucinta do teste:** Abertura de sessões em três navegadores distintos. Ao realizar o "Aceite" em um, validar se o sinal de *broadcast* oculta imediatamente o chamado nos outros dois.
* **Referência ao modo de falha:** Controla a falha F20 (Chamado aceito não desaparece do painel dos demais).

### Automação de Testes de Contrato de API (Schema Validation)

* **Descrição sucinta do teste:** Confirmação da presença obrigatória do campo "Número do Leito" no *payload* final retornado pelas junções (*JOINs*) das tabelas de solicitação e internação.
* **Referência ao modo de falha:** Controla a falha F21 (Campo "Número do Leito" aparece em branco).

### Testes Unitários de Formatação de Data/Hora

* **Descrição sucinta do teste:** Validação de funções auxiliares de formatação de localidade (locale/timezone), garantindo a exibição cronológica compatível com a região do hospital.
* **Referência ao modo de falha:** Controla a falha F22 (Fuso horário divergente do local).

### Testes de Autorização em Perfis Não-Clínicos

* **Descrição sucinta do teste:** Simulação de acesso com credenciais da equipe de Higiene, assegurando que o sistema confira as permissões (RBAC) necessárias para ativar a ação de conclusão do chamado.
* **Referência ao modo de falha:** Controla a falha F23 (Botão "Concluído" fica inativo).

### Testes de Segurança e Verificação de Objetos de Transferência (DTOs)

* **Descrição sucinta do teste:** Inspeção da resposta da rede (*Network payload*) no painel de apoio para certificar que os dados clínicos do paciente foram omitidos e apenas dados logísticos são retornados.
* **Referência ao modo de falha:** Controla a falha F24 (Informações clínicas aparecem no painel da Higiene).

### Testes Exploratórios de Resolução e Media Queries

* **Descrição sucinta do teste:** Redimensionamento de janela do navegador e emulação de monitores de baixa resolução (ex: 1024x768) para checar o colapso e a funcionalidade da interface legada.
* **Referência ao modo de falha:** Controla a falha F25 (Painel não se ajusta a monitores antigos).

### Testes de Integração Direta no Banco (Campos Obrigatórios)

* **Descrição sucinta do teste:** Tentativa de inserção direta de registros via automação SQL omitindo o parâmetro temporal, validando se o banco de dados rejeita a operação.
* **Referência ao modo de falha:** Controla a falha F26 (Hora de abertura não é gravada no banco).

### Testes de Validação de Origem de Metadados Temporais

* **Descrição sucinta do teste:** Alteração manual da hora no sistema operacional do dispositivo cliente e posterior finalização do chamado, validando se o sistema ignora o horário fraudado e adota o carimbo de tempo do servidor.
* **Referência ao modo de falha:** Controla a falha F27 (Tempo registrado baseia-se no relógio do dispositivo).

### Testes de Violação de Restrições (*Constraints*) do Banco

* **Descrição sucinta do teste:** Execução de scripts de atualização tentando atribuir um horário de conclusão inferior ao horário de abertura para assegurar o funcionamento das restrições de integridade lógicas.
* **Referência ao modo de falha:** Controla a falha F28 (Conclusão salva com data anterior à abertura).

### Testes de Transição de Estado da Rede e Sincronização

* **Descrição sucinta do teste:** Simulação de trabalho em modo offline finalizando chamados. O teste valida se os dados persistem localmente e se sincronizam em segundo plano ao reconectar.
* **Referência ao modo de falha:** Controla a falha F29 (Ação offline nunca é sincronizada com o servidor).

### Testes de Estresse de Inserção de Registros de Auditoria

* **Descrição sucinta do teste:** Envio agressivo de eventos de conclusão simultâneos para avaliar a política de chaves primárias e impedir a replicação indevida na tabela de histórico.
* **Referência ao modo de falha:** Controla a falha F30 (Múltiplos registros inseridos por atualizações de tela).