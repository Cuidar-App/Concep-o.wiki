# Controle de Risco — Cuidar+

> **Referência:** Página complementar à [Análise e Controle de Risco de Produto](./Analise-e-Controle-de-Risco-de-Produto)  
> Todas as ações de controle são baseadas em **testes verificáveis**, seguindo a metodologia FMEA de produto.

---

## Critérios de priorização dos testes

Os testes foram priorizados pelo **RPN (Risk Priority Number)**. Modos com RPN ≥ 100 devem ser cobertos antes do primeiro release em produção. Modos com RPN 50–99 devem ser cobertos antes do encerramento do sprint corrente.

---

## Ações de Controle Baseadas em Teste

---

### TC-01 — Validação de Intervalo Fisiológico de Sinais Vitais
- **Modo de falha controlado (Nº 1):** Falha no registro de sinais vitais (pressão arterial / temperatura)  
- **RPN:** 108   
- **Descrição do teste:** Submeter ao formulário de triagem valores de pressão arterial e temperatura fora dos limites fisiológicos aceitos (ex.: PA = 0/0, 999/999; temperatura = 20 °C, 50 °C). Verificar que o sistema rejeita os valores com mensagem de erro específica e não salva o registro. Em seguida, submeter valores limítrofes válidos (ex.: PA 60/40, 200/130; temperatura 33 °C, 42 °C) e verificar que são aceitos.  
- **Tipo:** Unitário / Boundary Value Analysis  
- **Critério de aceite:** 100 % dos valores inválidos rejeitados antes da persistência; 0 falsos positivos em valores fisicamente plausíveis.

---

### TC-02 — Acurácia do Algoritmo de Classificação de Urgência (Protocolo Manchester)
- **Modo de falha controlado (Nº 2):** Classificação de urgência atribuída incorretamente  
- **RPN:** 120   
- **Descrição do teste:** Executar 30 cenários documentados na tabela de decisão do Protocolo de Manchester, cobrindo combinações de sinais vitais críticos (ex.: PA sistólica < 90 + temperatura > 39,5 + queixa de dor torácica). Comparar saída do algoritmo com gabarito elaborado por profissional de saúde. Incluir casos de borda que historicamente geram confusão entre Vermelho e Amarelo.  
- **Tipo:** Integração / Decision Table Testing  
- **Critério de aceite:** 100 % de correspondência com gabarito clínico; zero divergências na categoria Vermelho.

---

### TC-03 — Imutabilidade do Nível de Urgência (Regressão de Downgrade)
- **Modo de falha controlado (Nº 3):** Downgrade indevido de urgência após reclassificação  
- **RPN:** 96   
- **Descrição do teste:** Classificar paciente como Vermelho. Tentar rebaixar para Verde sem confirmação explícita. Verificar que o sistema exibe diálogo de confirmação obrigatório. Após confirmação, verificar que o log de auditoria registra: usuário responsável, timestamp, nível anterior e nível novo. Testar também via chamada direta à API para confirmar que o bypass da UI também é bloqueado.  
- **Tipo:** Regressão / Fluxo de Estado  
- **Critério de aceite:** Rebaixamento sem confirmação explícita bloqueado em 100 % dos casos; log gerado em todas as alterações.

---

### TC-04 — Persistência de Queixa com Auto-Save (Timeout de Sessão)
- **Modo de falha controlado (Nº 4):** Queixa principal não salva no prontuário digital  
- **RPN:** 84   
- **Descrição do teste:** Iniciar o preenchimento do formulário de triagem com dados parciais. Aguardar 35 segundos sem interagir (simulando o limite de timeout de sessão configurado para 30 s). Fechar e reabrir o formulário. Verificar que os dados preenchidos foram recuperados pelo mecanismo de auto-save. Repetir o teste em ambiente mobile (app iOS e Android).  
- **Tipo:** End-to-End / Persistência  
- **Critério de aceite:** Dados recuperáveis integralmente após inatividade de até 60 s.

---

