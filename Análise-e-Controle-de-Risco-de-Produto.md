# Análise e Controle de Risco de Produto — Cuidar+

> **Sistema:** Cuidar+ — Sistema Integrado de Gestão e Triagem Hospitalar (App + Web)  
> **Tipo de FMEA:** FMEA de Produto (Software)  
> **Versão:** 1.0  
> **Escopo:** Modos de falha inerentes ao produto digital; excluídos aspectos de processo, gestão e operação.

---

## Tabela FMEA

> A planilha completa com todas as colunas, cálculo de RPN e formatação está disponível para download em: **`FMEA_Cuidar_Plus.xlsx`** (gerada pela ferramenta).  
> A tabela abaixo é a representação resumida para consulta rápida na Wiki.

| Nº | Função do Sistema | Item / Componente | Modo de Falha | Efeito da Falha | Causa Raiz | S | O | D | RPN | Ação de Controle |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Triagem e Classificação de Risco | Registro de sinais vitais | Falha no registro de sinais vitais (PA/temperatura) | Classificação incorreta de urgência; risco de atraso no atendimento crítico | Campo sem validação de intervalo fisiológico | 9 | 4 | 3 | **108** | Validação de range fisiológico + teste de boundary values |
| 2 | Triagem e Classificação de Risco | Atribuição de nível de urgência | Urgência classificada incorretamente (Vermelho → Verde) | Paciente grave na fila comum; risco de óbito | Algoritmo não cobre combinações extremas de sinais vitais | 10 | 3 | 4 | **120** | Testes de decisão por tabela de verdade do Protocolo Manchester |
| 3 | Triagem e Classificação de Risco | Atribuição de nível de urgência | Downgrade indevido de urgência após reclassificação | Paciente que piorou mantém classificação baixa | Sistema sem log de alterações; sem gatilho de revalidação | 8 | 3 | 4 | **96** | Log imutável de alterações; teste de regressão de nível |
| 4 | Triagem e Classificação de Risco | Registro de queixas | Queixa principal não salva (timeout de sessão) | Médico atende sem contexto clínico | Timeout sem auto-save | 7 | 4 | 3 | **84** | Auto-save a cada 30 s; teste de persistência com timeout |
| 5 | Triagem e Classificação de Risco | Registro de queixas | Dados de triagem duplicados para o mesmo paciente | Inconsistência no prontuário | Ausência de lock otimista | 6 | 5 | 3 | **90** | Lock pessimista por CPF; teste de concorrência |
| 6 | Fila de Atendimento Inteligente | Ordenação por prioridade | Paciente Vermelho não posicionado no topo da fila | Atendimento tardio de caso crítico; risco de morte | Bug no algoritmo; condição de corrida | 10 | 2 | 3 | **60** | Teste de integração com inserção de Vermelho em fila mista |
| 7 | Fila de Atendimento Inteligente | Ordenação por prioridade | Empate entre prioridades sem desempate por tempo de espera | Paciente mais antigo preterido | Ordenação ignora timestamp | 6 | 5 | 2 | **60** | Teste unitário com dois Amarelos de tempos distintos |
| 8 | Fila de Atendimento Inteligente | Atualização dinâmica da fila | Fila não atualiza em tempo real no painel do médico | Médico chama paciente já atendido ou ignora crítico | WebSocket não reconecta após queda | 8 | 4 | 3 | **96** | Teste de reconexão: queda de 30 s e verificação de sincronização em 5 s |
| 9 | Fila de Atendimento Inteligente | Atualização dinâmica da fila | Paciente removido da fila antes de ser atendido | Paciente retorna ao final da fila | Falha na transição de estados Chamado→Atendido | 7 | 3 | 3 | **63** | Diagrama de estados testado; teste de fluxo completo |
| 10 | Fila de Atendimento Inteligente | Chamada do paciente | Paciente chamado sem notificação no app/painel | Paciente não comparece; fila trava | Falha no push notification sem fallback | 6 | 5 | 4 | **120** | Teste de notificação em foreground/background/fechado + fallback |
| 11 | Geração Automática de Credenciais | Geração de senha (CPF+Nome) | Credencial gerada com CPF inválido | Paciente não consegue fazer login | Ausência de validação do dígito verificador | 6 | 3 | 2 | **36** | Teste com CPFs inválidos conhecidos |
| 12 | Geração Automática de Credenciais | Geração de senha (CPF+Nome) | Duas contas criadas para o mesmo CPF | Histórico fragmentado; prontuário incompleto | Falta de constraint UNIQUE + race condition | 8 | 3 | 2 | **48** | Teste de stress: 50 requisições simultâneas com mesmo CPF |
| 13 | Geração Automática de Credenciais | Geração de senha (CPF+Nome) | Senha gerada exposta em log do sistema | Violação de privacidade; acesso não autorizado | Debug logging em produção | 9 | 3 | 2 | **54** | SAST + verificação de ausência de senhas em logs de produção |
| 14 | Geração Automática de Credenciais | Entrega da credencial | Credencial entregue ao paciente errado | Acesso ao prontuário de terceiro; violação de LGPD | Interface sem confirmação de identidade antes de imprimir | 9 | 2 | 3 | **54** | Confirmação visual CPF/Nome antes da impressão; audit log |
| 15 | Geração Automática de Credenciais | Entrega da credencial | Falha silenciosa na geração da credencial | Paciente sai sem credencial | Exceção capturada e ignorada; ausência de feedback | 5 | 3 | 4 | **60** | Falha injetada; verificar exibição de erro + botão de reenvio |
| 16 | Autenticação e Controle de Acesso | Login no app/web | Login com CPF de outra pessoa (brute-force) | Acesso indevido a prontuário alheio; violação de LGPD | Sem rate limiting no endpoint de login | 10 | 2 | 2 | **40** | Teste de penetração: 1000 tentativas; verificar bloqueio e CAPTCHA |
| 17 | Autenticação e Controle de Acesso | Login no app/web | Sessão não expirada após inatividade | Dispositivo compartilhado permite acesso por terceiro | Token JWT sem TTL adequado (>24 h) | 7 | 4 | 3 | **84** | Teste de expiração após 30 min; verificar erro 401 |
| 18 | Autenticação e Controle de Acesso | Controle de perfil (RBAC) | Paciente acessa API de triagem (escrita de sinais vitais) | Manipulação da própria classificação; fraude clínica | RBAC apenas no frontend; ausente na API | 9 | 2 | 2 | **36** | Teste de autorização: POST de triagem como Paciente → 403 |
| 19 | Autenticação e Controle de Acesso | Controle de perfil (RBAC) | Médico acessa prontuários de outra unidade | Dados sensíveis expostos a profissional sem vínculo | Ausência de tenant isolation no banco | 8 | 3 | 2 | **48** | Teste multi-tenant: cross-unit access → 403 |
| 20 | Histórico e Prontuário Digital | Visualização do histórico | Paciente visualiza prontuário de outro (IDOR) | Exposição de dados médicos; violação de LGPD | ID exposto na URL sem verificação de ownership | 10 | 2 | 2 | **40** | Teste de IDOR: alterar ID na URL → 403 |
| 21 | Histórico e Prontuário Digital | Visualização do histórico | Dados do prontuário exibidos incompletos | Decisões clínicas sem informação completa | Falha em joins entre tabelas; dados parciais | 6 | 4 | 3 | **72** | Teste de integração com dados seed completos |
| 22 | Histórico e Prontuário Digital | Registro de consulta | Diagnóstico salvo sem CID-10 | Prontuário incompleto; problema em auditoria e cobrança | Campo CID-10 opcional sem alerta | 6 | 5 | 4 | **120** | Teste de formulário sem CID + verificação de integridade no banco |
| 23 | Histórico e Prontuário Digital | Registro de consulta | Consulta anterior sobrescrita por nova entrada | Perda de histórico clínico; sem rastreabilidade | UPDATE em vez de INSERT; sem versionamento | 9 | 2 | 2 | **36** | Teste de imutabilidade; verificação de histórico de versões |
| 24 | Desempenho e Disponibilidade | Tempo de resposta sob carga | Sistema indisponível em pico (>500 usuários simultâneos) | Triagem paralisada; retorno ao processo manual; risco clínico | Sem load balancing; sem connection pooling | 9 | 3 | 3 | **243** | Teste de carga (k6): 500 usuários/10 min; meta p95 < 2 s |
| 25 | Desempenho e Disponibilidade | Tempo de resposta sob carga | Lentidão crítica na exibição da fila (>5 s) | Médico não consegue chamar próximo paciente | Query sem índice; N+1 queries | 7 | 4 | 3 | **84** | Profiling com EXPLAIN ANALYZE; meta < 500 ms com 1000 pacientes |
| 26 | Desempenho e Disponibilidade | Recuperação após falha | Dados de triagem perdidos após queda do servidor | Paciente reavaliado; atraso e retrabalho | Sem transação atômica; dados em memória antes da persistência | 8 | 2 | 3 | **48** | Chaos engineering: SIGKILL durante salvamento; verificar atomicidade |
| 27 | Aplicativo Mobile | Compatibilidade de plataforma | App falha em Android < 10 / iOS < 14 | Pacientes com dispositivos defasados sem acesso | APIs modernas sem fallback; testes só em versões recentes | 5 | 5 | 4 | **100** | Appium em Android 9/10/12/14 e iOS 14/16/17 |
| 28 | Aplicativo Mobile | Acessibilidade | Tela de triagem ilegível para deficiência visual | Enfermeiro comete erros de digitação; dado incorreto | Sem suporte TalkBack/VoiceOver; contraste insuficiente | 6 | 4 | 4 | **96** | Accessibility Scanner + Accessibility Inspector; WCAG 2.1 AA |
| 29 | Aplicativo Mobile | Sincronização offline | Dados inseridos offline não sincronizados ao reconectar | Triagem em área sem sinal não aparece no sistema central | Sem mecanismo offline-first; sem retry automático | 8 | 4 | 3 | **96** | Teste offline: modo avião → reconexão → verificar sync em 60 s |
| 30 | Segurança e LGPD | Proteção de dados em trânsito | Dados trafegam sem criptografia (HTTP em vez de HTTPS) | Interceptação de dados clínicos por atacante MitM | Sem redirecionamento forçado para HTTPS; certificado expirado | 9 | 2 | 2 | **36** | Teste SSL/TLS com ssllabs.com; verificar TLS 1.2+ e HSTS |
| 31 | Segurança e LGPD | Proteção de dados em repouso | Banco de dados sem criptografia de campos sensíveis | Vazamento de CPF/diagnóstico em dump do banco; multa LGPD | Dados em texto plano; sem criptografia a nível de coluna | 8 | 2 | 3 | **48** | Auditoria de schema; SELECT direto verificando campos criptografados |
| 32 | Segurança e LGPD | Auditoria e rastreabilidade | Ausência de log de auditoria para acesso a prontuários | Impossibilidade de investigar violações; não conformidade LGPD art. 37 | Sistema não registra quem acessou o quê e quando | 8 | 3 | 8 | **192** | Teste de auditoria: verificar log com userID, timestamp, IP e prontuárioID |

