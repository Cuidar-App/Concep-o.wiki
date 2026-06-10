# Teste-CT-TD-11

## Técnica: Tabela de Decisão (TD)

### Matriz de Decisão Base para o Caso 11

| Condições / Variáveis | Regra 1 (Urgência) | Regra 2 (Conforto) | Regra 3 (Limpeza) |
|----------------------|-------------------|-------------------|-------------------|
| Tipo de Chamado | Dor Forte | Conforto | Limpeza |
| Visualizador de Perfil | Enfermagem | Enfermagem | Higiene |
| Ação: Alerta Visual | Vermelho | Azul / Padrão | Painel Lista |
| Ação: Vibração | Contínua | Desativada | Desativada |
| Ação: Visível na Enfermagem? | Sim | Sim | Não (RN01) |

---

# CT-11 - Separação de Chamados por Perfil

- **História de Usuário Relacionada:** Enfermagem e Higiene
- **Tipo de Teste:** Controle de Falha
- **Técnica Aplicada:** Tabela de Decisão (Regras 1, 2 e 3)
- **Pré-condições:** Painéis da Enfermagem e Higiene conectados simultaneamente.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|------|-----------------|--------------------|
| 1 | Gerar um chamado de "Dor Forte" e um chamado de "Limpeza". | Ambos os chamados são registrados corretamente no sistema. |
| 2 | Consultar o painel da Enfermagem. | Apenas o chamado clínico de "Dor Forte" é exibido para a equipe de enfermagem. |
| 3 | Consultar o painel da Higiene. | Apenas o chamado de "Limpeza" é exibido para a equipe de higiene. |

## Dados de Teste

- **Entradas:** Tipo_Chamado = Dor Forte; Tipo_Chamado = Limpeza.
- **Resultados Esperados:** Cada perfil visualiza exclusivamente os chamados definidos pela matriz de decisão. O perfil Enfermagem visualiza apenas chamados clínicos autorizados (Regras 1 e 2), enquanto o perfil Higiene visualiza exclusivamente chamados operacionais de limpeza (Regra 3), garantindo a correta segregação das informações conforme a RN01.