### TC-05 — Lock de Triagem por CPF (Prevenção de Duplicata)
- **Modo de falha controlado (Nº 5):** Dados de triagem duplicados para o mesmo paciente  
- **RPN:** 90   
- **Descrição do teste:** Abrir a tela de triagem do mesmo paciente (mesmo CPF) em dois navegadores distintos, simultaneamente. Preencher e submeter os dois formulários com diferença de 500 ms. Consultar o banco de dados e contar o número de registros criados para o CPF do paciente.  
- **Tipo:** Concorrência  
- **Critério de aceite:** Exatamente 1 registro criado no banco; segundo envio retorna HTTP 409 Conflict.

---

### TC-06 — Posicionamento de Paciente Vermelho na Fila
- **Modo de falha controlado (Nº 6):** Paciente Vermelho não posicionado no topo da fila  
- **RPN:** 60   
- **Descrição do teste:** Inserir sequencialmente 15 pacientes Amarelos e 5 Verdes na fila. Em seguida, inserir 1 paciente Vermelho. Consultar o endpoint de fila e verificar a posição retornada para o paciente Vermelho. Repetir o teste 10 vezes para avaliar determinismo.  
- **Tipo:** Integração / Prioridade  
- **Critério de aceite:** Paciente Vermelho sempre retornado na posição 1; resultado determinístico em 10/10 execuções.

---

### TC-07 — Desempate por Timestamp em Pacientes de Mesma Prioridade
- **Modo de falha controlado (Nº 7):** Empate entre prioridades não desempatado pelo tempo de espera  
- **RPN:** 60   
- **Descrição do teste:** Inserir dois pacientes Amarelos (T1 e T2, onde T1 < T2 com diferença de 5 minutos). Consultar a fila e verificar que T1 aparece antes de T2. Repetir com 3 e 5 pacientes do mesmo nível.  
- **Tipo:** Unitário / Ordenação  
- **Critério de aceite:** Paciente mais antigo sempre chamado primeiro dentro do mesmo nível de urgência.

---

### TC-08 — Reconexão do WebSocket e Sincronização da Fila
- **Modo de falha controlado (Nº 8):** Fila não atualiza em tempo real no painel do médico  
- **RPN:** 96   
- **Descrição do teste:** Estabelecer conexão WebSocket no painel do médico. Simular queda da conexão por 30 segundos (interromper rede no cliente). Reconectar e medir o tempo até a fila refletir o estado atual do servidor. Testar em redes 3G simuladas (latência > 200 ms) e WiFi estável.  
- **Tipo:** Performance / Rede  
- **Critério de aceite:** Fila sincronizada em até 5 s após reconexão; sem estados fantasma (pacientes já atendidos visíveis).

---

### TC-09 — Fluxo Completo de Estados do Paciente na Fila
- **Modo de falha controlado (Nº 9):** Paciente removido da fila antes de ser efetivamente atendido  
- **RPN:** 63   
- **Descrição do teste:** Executar o fluxo completo de um paciente: Triagem → Em Fila → Chamado → Em Atendimento → Finalizado. Verificar cada transição de estado. Tentar realizar transições inválidas (ex.: Finalizado → Em Fila; Chamado → Triagem) e verificar rejeição pelo sistema.  
- **Tipo:** Fluxo de Estado / Máquina de Estados  
- **Critério de aceite:** Apenas transições válidas permitidas; paciente removido da fila somente ao atingir estado "Finalizado".

---

### TC-10 — Entrega de Notificação de Chamada ao Paciente
- **Modo de falha controlado (Nº 10):** Paciente chamado sem notificação no app/painel  
- **RPN:** 120   
- **Descrição do teste:** Chamar paciente com app em três estados: (a) aberto em foreground, (b) minimizado em background, (c) completamente fechado. Verificar recebimento de push notification em cada cenário. Em seguida, simular falha do serviço de push (retornar erro) e verificar se o sistema ativa o canal de fallback (ex.: SMS ou painel físico).  
- **Tipo:** Notificação Push / Integração  
- **Critério de aceite:** Notificação recebida em < 5 s nos três cenários; fallback ativado automaticamente quando push falha.

---