---

## Critérios de Pontuação FMEA

### Severidade (S)
| Pontuação | Critério |
|-----------|----------|
| 10 | Falha compromete segurança do paciente ou viola gravemente LGPD |
| 8–9 | Impacto clínico grave ou violação regulatória significativa |
| 6–7 | Degradação relevante do serviço ou experiência do paciente |
| 4–5 | Inconveniente moderado; retrabalho necessário |
| 1–3 | Impacto mínimo; facilmente contornável |

### Ocorrência (O)
| Pontuação | Critério |
|-----------|----------|
| 9–10 | Falha quase certa (sem controles existentes) |
| 7–8 | Alta probabilidade (controles insuficientes) |
| 5–6 | Probabilidade moderada |
| 3–4 | Baixa probabilidade (controles parciais) |
| 1–2 | Improvável (controles robustos) |

### Detecção (D)
| Pontuação | Critério |
|-----------|----------|
| 9–10 | Sem mecanismo de detecção existente |
| 7–8 | Detecção improvavelmente observada em produção |
| 5–6 | Detectável por monitoramento ocasional |
| 3–4 | Detectável por testes automatizados ou alertas |
| 1–2 | Detecção quase certa antes de chegar ao usuário |

### Classificação do RPN
| Faixa RPN | Classificação | Ação Necessária |
|-----------|--------------|-----------------|
| ≥ 200 |  Crítico | Ação imediata obrigatória; bloquear release |
| 100–199 |  Alto | Plano de ação em até 30 dias |
| 50–99 |  Médio | Monitorar e planejar ação |
| < 50 |  Baixo | Registrar e revisar periodicamente |

