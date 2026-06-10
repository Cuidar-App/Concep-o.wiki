# Teste-CT-TD-12

## Técnica: Tabela de Decisão (TD)

### Matriz de Decisão Base para o Caso 12

| Condições / Variáveis | Regra 1 (Urgência) | Regra 2 (Conforto) | Regra 3 (Limpeza) | Regra 4 (Dados Inválidos) |
|----------------------|-------------------|-------------------|-------------------|--------------------------|
| Tipo de Chamado | Dor Forte | Conforto | Limpeza | Desconhecido |
| Visualizador de Perfil | Enfermagem | Enfermagem | Higiene | Qualquer Perfil |
| Ação: Alerta Visual | Vermelho | Azul / Padrão | Painel Lista | Sem Alerta |
| Ação: Vibração | Contínua | Desativada | Desativada | Desativada |
| Ação: Visível na Enfermagem? | Sim | Sim | Não (RN01) | Não |

---

# CT-12 - Validação Simultânea das Quatro Regras da Matriz

- **História de Usuário Relacionada:** Sistema de Chamados
- **Tipo de Teste:** Aceite
- **Técnica Aplicada:** Tabela de Decisão (Cobertura Completa da Matriz)
- **Pré-condições:** Painéis da Enfermagem e Higiene disponíveis.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|------|-----------------|--------------------|
| 1 | Criar chamados de "Dor Forte", "Conforto", "Limpeza" e categoria inválida. | Todos os registros são processados pelo sistema conforme as regras da matriz de decisão. |
| 2 | Consultar o painel da Enfermagem. | O painel exibe apenas os chamados de "Dor Forte" e "Conforto". |
| 3 | Consultar o painel da Higiene. | O painel exibe apenas o chamado de "Limpeza". |
| 4 | Verificar o tratamento da categoria inválida. | Nenhum alerta visual, vibração ou exibição é realizada para a categoria desconhecida. |

## Dados de Teste

- **Entradas:** Tipo_Chamado = Dor Forte; Tipo_Chamado = Conforto; Tipo_Chamado = Limpeza; Tipo_Chamado = Desconhecido.
- **Resultados Esperados:** Aplicação integral das Regras 1, 2, 3 e 4 da matriz de decisão. O sistema deve exibir chamados clínicos para Enfermagem, chamados operacionais de limpeza para Higiene e bloquear qualquer alerta ou exibição para dados inválidos.