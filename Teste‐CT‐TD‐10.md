# Teste-CT-TD-10

## Técnica: Tabela de Decisão (TD)

### Matriz de Decisão Base para o Caso 10

| Condições / Variáveis | Regra 1 (Urgência) |
|----------------------|-------------------|
| Tipo de Chamado | Dor Forte |
| Visualizador de Perfil | Enfermagem |
| Ação: Alerta Visual | Vermelho |
| Ação: Vibração | Contínua |
| Ação: Visível na Enfermagem? | Sim |

---

# CT-10 - Encerramento de Alerta após Aceite

- **História de Usuário Relacionada:** Enfª. Cláudia
- **Tipo de Teste:** Aceite
- **Técnica Aplicada:** Tabela de Decisão (Regra 1)
- **Pré-condições:** Chamado de Dor Forte ativo e exibido no painel da enfermagem.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|------|-----------------|--------------------|
| 1 | Receber um alerta de urgência referente a um chamado de "Dor Forte". | O sistema exibe o chamado com destaque visual vermelho e inicia vibração contínua no dispositivo. |
| 2 | Selecionar o botão "Aceite". | O chamado é assumido pela equipe de enfermagem e seu status é atualizado para atendimento em andamento. |
| 3 | Verificar o comportamento do dispositivo após o aceite. | A vibração contínua é interrompida e o alerta visual vermelho é encerrado imediatamente. |

## Dados de Teste

- **Entradas:** Tipo_Chamado = Dor Forte; Ação = Aceite.
- **Resultados Esperados:** Após a confirmação do aceite, o sistema interrompe imediatamente a vibração contínua e remove o alerta visual vermelho, indicando que o chamado foi assumido pela enfermagem conforme a Regra 1 da matriz de decisão.