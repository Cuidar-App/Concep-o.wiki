# Regras de Negócio, Restrições e Premissas (Foco na Atividade)

Este documento reúne as diretrizes operacionais, limitações tecnológicas, restrições legais e premissas de projeto que regem o desenvolvimento e a implantação da plataforma de gestão de solicitações hospitalares.

---

## 1. Regras de Negócio (Foco na Atividade)

* **RN01 - Direcionamento de Chamados Não Clínicos:** Solicitações de infraestrutura e manutenção possuem fluxo direto para os setores operacionais, sem necessidade de validação ou triagem pela equipe de enfermagem.
* **RN02 - Escalonamento de Segurança:** Chamados categorizados como "Emergência" ou "Dor Forte" sem aceite em até 3 minutos exigem a notificação imediata da supervisão da ala para garantir a assistência tempestiva.
* **RN03 - Unicidade de Atendimento:** Cada chamado permite o aceite de apenas um profissional por vez, assegurando a otimização dos recursos humanos e evitando a duplicidade de deslocamento.
* **RN04 - Validação de Encerramento:** A conclusão do atendimento é condicionada à confirmação presencial do profissional no dispositivo móvel, garantindo que o ciclo só seja fechado após a assistência realizada no leito.
* **RN05 - Precedência de Risco Clínico:** A prioridade de atendimento é regida pela gravidade da solicitação (Saúde/Socorro), possuindo precedência absoluta sobre a ordem cronológica de chegada no fluxo de trabalho das equipes.

---

## 2. Restrições do Projeto (Técnicas, Legais e Operacionais)

* **RE01 - Conformidade Legal (LGPD):** Obrigatoriedade de alinhamento com as diretrizes da Lei Geral de Proteção de Dados, vedando a exibição ou exposição de dados sensíveis e históricos clínicos de pacientes em telas de acesso público ou coletivo.
* **RE02 - Delimitação de Infraestrutura de Rede:** Operação restrita e exclusiva sob a infraestrutura de Wi-Fi interna homologada pelo hospital, agindo como mecanismo mandatório de segurança cibernética e isolamento de tráfego.
* **RE03 - Padrão de Acessibilidade de Interface:** Interface do terminal do paciente projetada sob diretrizes estritas de alta acessibilidade (elementos visuais expandidos, tipografia adequada e paleta de alto contraste) para viabilizar o uso por indivíduos com limitações motoras ou visuais decorrentes da idade avançada.
* **RE04 - Ecossistema de Dispositivos Suportados:** Compatibilidade nativa obrigatória com os sistemas operacionais Android e iOS, limitada aos modelos de smartphones e tablets formalmente homologados pelo setor de TI da instituição hospitalar.

---

## 3. Premissas de Sucesso do Projeto

* **PR01 - Infraestrutura de Conectividade:** Existência de cobertura integral, estável e de alta disponibilidade de sinal Wi-Fi em todas as dependências de internação, corredores e postos de enfermagem da instituição.
* **PR02 - Engajamento e Adesão Operacional:** Utilização contínua e ativa de dispositivos móveis (corporativos ou particulares validados) por parte da equipe assistencial durante a totalidade de seus turnos de trabalho.
* **PR03 - Integração com Sistemas Legados (HIS):** Disponibilização de chaves de API, documentação técnica ou barramentos de integração para consulta direta à base de dados do Sistema de Informação Hospitalar (HIS), viabilizando a sincronização automatizada da ocupação de leitos.
* **PR04 - Capacitação Continuada:** Disponibilidade de um programa institucional estruturado de ambientação e treinamento rápido conduzido pela equipe de triagem para os pacientes idosos e seus respectivos acompanhantes no ato da admissão hospitalar.
* **PR05 - Domínio de Usabilidade:** Adoção de padrões de design de interface simplificados e intuitivos (Heurísticas de Nielsen), assumindo que o público-alvo idoso possui familiaridade básica pregressa com interações em telas sensíveis ao toque (touchscreen).
* **PR06 - Disponibilidade de APIs de Terceiros:** Fornecimento e estabilidade das APIs de comunicação e SDKs por parte das fabricantes de hardware (dispositivos móveis e wearables/smartwatches), permitindo o recebimento e o envio de alertas de vibração e notificações push sem bloqueios dos sistemas operacionais.