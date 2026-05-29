Esta página apresenta a Matriz de Rastreabilidade do projeto AppCuidar+, mapeando os testes de aceite (T) e os testes de controle de falha (TF) diretamente às histórias de usuário (US), regras de negócio (RN) e aos modos de falha (F) identificados.

A estrutura está dividida em 6 tabelas para representar a distribuição de escopo entre os 6 integrantes do grupo. Cada tabela contém 5 testes de aceite e 5 testes de controle de falha, totalizando 60 testes exclusivos mapeados na totalidade do projeto.

### Legenda de Estados dos Testes:

* P: Pendente
* C: Em construção
* I: Implementado
* A: Aprovado
* R: Reprovado
* -: Não se aplica

### Matriz do Integrante 1 (Frontend do Paciente - Autonomia e UI)

* Histórias de Usuário / Requisitos Vinculados: US01 (Autenticação do paciente), US02 (Recuperação de senha), US03 (Sair da conta), US04 (Solicitar pedidos rápidos), US12 (Acompanhar os pedidos).
* Modos de Falha Vinculados: F01, F02, F03, F04, F05.

| Teste | US01 | US02 | US03 | US04 | US12 | F01 | F02 | F03 | F04 | F05 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| T01 | A | - | - | - | - | - | - | - | - | - |
| T02 | - | A | - | - | - | - | - | - | - | - |
| T03 | - | - | I | - | - | - | - | - | - | - |
| T04 | - | - | - | A | - | - | - | - | - | - |
| T05 | - | - | - | - | C | - | - | - | - | - |
| TF01 | - | - | - | - | - | A | - | - | - | - |
| TF02 | - | - | - | - | - | - | A | - | - | - |
| TF03 | - | - | - | - | - | - | - | I | - | - |
| TF04 | - | - | - | - | - | - | - | - | A | - |
| TF05 | - | - | - | - | - | - | - | - | - | C |

### Matriz do Integrante 2 (Backend e Estado do Paciente - Redução de Ansiedade)

* Histórias de Usuário / Requisitos Vinculados: US01 (Autenticação), US04 (Pedidos rápidos), US12 (Acompanhar pedidos), RNF01 (Sincronização em até 5s).
* Modos de Falha Vinculados: F06, F07, F08, F09, F10.

| Teste | US01 | US04 | US12 | RNF01 | F06 | F07 | F08 | F09 | F10 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| T06 | A | - | - | - | - | - | - | - | - |
| T07 | - | A | - | - | - | - | - | - | - |
| T08 | - | - | A | - | - | - | - | - | - |
| T09 | - | - | - | I | - | - | - | - | - |
| T10 | A | - | A | - | - | - | - | - | - |
| TF06 | - | - | - | - | A | - | - | - | - |
| TF07 | - | - | - | - | - | A | - | - | - |
| TF08 | - | - | - | - | - | - | I | - | - |
| TF09 | - | - | - | - | - | - | - | R | - |
| TF10 | - | - | - | - | - | - | - | - | A |

### Matriz do Integrante 3 (Alertas da Enfermagem - Priorização)

* Histórias de Usuário / Requisitos Vinculados: US05 (Chamado Enfermagem), US13 (Autenticação Colaborador), US16 (Painel de Chamados), RN10 (Priorização Urgência).
* Modos de Falha Vinculados: F11, F12, F13, F14, F15.

| Teste | US05 | US13 | US16 | RN10 | F11 | F12 | F13 | F14 | F15 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| T11 | A | - | - | - | - | - | - | - | - |
| T12 | - | A | - | - | - | - | - | - | - |
| T13 | - | - | I | - | - | - | - | - | - |
| T14 | - | - | - | A | - | - | - | - | - |
| T15 | A | - | I | - | - | - | - | - | - |
| TF11 | - | - | - | - | A | - | - | - | - |
| TF12 | - | - | - | - | - | I | - | - | - |
| TF13 | - | - | - | - | - | - | A | - | - |
| TF14 | - | - | - | - | - | - | - | I | - |
| TF15 | - | - | - | - | - | - | - | - | R |

### Matriz do Integrante 4 (Regras e Roteamento - Foco Clínico)

* Histórias de Usuário / Requisitos Vinculados: US05 (Chamado Enfermagem), US06 (Chamado Nutrição), US09 (Pedido Limpeza), US16 (Painel de Chamados), RN01 (Direcionamento Automático).
* Modos de Falha Vinculados: F16, F17, F18, F19, F20.

| Teste | US05 | US06 | US09 | US16 | RN01 | F16 | F17 | F18 | F19 | F20 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| T16 | - | - | - | - | A | - | - | - | - | - |
| T17 | A | - | - | - | - | - | - | - | - | - |
| T18 | - | I | - | - | - | - | - | - | - | - |
| T19 | - | - | A | - | - | - | - | - | - | - |
| T20 | - | - | - | I | - | - | - | - | - | - |
| TF16 | - | - | - | - | - | A | - | - | - | - |
| TF17 | - | - | - | - | - | - | A | - | - | - |
| TF18 | - | - | - | - | - | - | - | I | - | - |
| TF19 | - | - | - | - | - | - | - | - | A | - |
| TF20 | - | - | - | - | - | - | - | - | - | I |

### Matriz do Integrante 5 (Painel Operacional de Higiene - Descentralização)

* Histórias de Usuário / Requisitos Vinculados: US07 (Rouparia e Higiene), US09 (Pedido Limpeza), US16 (Painel de Chamados), US20 (Filtrar por Setor), RNF06 (Segurança LGPD).
* Modos de Falha Vinculados: F21, F22, F23, F24, F25.

| Teste | US07 | US09 | US16 | US20 | RNF06 | F21 | F22 | F23 | F24 | F25 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| T21 | A | - | - | - | - | - | - | - | - | - |
| T22 | - | I | - | - | - | - | - | - | - | - |
| T23 | - | - | A | - | - | - | - | - | - | - |
| T24 | - | - | - | A | - | - | - | - | - | - |
| T25 | - | - | - | - | I | - | - | - | - | - |
| TF21 | - | - | - | - | - | A | - | - | - | - |
| TF22 | - | - | - | - | - | - | A | - | - | - |
| TF23 | - | - | - | - | - | - | - | I | - | - |
| TF24 | - | - | - | - | - | - | - | - | A | - |
| TF25 | - | - | - | - | - | - | - | - | - | I |

### Matriz do Integrante 6 (Banco de Dados e Auditoria - Rastreabilidade SLA)

* Histórias de Usuário / Requisitos Vinculados: US18 (Iniciar chamado), US21 (Registrar Tempo), RN03 (Ciclo de Vida), RN05 (Tempo de Resposta SLA), RNF11 (Integridade de Logs).
* Modos de Falha Vinculados: F26, F27, F28, F29, F30.

| Teste | US18 | US21 | RN03 | RN05 | RNF11 | F26 | F27 | F28 | F29 | F30 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| T26 | A | - | - | - | - | - | - | - | - | - |
| T27 | - | I | - | - | - | - | - | - | - | - |
| T28 | - | - | A | - | - | - | - | - | - | - |
| T29 | - | - | - | A | - | - | - | - | - | - |
| T30 | - | - | - | - | I | - | - | - | - | - |
| TF26 | - | - | - | - | - | A | - | - | - | - |
| TF27 | - | - | - | - | - | - | A | - | - | - |
| TF28 | - | - | - | - | - | - | - | I | - | - |
| TF29 | - | - | - | - | - | - | - | - | R | - |
| TF30 | - | - | - | - | - | - | - | - | - | A |