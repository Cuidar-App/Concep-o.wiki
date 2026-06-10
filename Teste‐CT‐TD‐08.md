# Teste-CT-TD-08

## Técnica: Tabela de Decisão (TD)

### Matriz de Decisão Base para o Caso 08

| Condições / Variáveis | Regra 4 (Dados Inválidos) |
|----------------------|--------------------------|
| Tipo de Chamado | Desconhecido |
| Visualizador de Perfil | Qualquer Perfil |
| Ação: Alerta Visual | Sem Alerta |
| Ação: Vibração | Desativada |
| Ação: Visível na Enfermagem? | Não |

---

# CT-09 - Ausência de Alerta para Dados Inválidos

- **História de Usuário Relacionada:** Enfª. Cláudia
- **Tipo de Teste:** Controle de Falha
- **Técnica Aplicada:** Tabela de Decisão (Regra 4)
- **Pré-condições:** Aplicativo da enfermagem ativo.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|------|-----------------|--------------------|
| 1 | Simular o recebimento de uma categoria inválida. | A requisição é processada pelo sistema e identificada como dado inválido. |
| 2 | Observar a interface da enfermagem. | Nenhuma notificação é exibida no painel da enfermagem. |
| 3 | Verificar a vibração do dispositivo. | Não ocorre vibração no dispositivo. |

## Dados de Teste

- **Entradas:** Tipo_Chamado = NULL.
- **Resultados Esperados:** Nenhum alerta é gerado. O sistema aplica a Regra 4 da matriz de decisão, mantendo ausência de alerta visual, vibração desativada e não exibição para o perfil Enfermagem.