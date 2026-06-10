# Teste-CT-TD-07

## Técnica: Tabela de Decisão (TD)

### Matriz de Decisão Base para o Caso 07

| Condições / Variáveis | Regra 4 (Dados Inválidos) |
|----------------------|--------------------------|
| Tipo de Chamado | Desconhecido |
| Visualizador de Perfil | Qualquer Perfil |
| Ação: Alerta Visual | Sem Alerta |
| Ação: Vibração | Desativada |
| Ação: Visível na Enfermagem? | Não |

---

# CT-07 - Tratamento de Tipo de Chamado Desconhecido

- **História de Usuário Relacionada:** Sistema de Chamados
- **Tipo de Teste:** Controle de Falha
- **Técnica Aplicada:** Tabela de Decisão (Regra 4)
- **Pré-condições:** Sistema operacional ativo.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|------|-----------------|--------------------|
| 1 | Enviar uma requisição contendo uma categoria inexistente. | O sistema recebe a solicitação e identifica que o tipo de chamado não corresponde a nenhuma categoria válida. |
| 2 | Verificar os painéis operacionais dos perfis disponíveis. | Nenhum chamado é exibido para qualquer perfil do sistema. |
| 3 | Verificar os mecanismos de notificação. | Nenhum alerta visual ou vibração é acionado. |

## Dados de Teste

- **Entradas:** Tipo_Chamado = "ABC123".
- **Resultados Esperados:** Aplicação da Regra 4 da matriz de decisão. O sistema não deve exibir o chamado em nenhum painel operacional, não deve gerar alertas visuais e não deve acionar vibração para categorias desconhecidas.