---

## Matriz FMEA

A matriz abaixo representa os riscos identificados com base nos eixos **Severidade (S)** × **Ocorrência (O)**. Cada célula mostra os números dos modos de falha posicionados naquele cruzamento. O gradiente de cor indica o nível de risco combinado.

```
        OCORRÊNCIA →
S  ↓  | O=1 | O=2 | O=3 | O=4 | O=5 |
------+-----+-----+-----+-----+-----+
S=10  |     | 16  |  2  |     |     |  ← Zona CRÍTICA
S= 9  | 30  |13,14| 1,13|     |     |
S= 8  |     |19,23| 12  |8,29 | 5   |
S= 7  |     | 17  |     |4,25 |     |
S= 6  | 18  | 7   |11   |21,28| 5,7 |
S= 5  |     |     | 15  |27   |     |
```

>  **Zona crítica (S×O ≥ 20):** Modos 2, 24 — Urgência incorreta e Indisponibilidade em pico  
>  **Zona alta (S×O 10–19):** Modos 1, 8, 10, 22, 25, 29, 32  
> **Modos de maior RPN:** #24 (RPN=243), #32 (RPN=192), #10 (RPN=120), #2 (RPN=120), #22 (RPN=120)

---

## Distribuição por Função do Sistema

| Função | Qtde. de Modos de Falha | RPN Máximo |
|--------|------------------------|------------|
| Triagem e Classificação de Risco | 5 | 120 |
| Fila de Atendimento Inteligente | 5 | 120 |
| Geração Automática de Credenciais | 5 | 60 |
| Autenticação e Controle de Acesso | 4 | 84 |
| Histórico e Prontuário Digital | 4 | 120 |
| Desempenho e Disponibilidade | 3 | 243 |
| Aplicativo Mobile | 3 | 100 |
| Segurança e LGPD | 3 | 192 |
| **Total** | **32** | **243** |

---

*Referências metodológicas: CARPINETTI, L. C. R. Gestão da qualidade. São Paulo: Atlas, 2016; LOZADA, G.; AFFONSO, L. M. F.; PEZZATTO, A. T. Sistema de controle da qualidade. Porto Alegre: SAGAH, 2018.*
