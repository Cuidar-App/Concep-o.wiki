# Monitoramento: Rastreabilidade — Cuidar+

> **Sistema:** Cuidar+ — Sistema Integrado de Gestão e Triagem Hospitalar (App + Web)  
> **Versão:** 1.0  
> **Escopo:** Rastreabilidade entre testes de aceite (T#), testes de controle de falha (TF#), requisitos (R#) e modos de falha (F#).

---

## Legenda de Estados

| Estado | Significado |
|--------|-------------|
| **A** | Aprovado |
| **I** | Implementado |
| **C** | Em Construção |
| **P** | Pendente |
| **R** | Reprovado |
| **-** | Não se aplica |

---

## Índice de Requisitos (R#)

| ID | Descrição |
|----|-----------|
| R1 | O sistema deve registrar sinais vitais (PA e temperatura) durante a triagem |
| R2 | O sistema deve classificar o paciente em Verde, Amarelo ou Vermelho pelo Protocolo Manchester |
| R3 | O sistema deve manter histórico imutável de alterações de nível de urgência |
| R4 | O sistema deve salvar automaticamente dados de triagem a cada 30 segundos |
| R5 | O sistema deve impedir registros duplicados de triagem para o mesmo CPF |
| R6 | O sistema deve ordenar a fila por nível de urgência e, em empate, por tempo de chegada |
| R7 | O sistema deve atualizar a fila em tempo real via WebSocket no painel do médico |
| R8 | O sistema deve notificar o paciente (push notification) quando for chamado |
| R9 | O sistema deve gerar automaticamente credenciais de acesso baseadas em CPF e nome |
| R10 | O sistema deve validar o dígito verificador do CPF antes de criar qualquer conta |
| R11 | O sistema deve impedir criação de contas duplicadas para o mesmo CPF |
| R12 | O sistema deve autenticar usuários com controle de perfil (Paciente, Enfermeiro, Médico) |
| R13 | O sistema deve expirar sessões após 30 minutos de inatividade |
| R14 | O sistema deve aplicar RBAC na camada de API, não apenas no frontend |
| R15 | O sistema deve isolar dados por unidade hospitalar (multi-tenant) |
| R16 | O sistema deve exibir o prontuário completo com todos os campos obrigatórios |
| R17 | O sistema deve exigir CID-10 associado ao salvar diagnóstico |
| R18 | O sistema deve versionar consultas médicas, preservando histórico imutável |
| R19 | O sistema deve suportar 500 usuários simultâneos com p95 de resposta < 2 s |
| R20 | O sistema deve sincronizar dados criados offline ao reconectar à internet |
| R21 | O app mobile deve funcionar nas versões Android 9+ e iOS 14+ |
| R22 | O sistema deve trafegar dados exclusivamente via HTTPS com TLS ≥ 1.2 |
| R23 | O sistema deve criptografar campos sensíveis (CPF, diagnóstico) no banco de dados |
| R24 | O sistema deve registrar log de auditoria de todos os acessos a prontuários |

---

## Índice de Modos de Falha (F#)

| ID | Descrição |
|----|-----------|
| F1 | Falha no registro de sinais vitais (PA/temperatura) |
| F2 | Classificação de urgência incorreta (Vermelho → Verde) |
| F3 | Downgrade indevido de urgência após reclassificação |
| F4 | Queixa principal não salva por timeout de sessão |
| F5 | Dados de triagem duplicados para o mesmo paciente |
| F6 | Paciente Vermelho não posicionado no topo da fila |
| F7 | Empate de prioridade não desempatado por tempo de espera |
| F8 | Fila não atualiza em tempo real no painel do médico |
| F9 | Paciente removido da fila antes de ser efetivamente atendido |
| F10 | Paciente chamado sem notificação no app/painel |
| F11 | Credencial gerada com CPF inválido |
| F12 | Duas contas criadas para o mesmo CPF |
| F13 | Senha gerada exposta em log do sistema |
| F14 | Credencial entregue ao paciente errado |
| F15 | Falha silenciosa na geração da credencial |
| F16 | Login com CPF de outra pessoa (brute-force) |
| F17 | Sessão não expirada após inatividade prolongada |
| F18 | Paciente acessa API de triagem sem autorização (RBAC) |
| F19 | Médico acessa prontuários de outra unidade hospitalar |
| F20 | Paciente visualiza prontuário de outro paciente (IDOR) |
| F21 | Dados do prontuário exibidos incompletos |
| F22 | Diagnóstico salvo sem CID-10 associado |
| F23 | Consulta anterior sobrescrita por nova entrada |
| F24 | Sistema indisponível em horário de pico (>500 usuários) |
| F25 | Lentidão crítica na exibição da fila (>5 s) |
| F26 | Dados de triagem perdidos após queda do servidor |
| F27 | App falha em versões antigas de Android/iOS |
| F28 | Tela ilegível para usuários com deficiência visual |
| F29 | Dados inseridos offline não sincronizados ao reconectar |
| F30 | Dados trafegam sem criptografia (HTTP) |
| F31 | Banco sem criptografia de campos sensíveis |
| F32 | Ausência de log de auditoria para acesso a prontuários |

---

## Matriz de Rastreabilidade — Testes de Aceite × Requisitos

| Teste | Descrição | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 | R9 | R10 | R11 | R12 | R13 | R14 | R15 | R16 | R17 | R18 | R19 | R20 | R21 | R22 | R23 | R24 |
|-------|-----------|----|----|----|----|----|----|----|----|----|----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| T1 | Validação de intervalo fisiológico de sinais vitais | I | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T2 | Acurácia do algoritmo de classificação Manchester | I | I | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T3 | Imutabilidade do nível de urgência (log de alterações) | - | - | C | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T4 | Auto-save de dados de triagem após timeout | - | - | - | I | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T5 | Prevenção de triagem duplicada por CPF | - | - | - | - | I | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T6 | Ordenação da fila por urgência e timestamp | - | - | - | - | - | I | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T7 | Atualização em tempo real da fila via WebSocket | - | - | - | - | - | - | C | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T8 | Notificação push ao paciente ao ser chamado | - | - | - | - | - | - | - | C | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T9 | Geração automática de credencial na triagem | - | - | - | - | - | - | - | - | I | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T10 | Validação do dígito verificador do CPF | - | - | - | - | - | - | - | - | - | I | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T11 | Unicidade de conta por CPF (stress de concorrência) | - | - | - | - | - | - | - | - | - | - | I | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T12 | Autenticação com controle de perfil RBAC | - | - | - | - | - | - | - | - | - | - | - | I | - | I | - | - | - | - | - | - | - | - | - | - |
| T13 | Expiração de sessão após 30 min de inatividade | - | - | - | - | - | - | - | - | - | - | - | - | I | - | - | - | - | - | - | - | - | - | - | - |
| T14 | Isolamento de dados por unidade hospitalar (multi-tenant) | - | - | - | - | - | - | - | - | - | - | - | - | - | - | C | - | - | - | - | - | - | - | - | - |
| T15 | Completude dos campos obrigatórios do prontuário | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | I | - | - | - | - | - | - | - | - |
| T16 | Obrigatoriedade do CID-10 no diagnóstico | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | C | - | - | - | - | - | - | - |
| T17 | Versionamento e imutabilidade de consultas médicas | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - |
| T18 | Teste de carga: 500 usuários simultâneos | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - |
| T19 | Sincronização de dados criados em modo offline | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | C | - | - | - | - |
| T20 | Compatibilidade do app com Android 9+ e iOS 14+ | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - |
| T21 | Uso exclusivo de HTTPS com TLS ≥ 1.2 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | I | - | - |
| T22 | Criptografia de campos sensíveis no banco de dados | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | C | - |
| T23 | Registro de log de auditoria de acessos a prontuários | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | C |
| T24 | Fluxo completo de triagem ponta a ponta (E2E) | I | I | - | I | I | - | - | - | I | I | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T25 | Fluxo completo de atendimento: triagem → fila → médico | C | C | - | - | - | C | C | C | - | - | - | C | - | - | - | C | - | - | - | - | - | - | - | - |
| T26 | Acessibilidade WCAG 2.1 AA no app mobile | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - |
| T27 | Performance de query da fila com 1.000 pacientes | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - |
| T28 | Proteção contra brute-force no login | - | - | - | - | - | - | - | - | - | - | - | I | - | - | - | - | - | - | - | - | - | - | - | - |
| T29 | Confirmação de identidade antes da impressão de credencial | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P |
| T30 | Atomicidade do salvamento de triagem (chaos engineering) | P | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |

---

## Matriz de Rastreabilidade — Testes de Controle de Falha × Modos de Falha

| Teste | Descrição | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 | F9 | F10 | F11 | F12 | F13 | F14 | F15 | F16 | F17 | F18 | F19 | F20 | F21 | F22 | F23 | F24 | F25 | F26 | F27 | F28 | F29 | F30 | F31 | F32 |
|-------|-----------|----|----|----|----|----|----|----|----|----|----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| TF1 | Boundary value: sinais vitais fora do range fisiológico | I | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF2 | Tabela de decisão Manchester: 30 cenários clínicos | - | I | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF3 | Regressão: downgrade de urgência requer confirmação | - | - | C | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF4 | Auto-save: persistência após timeout de sessão | - | - | - | I | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF5 | Concorrência: lock por CPF impede triagem duplicada | - | - | - | - | I | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF6 | Integração: Vermelho sempre na posição 1 da fila | - | - | - | - | - | I | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF7 | Unitário: desempate de fila por timestamp de chegada | - | - | - | - | - | - | I | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF8 | Rede: reconexão WebSocket e sincronização da fila em 5 s | - | - | - | - | - | - | - | C | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF9 | Estado: transições válidas Triagem→Chamado→Atendido→Finalizado | - | - | - | - | - | - | - | - | C | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF10 | Push: notificação em foreground, background e app fechado | - | - | - | - | - | - | - | - | - | C | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF11 | Validação: CPFs inválidos rejeitados antes do cadastro | - | - | - | - | - | - | - | - | - | - | I | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF12 | Stress: 50 req. simultâneas com mesmo CPF → 1 conta criada | - | - | - | - | - | - | - | - | - | - | - | C | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF13 | SAST: ausência de senha em logs de produção | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF14 | Usabilidade: confirmação CPF/Nome antes de imprimir | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF15 | Falha injetada: erro no serviço de credencial exibe mensagem | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF16 | Pentest: brute-force bloqueado após 5 tentativas | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF17 | Sessão: token invalidado após 30 min de inatividade | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | I | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF18 | RBAC API: POST triagem como Paciente retorna 403 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | I | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF19 | Multi-tenant: médico da unidade A não acessa dados da unidade B | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | C | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF20 | IDOR: paciente A não acessa prontuário do paciente B | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - |
| TF21 | Integração: todos os campos do prontuário retornados | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | I | - | - | - | - | - | - | - | - | - | - | - |
| TF22 | Formulário: diagnóstico sem CID-10 gera aviso | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | C | - | - | - | - | - | - | - | - | - | - |
| TF23 | Imutabilidade: versões anteriores de consultas preservadas | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - |
| TF24 | Carga: k6 500 usuários/10 min, p95 < 2 s, disponib. ≥ 99,5% | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - |
| TF25 | Performance: query da fila < 500 ms com 1.000 pacientes | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - |
| TF26 | Chaos: SIGKILL durante salvamento de triagem (atomicidade) | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - |
| TF27 | Appium: compatibilidade Android 9/10/12/14 e iOS 14/16/17 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - |
| TF28 | Acessibilidade: WCAG 2.1 AA, contraste ≥ 4,5:1, TalkBack/VoiceOver | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - |
| TF29 | Offline: dados criados sem rede sincronizados em até 60 s | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | C | - | - | - |
| TF30 | TLS: ssllabs ≥ A, TLS ≥ 1.2, HSTS habilitado | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | I | - | - |
| TF31 | BD: SELECT confirma CPF/diagnóstico como ciphertext | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | C | - |
| TF32 | Auditoria: log de acesso imutável, retenção ≥ 5 anos | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | C |

---

## Distribuição por Integrante

| Integrante | Testes de Aceite | Testes de Controle de Falha |
|-----------|-----------------|---------------------------|
| Integrante 1 | T1, T2, T3, T4, T5 | TF1, TF2, TF3, TF4, TF5 |
| Integrante 2 | T6, T7, T8, T9, T10 | TF6, TF7, TF8, TF9, TF10 |
| Integrante 3 | T11, T12, T13, T14, T15 | TF11, TF12, TF13, TF14, TF15 |
| Integrante 4 | T16, T17, T18, T19, T20 | TF16, TF17, TF18, TF19, TF20 |
| Integrante 5 | T21, T22, T23, T24, T25 | TF21, TF22, TF23, TF24, TF25 |
| Integrante 6 | T26, T27, T28, T29, T30 | TF26, TF27, TF28, TF29, TF30, TF31, TF32 |

---

## Resumo de Cobertura

| Tipo | Total | Aprovado (A) | Implementado (I) | Em Construção (C) | Pendente (P) |
|------|-------|-------------|-----------------|-------------------|--------------|
| Testes de Aceite (T#) | 30 | 0 | 14 | 9 | 7 |
| Testes de Controle de Falha (TF#) | 32 | 0 | 10 | 10 | 12 |
| **Total** | **62** | **0** | **24** | **19** | **19** |

---

*Referências metodológicas: CARPINETTI, L. C. R. Gestão da qualidade. São Paulo: Atlas, 2016; LOZADA, G.; AFFONSO, L. M. F.; PEZZATTO, A. T. Sistema de controle da qualidade. Porto Alegre: SAGAH, 2018.*
