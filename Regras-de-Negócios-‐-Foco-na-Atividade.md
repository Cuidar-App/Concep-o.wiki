# Regras de Negócio, Restrições e Premissas (Foco na Atividade)

Este documento contém as diretrizes operacionais, limitações tecnológicas, restrições legais e condições de projeto que regem o desenvolvimento e a implantação da plataforma de gestão de chamados hospitalares.

---

## 1. Regras de Negócio (Foco na Atividade)

As regras abaixo definem as políticas operacionais da instituição que o software automatiza.

| Código | Título |
| :--- | :--- |
| **RN01** | Direcionamento de Chamados Não Clínicos |
| **RN02** | Escalonamento de Segurança |
| **RN03** | Unicidade de Atendimento |
| **RN04** | Validação de Encerramento |
| **RN05** | Precedência de Risco Clínico |

### RN01 — Direcionamento de Chamados Não Clínicos
Solicitações de infraestrutura e manutenção possuem roteamento direto para os setores operacionais, sem necessidade de validação ou triagem pela equipe de enfermagem.

### RN02 — Escalonamento de Segurança
Chamados categorizados como "Emergência" ou "Dor Forte" sem aceite em até 3 minutos acionam notificação imediata da supervisão da ala, garantindo a assistência tempestiva.

### RN03 — Unicidade de Atendimento
Cada chamado permite o atendimento de apenas um profissional por vez, garantindo a otimização dos recursos humanos e evitando a duplicidade de deslocamento.

### RN04 — Validação de Encerramento
A conclusão do atendimento é condicionada à confirmation presencial do profissional no dispositivo móvel, garantindo que o registro de atendimento seja encerrado somente após a assistência realizada no leito.

### RN05 — Precedência de Risco Clínico
A prioridade de atendimento é regida pela gravidade da solicitação (categoria Saúde/Socorro), possuindo precedência absoluta sobre a ordem cronológica de chegada dos chamados.

---

## 2. Restrições do Projeto (Técnicas, Legais e Operacionais)

Fatores externos e limitações mandatórias que delimitam o desenvolvimento do projeto.

| Código | Título |
| :--- | :--- |
| **RE01** | Conformidade Legal (LGPD) |
| **RE02** | Delimitação de Infraestrutura de Rede |
| **RE03** | Padrão de Acessibilidade de Interface |
| **RE04** | Ecossistema de Dispositivos Suportados |

### RE01 — Conformidade Legal (LGPD)
Alinhamento obrigatório com as diretrizes da Lei Geral de Proteção de Dados (Lei nº 13.709/2018), sendo vedada a exibição ou exposição de dados sensíveis e históricos clínicos de pacientes em telas de acesso público ou coletivo.

### RE02 — Delimitação de Infraestrutura de Rede
Operação restrita e exclusiva sob a infraestrutura de Wi-Fi interna homologada pelo hospital, como mecanismo obrigatório de segurança cibernética e isolamento de tráfego.

### RE03 — Padrão de Acessibilidade de Interface
Interface do terminal do paciente projetada sob diretrizes estritas de alta acessibilidade — elementos visuais expandidos, tipografia adequada e paleta de alto contraste — para viabilizar o uso por usuários com limitations motoras ou visuais.

### RE04 — Ecossistema de Dispositivos Suportados
Compatibilidade nativa obrigatória com os sistemas operacionais Android e iOS, limitada aos modelos de smartphones e tablets formalmente homologados pelo setor de TI da instituição hospitalar.

---

## 3. Premissas de Sucesso do Projeto

Condições aceitas como verdadeiras para que o planejamento do projeto seja viável.

| Código | Título |
| :--- | :--- |
| **PR01** | Infraestrutura de Conectividade |
| **PR02** | Engajamento e Adesão Operacional |
| **PR03** | Integração com Sistemas Legados (HIS) |
| **PR04** | Capacitação Continuada |
| **PR05** | Domínio de Usabilidade |
| **PR06** | Disponibilidade de APIs de Terceiros |

### PR01 — Infraestrutura de Conectividade
Existência de cobertura integral, estável e de alta disponibilidade de sinal Wi-Fi em todas as dependências de internação, corredores e postos de enfermagem da instituição.

### PR02 — Engajamento e Adesão Operacional
Utilização contínua e ativa de dispositivos móveis (corporativos ou particulares validados) por parte da equipe assistencial durante a totalidade de seus turnos de trabalho.

### PR03 — Integração com Sistemas Legados (HIS)
Disponibilização de chaves de API, documentos técnicos ou barramentos de integração para consulta direta à base de dados do Sistema de Informação Hospitalar (HIS), viabilizando a sincronização automatizada da ocupação de leitos.

### PR04 — Capacitação Continuada
Disponibilidade de um programa institucional estruturado de ambientação e treinamento, conduzido pela equipe de triagem, destinado aos pacientes idosos e seus acompanhantes no ato da admissão hospitalar.

### PR05 — Domínio de Usabilidade
Adoção de padrões de design de interface simplificados e intuitivos (Heurísticas de Nielsen), assumindo que o público-alvo possui familiaridade básica com interações em telas sensíveis ao toque (touchscreen).

### PR06 — Disponibilidade de APIs de Terceiros
Fornecimento e estabilidade das APIs de comunicação e SDKs por parte dos fabricantes de hardware (dispositivos móveis e wearables/smartwatches), permitindo a captação e o envio de alertas de vibração e notificações push sem bloqueios dos sistemas operacionais.