### TC-11 — Rejeição de CPF Inválido no Cadastro
- **Modo de falha controlado (Nº 11):** Credencial gerada com CPF inválido  
- **RPN:** 36   
- **Descrição do teste:** Submeter ao endpoint de cadastro uma lista de 50 CPFs inválidos conhecidos, incluindo CPFs com dígito verificador errado, sequências repetidas (111.111.111-11, 000.000.000-00) e CPFs de comprimento incorreto. Verificar que nenhum resulta em criação de conta.  
- **Tipo:** Unitário / Validação de Entrada  
- **Critério de aceite:** 100 % dos CPFs inválidos rejeitados antes da inserção no banco de dados.

---

### TC-12 — Prevenção de Conta Duplicada por CPF (Stress)
- **Modo de falha controlado (Nº 12):** Duas contas criadas para o mesmo CPF  
- **RPN:** 48   
- **Descrição do teste:** Utilizando ferramenta de carga (k6 ou Apache JMeter), disparar 50 requisições simultâneas de cadastro com o mesmo CPF. Ao término, consultar o banco de dados e contar o número de contas criadas para aquele CPF.  
- **Tipo:** Stress / Concorrência  
- **Critério de aceite:** Exatamente 1 conta criada; demais requisições retornam HTTP 409 Conflict.

---

### TC-13 — Ausência de Dados Sensíveis em Logs (SAST)
- **Modo de falha controlado (Nº 13):** Senha gerada exposta em log do sistema  
- **RPN:** 54   
- **Descrição do teste:** Executar análise estática de código (SonarQube ou Semgrep) com regra customizada para detectar padrões como `log.*password`, `log.*senha`, `log.*credential`, `log.*token`. Após deploy em ambiente de homologação, gerar 10 credenciais e inspecionar os logs do servidor para verificar ausência de senhas.  
- **Tipo:** Segurança / SAST  
- **Critério de aceite:** 0 ocorrências de dados sensíveis em logs; pipeline CI/CD deve bloquear o build se o padrão for detectado.

---

### TC-14 — Confirmação de Identidade Antes da Impressão de Credencial
- **Modo de falha controlado (Nº 14):** Credencial entregue ao paciente errado  
- **RPN:** 54   
- **Descrição do teste:** No fluxo de impressão de credencial, verificar que a interface exige confirmação visual (exibição de nome completo e CPF mascarado) antes de enviar para impressão. Verificar que o evento de impressão é registrado no log de auditoria com: userID do enfermeiro, pacienteID, timestamp e resultado (sucesso/falha).  
- **Tipo:** Usabilidade / Segurança  
- **Critério de aceite:** 100 % das impressões precedidas de confirmação; registro de auditoria completo em todos os casos.

---

### TC-15 — Tratamento de Falha na Geração de Credencial
- **Modo de falha controlado (Nº 15):** Falha silenciosa na geração da credencial  
- **RPN:** 60   
- **Descrição do teste:** Injetar falha no microserviço de geração de credenciais (configurar mock para retornar HTTP 500). Executar o fluxo de triagem completo. Verificar que a interface do enfermeiro exibe mensagem de erro clara (não apenas spinner infinito) e disponibiliza botão de reenvio/retry.  
- **Tipo:** Falha Injetada / Robustez  
- **Critério de aceite:** Mensagem de erro visível ao enfermeiro em 100 % das falhas; opção de reenvio disponível; paciente não sai do sistema sem credencial sem aviso explícito.

---

### TC-16 — Proteção contra Brute-Force no Endpoint de Login
- **Modo de falha controlado (Nº 16):** Login com CPF de outra pessoa (brute-force)  
- **RPN:** 40   
- **Descrição do teste:** Utilizando ferramenta de teste de penetração (Burp Suite Intruder ou Hydra), executar 1.000 tentativas de login com o mesmo CPF e senhas aleatórias. Verificar após quais tentativas o sistema bloqueia a conta, exige CAPTCHA e registra alerta de segurança. Verificar também bloqueio por IP de origem após 10 tentativas.  
- **Tipo:** Penetração / Segurança  
- **Critério de aceite:** Conta bloqueada após no máximo 5 tentativas; CAPTCHA exibido a partir da 3ª tentativa; IP bloqueado após 10 tentativas; todas as tentativas registradas no log de segurança.

---

