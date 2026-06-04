# Requisitos Funcionais e Critérios de Aceitação - Foco no Sistema

Esta página lista os requisitos funcionais do AppCuidar+, ordenados por prioridade (Alta a Média), com seus critérios de aceitação escritos no formato Gherkin. Cada requisito possui identificador único, classificação, escopo e rastreabilidade com as Regras de Negócio (RN) e Histórias de Usuário (HdU) das quais foi originado.

---

## Prioridade Alta

---

### RF01 - Triagem de Emergência

**Escopo:** Sistema completo

**RN Relacionada:** RN02 (Escalonamento de Segurança), RN05 (Precedência de Risco Clínico)

**HdU Relacionada:** HdU1 - Dona Clara (Enfermeira da Triagem)

**Descrição:** O sistema deve garantir que chamados categorizados como alta prioridade interrompam o fluxo normal de atendimento da enfermagem, acionando alerta imediato em todos os dispositivos da ala.

**Critério de Aceitação - Formato Gherkin**

Cenário: Paciente aciona o botão de socorro.

```gherkin
Dado que o paciente está em situação de mal-estar súbito
Quando o paciente pressiona o botão físico ou virtual "SOCORRO"
Então o sistema deve disparar um alerta sonoro em todos os dispositivos da equipe de enfermagem da ala
E o painel central do posto de enfermagem deve exibir o leito em vermelho pulsante
E o sistema deve registrar o horário exato do acionamento para controle de auditoria
```

---

### RF02 - Gestão de Atendimento

**Escopo:** Sistema completo

**RN Relacionada:** RN03 (Unicidade de Atendimento)

**HdU Relacionada:** HdU1 - Dona Clara (Enfermeira da Triagem), HdU2 - Seu Roberto (Atendente de Internação)

**Descrição:** O sistema deve garantir que cada chamado seja aceito por apenas um profissional por vez, impedindo o deslocamento duplicado de equipe para a mesma solicitação.

**Critério de Aceitação - Formato Gherkin**

Cenário: Enfermeiro aceita um chamado pendente.

```gherkin
Dado que há uma lista de chamados pendentes no aplicativo do enfermeiro
Quando o enfermeiro seleciona o chamado do "Leito 105" e confirma a ação "Assumir"
Então o chamado deve mudar o status para "Em Atendimento" imediatamente
E o chamado deve ser removido da fila de pendentes dos demais membros da equipe
E o sistema deve exibir na tela do paciente o nome do profissional responsável pelo atendimento
```

---

### RF03 - Solicitação de Itens de Conforto

**Escopo:** Componente: módulo de chamados não clínicos

**RN Relacionada:** RN01 (Direcionamento de Chamados Não Clínicos)

**HdU Relacionada:** HdU3 - Dona Marta (Paciente Recém-alta)

**Descrição:** O sistema deve permitir que o paciente solicite itens de apoio não clínico (água, limpeza, hotelaria) e direcione a demanda ao setor responsável, sem acionar a equipe de enfermagem.

**Critério de Aceitação - Formato Gherkin**

Cenário: Paciente solicita água pelo aplicativo.

```gherkin
Dado que o paciente está na interface "Menu de Conforto"
Quando o paciente seleciona a opção "Solicitar Água"
Então o sistema deve encaminhar uma notificação para a equipe de Nutrição/Copa
E o sistema não deve notificar a equipe de enfermagem
E o sistema deve exibir na tela do paciente a mensagem: "Pedido de água enviado à Copa"
```

---

## Prioridade Média

---

### RF04 - Escalonamento por Inatividade

**Escopo:** Sistema completo

**RN Relacionada:** RN02 (Escalonamento de Segurança)

**HdU Relacionada:** HdU1 - Dona Clara (Enfermeira da Triagem), HdU2 - Seu Roberto (Atendente de Internação)

**Descrição:** O sistema deve garantir que nenhum chamado fique sem resposta além do tempo de atendimento previsto, notificando automaticamente o supervisor responsável quando o prazo for excedido.

**Critério de Aceitação - Formato Gherkin**

Cenário: Chamado de higiene não é atendido no tempo previsto.

```gherkin
Dado que um chamado de "Limpeza de Leito" foi aberto há 20 minutos
E nenhum colaborador da equipe de higiene aceitou a tarefa
Quando o sistema verifica o tempo de espera em relação ao SLA definido
Então o sistema deve enviar uma notificação de "Alerta de SLA Excedido" para o Supervisor de Hotelaria
E o chamado deve ter sua cor alterada de amarelo para laranja na fila de prioridades
```

---

### RF05 - Finalização e Coleta de Feedback

**Escopo:** Componente: módulo de encerramento e avaliação

**RN Relacionada:** RN04 (Validação de Encerramento)

**HdU Relacionada:** HdU1 - Dona Clara (Enfermeira da Triagem), HdU3 - Dona Marta (Paciente Recém-alta)

**Descrição:** O sistema deve coletar dados sobre a resolução do atendimento e a satisfação do paciente ao encerrar cada chamado, garantindo o registro do ciclo completo para fins de gestão de qualidade.

**Critério de Aceitação - Formato Gherkin**

Cenário: Profissional encerra o atendimento no leito.

```gherkin
Dado que o profissional concluiu a tarefa solicitada pelo paciente
Quando o profissional seleciona "Concluir Atendimento" em seu dispositivo
Então o sistema deve registrar o tempo total do ciclo, da abertura ao encerramento do chamado
E o sistema deve exibir na tela do paciente a pergunta: "Sua solicitação foi atendida corretamente?"
```

---

## Tabela Resumo de Rastreabilidade

| ID | Título | Tipo | Escopo | Prioridade | RN | HdU |
|---|---|---|---|---|---|---|
| RF01 | Triagem de Emergência | Funcional | Sistema completo | Alta | RN02, RN05 | HdU1 |
| RF02 | Gestão de Atendimento | Funcional | Sistema completo | Alta | RN03 | HdU1, HdU2 |
| RF03 | Solicitação de Itens de Conforto | Funcional | Componente | Alta | RN01 | HdU3 |
| RF04 | Escalonamento por Inatividade | Funcional | Sistema completo | Média | RN02 | HdU1, HdU2 |
| RF05 | Finalização e Coleta de Feedback | Funcional | Componente | Média | RN04 | HdU1, HdU3 |
