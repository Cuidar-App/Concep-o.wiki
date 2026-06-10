 **Técnica: Tabela de Decisão (TD)**

**Matriz de Decisão Base para os Casos 01**

| Condições / Variáveis | Regra 1 (Urgência) | Regra 2 (Conforto) | Regra 3 (Limpeza) | Regra 4 (Dados Inválidos) |
| :--- | :--- | :--- | :--- | :--- |
| **Tipo de Chamado** | Dor Forte | Conforto | Limpeza | Desconhecido |
| **Perfil Visualizador** | Enfermagem | Enfermagem | Higiene | Qualquer Perfil |
| **Ação: Alerta Visual** | Vermelho | Azul / Padrão | Painel Lista | Sem Alerta |
| **Ação: Vibração** | Contínua | Desativada | Desativada | Desativada |
| **Ação: Visível na Enfermagem?** | Sim | Sim | Não (RN01) | Não |

### CT-05 - Regras de Notificação e Cores para Enfermagem (Aceite)

* **História de Usuário Relacionada:** 2. Enfª. Cláudia (Enfermagem)
* **Tipo de Teste:** Aceite
* **Técnica Aplicada:** Tabela de Decisão (Foco nas Regras 1 e 2)
* **Pré-condições:** Aplicativo da enfermagem em execução em primeiro plano.

###  Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Simular um chamado de "Dor Forte" enviado pelo paciente. | O dispositivo da enfermeira dispara um alerta visual na cor vermelha e inicia vibração contínua. |
| 2 | A enfermeira executa um toque na tela sobre o botão de ação. | O sistema realiza o "Aceite" do chamado com apenas um toque, interrompendo o alerta e a vibração. |

###  Dados de Teste

* **Entradas:** Evento Chamado(Tipo="Dor Forte") -> Ação ToqueUnico(Aceite).
* **Resultados Esperados:** Ativação dos componentes de hardware (vibrador e tela vermelha) e encerramento do alerta pós-toque.