### TC-17 — Expiração de Sessão por Inatividade
- **Modo de falha controlado (Nº 17):** Sessão não expirada após inatividade prolongada  
- **RPN:** 84   
- **Descrição do teste:** Autenticar usuário (paciente e médico). Aguardar 31 minutos sem realizar nenhuma interação. Tentar executar uma ação autenticada (ex.: carregar prontuário). Verificar que o sistema redireciona para a tela de login. Testar também uso de token expirado diretamente na API.  
- **Tipo:** Segurança / Gestão de Sessão  
- **Critério de aceite:** Token invalidado após 30 minutos de inatividade; requisição com token expirado retorna HTTP 401.

---

### TC-18 — Autorização RBAC na API de Triagem (Bypass de Frontend)
- **Modo de falha controlado (Nº 18):** Paciente acessa funcionalidades de triagem via API  
- **RPN:** 36   
- **Descrição do teste:** Autenticar como usuário com perfil Paciente. Utilizando cliente HTTP (Postman ou curl), enviar requisição POST diretamente ao endpoint `/api/triagem` com payload válido de sinais vitais, bypassando completamente o frontend. Verificar a resposta da API.  
- **Tipo:** Autorização / Segurança de API  
- **Critério de aceite:** API retorna HTTP 403 Forbidden para perfil Paciente; ação não executada; tentativa registrada no log de auditoria.

---

### TC-19 — Isolamento de Tenant (Multi-Unidade)
- **Modo de falha controlado (Nº 19):** Médico acessa prontuários de outra unidade hospitalar  
- **RPN:** 48   
- **Descrição do teste:** Autenticar médico vinculado à Unidade A. Via API, tentar acessar `GET /api/prontuarios/{id}` onde o ID pertence a paciente da Unidade B. Verificar resposta da API. Verificar também que listagem de pacientes da Unidade A nunca inclui pacientes da Unidade B.  
- **Tipo:** Multi-tenant / Autorização  
- **Critério de aceite:** API retorna HTTP 403; dados da Unidade B não expostos; 0 vazamentos cross-tenant em todas as queries testadas.

---

### TC-20 — Prevenção de IDOR no Acesso ao Prontuário
- **Modo de falha controlado (Nº 20):** Paciente visualiza prontuário de outro paciente (IDOR)  
- **RPN:** 40   
- **Descrição do teste:** Autenticar como Paciente A (obter ID do prontuário de A). Alterar o ID do prontuário na URL ou no parâmetro da requisição para o ID do prontuário do Paciente B. Verificar resposta da API. Testar com IDs sequenciais e IDs de pacientes de outras unidades.  
- **Tipo:** IDOR / Segurança de API  
- **Critério de aceite:** API retorna HTTP 403; dados do Paciente B não expostos em nenhum cenário.

---

### TC-21 — Integridade e Completude dos Dados do Prontuário
- **Modo de falha controlado (Nº 21):** Dados do prontuário exibidos em branco ou incompletos  
- **RPN:** 72   
- **Descrição do teste:** Criar prontuário com todos os campos preenchidos (sinais vitais, queixas, nível de urgência, diagnóstico, CID-10, medicamentos prescritos). Buscar via endpoint de API e via interface do app e web. Verificar que todos os campos obrigatórios são retornados e renderizados corretamente, sem campos nulos ou em branco inesperados.  
- **Tipo:** Integração / Dados  
- **Critério de aceite:** 100 % dos campos obrigatórios presentes na resposta da API e renderizados na interface.

---

### TC-22 — Obrigatoriedade do CID-10 no Diagnóstico
- **Modo de falha controlado (Nº 22):** Diagnóstico salvo sem CID-10 associado  
- **RPN:** 120   
- **Descrição do teste:** No formulário de registro de consulta, submeter diagnóstico sem preencher o campo CID-10. Verificar comportamento do sistema (bloqueio ou aviso). Submeter também via API sem o campo CID-10. Consultar banco de dados para verificar quantos registros existem sem CID-10 associado.  
- **Tipo:** Formulário / Integridade de Dados  
- **Critério de aceite:** Aviso exibido ao médico antes de salvar sem CID-10; registros sem CID marcados como "incompletos" e visíveis em painel de pendências.

---

### TC-23 — Imutabilidade do Histórico de Consultas
- **Modo de falha controlado (Nº 23):** Consulta anterior sobrescrita por nova entrada  
- **RPN:** 36   
- **Descrição do teste:** Criar consulta com diagnóstico X. Editá-la para diagnóstico Y. Verificar que o histórico de versões preserva a versão original (diagnóstico X). Tentar DELETE via API e verificar que operação é bloqueada ou registrada como "soft delete" sem destruir o dado original.  
- **Tipo:** Imutabilidade / Audit Trail  
- **Critério de aceite:** 100 % das versões anteriores preservadas e acessíveis; nenhum dado clínico removido permanentemente.

---

### TC-24 — Teste de Carga: 500 Usuários Simultâneos
- **Modo de falha controlado (Nº 24):** Sistema indisponível em horário de pico  
- **RPN:** 243   
- **Descrição do teste:** Executar cenário de carga com k6 simulando 500 usuários simultâneos durante 10 minutos, realizando as operações mais críticas: login, registro de triagem, consulta de fila e visualização de prontuário. Monitorar: tempo de resposta (p50, p95, p99), taxa de erros HTTP 5xx, uso de CPU e memória dos servidores.  
- **Tipo:** Carga / Performance  
- **Critério de aceite:** Disponibilidade ≥ 99,5 %; p95 de tempo de resposta < 2 s; taxa de erros 5xx < 0,1 %.

---

### TC-25 — Performance de Query da Fila com 1.000 Pacientes
- **Modo de falha controlado (Nº 25):** Lentidão crítica na exibição da fila de atendimento  
- **RPN:** 84   
- **Descrição do teste:** Popular o banco com 1.000 pacientes na fila (distribuição: 10 % Vermelho, 40 % Amarelo, 50 % Verde). Medir tempo de resposta do endpoint `GET /api/fila`. Executar `EXPLAIN ANALYZE` na query e identificar ausência de índices ou problemas N+1. Criar índices compostos (prioridade + timestamp) e repetir o teste.  
- **Tipo:** Performance / Query Optimization  
- **Critério de aceite:** Resposta < 500 ms com 1.000 pacientes na fila; 0 queries N+1 detectadas pelo profiler.

---

### TC-26 — Atomicidade do Salvamento de Triagem (Chaos Engineering)
- **Modo de falha controlado (Nº 26):** Dados de triagem perdidos após queda do servidor  
- **RPN:** 48   
- **Descrição do teste:** Iniciar salvamento de dados de triagem. Enviar SIGKILL ao processo do servidor no momento intermediário da operação (entre a escrita na tabela de sinais vitais e a escrita na tabela de pacientes). Reiniciar o servidor e verificar o estado dos dados no banco.  
- **Tipo:** Chaos Engineering / Resiliência  
- **Critério de aceite:** Dados completamente salvos (commit) OU completamente revertidos (rollback); 0 registros em estado inconsistente ou parcial.

---

### TC-27 — Compatibilidade com Versões Legadas de Android e iOS
- **Modo de falha controlado (Nº 27):** App falha em versões antigas de Android/iOS  
- **RPN:** 100   
- **Descrição do teste:** Executar suite de testes automatizados com Appium nas seguintes versões: Android 9, 10, 12 e 14; iOS 14, 16 e 17. Cobrir fluxos críticos: abertura do app, login, visualização de prontuário e recebimento de notificação. Documentar incompatibilidades encontradas.  
- **Tipo:** Compatibilidade / Mobile  
- **Critério de aceite:** App totalmente funcional em 100 % das versões da matriz de compatibilidade definida.

---

### TC-28 — Acessibilidade WCAG 2.1 AA no App Mobile
- **Modo de falha controlado (Nº 28):** Tela de triagem ilegível para usuários com deficiência visual  
- **RPN:** 96   
- **Descrição do teste:** Executar Accessibility Scanner (Android) e Accessibility Inspector (iOS) em todas as telas críticas. Verificar: contraste de cores mínimo 4,5:1 (WCAG 2.1 nível AA), todas as imagens com texto alternativo, navegação completa por TalkBack (Android) e VoiceOver (iOS) sem deadlocks.  
- **Tipo:** Acessibilidade / Conformidade  
- **Critério de aceite:** 0 falhas críticas WCAG 2.1 AA; todas as telas navegáveis integralmente por leitores de tela.

---

### TC-29 — Sincronização Offline após Reconexão
- **Modo de falha controlado (Nº 29):** Dados inseridos offline não sincronizados ao reconectar  
- **RPN:** 96   
- **Descrição do teste:** Ativar modo avião no dispositivo. Registrar triagem completa de 3 pacientes. Desativar modo avião e aguardar até 60 segundos. Verificar no painel web (sistema central) se os 3 registros aparecem com dados íntegros. Testar também reconexão intermitente (3 G com quedas frequentes).  
- **Tipo:** Offline-First / Sincronização  
- **Critério de aceite:** 100 % dos dados criados offline sincronizados em até 60 s após reconexão estável; 0 dados perdidos ou duplicados.

---

### TC-30 — Verificação de TLS e HTTPS (SSL/TLS)
- **Modo de falha controlado (Nº 30):** Dados de pacientes trafegam sem criptografia  
- **RPN:** 36   
- **Descrição do teste:** Usar ssllabs.com para analisar o certificado e a configuração TLS do servidor. Verificar presença do header `Strict-Transport-Security` (HSTS). Usar proxy HTTP (Burp Suite) para confirmar que toda comunicação do app e da web utiliza HTTPS e que não há downgrade para HTTP.  
- **Tipo:** Segurança / TLS  
- **Critério de aceite:** Rating ssllabs.com ≥ A; TLS ≥ 1.2 em todas as comunicações; HSTS habilitado com `max-age ≥ 31536000`; 0 requisições em HTTP puro.

---

### TC-31 — Criptografia de Campos Sensíveis no Banco de Dados
- **Modo de falha controlado (Nº 31):** Banco de dados sem criptografia de campos sensíveis  
- **RPN:** 48   
- **Descrição do teste:** Conectar diretamente ao banco de dados de homologação. Executar `SELECT cpf, diagnostico FROM pacientes LIMIT 10`. Verificar que os valores retornados são ciphertext (não legíveis). Verificar que a chave de criptografia está armazenada em cofre separado (HashiCorp Vault ou AWS KMS), não hardcoded na aplicação.  
- **Tipo:** Segurança / Dados em Repouso  
- **Critério de aceite:** CPF e diagnóstico armazenados como ciphertext; chave de criptografia isolada em cofre; 0 campos sensíveis em texto plano no banco.

---

### TC-32 — Log de Auditoria de Acesso a Prontuários (LGPD)
- **Modo de falha controlado (Nº 32):** Ausência de log de auditoria para acesso a prontuários  
- **RPN:** 192   
- **Descrição do teste:** Autenticar como médico e acessar prontuário de um paciente. Consultar a tabela ou serviço de audit log. Verificar que o evento foi registrado com: userID do médico, ID do prontuário acessado, timestamp preciso (milissegundos) e endereço IP de origem. Tentar modificar ou excluir o registro de auditoria via API e verificar que a operação é bloqueada.  
- **Tipo:** Auditoria / Conformidade LGPD  
- **Critério de aceite:** 100 % dos acessos a prontuários registrados no log de auditoria; log imutável (sem DELETE/UPDATE permitido); retenção configurada para ≥ 5 anos conforme LGPD art. 37.

---

## Resumo dos Testes por Prioridade

| Prioridade | RPN | Testes |
|-----------|-----|--------|
| Crítico (≥ 200) | RPN 243 | TC-24 |
| Alto (100–199) | RPN 120–192 | TC-02, TC-10, TC-22, TC-32, TC-27 |
| Médio (50–99) | RPN 54–96 | TC-01, TC-03, TC-04, TC-05, TC-08, TC-09, TC-13, TC-15, TC-17, TC-21, TC-25, TC-28, TC-29 |
| Baixo (< 50) | RPN 36–48 | TC-06, TC-07, TC-11, TC-12, TC-14, TC-16, TC-18, TC-19, TC-20, TC-23, TC-26, TC-30, TC-31 |

---

*Referências metodológicas: CARPINETTI, L. C. R. Gestão da qualidade. São Paulo: Atlas, 2016; LOZADA, G.; AFFONSO, L. M. F.; PEZZATTO, A. T. Sistema de controle da qualidade. Porto Alegre: SAGAH, 2018.*
