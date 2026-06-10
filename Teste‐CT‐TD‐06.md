# Teste-CT-TD-06

## Técnica: Tabela de Decisão (TD)

### Matriz de Decisão Base para o Caso 06

| Condições / Variáveis | Regra 3 (Limpeza) |
|----------------------|-------------------|
| Tipo de Chamado | Limpeza |
| Visualizador de Perfil | Higiene |
| Ação: Alerta Visual | Painel Lista |
| Ação: Vibração | Desativada |
| Ação: Visível na Enfermagem? | Não (RN01) |

---

# CT-06 - Visualização Exclusiva de Limpeza para Higiene

- **História de Usuário Relacionada:** Ricardo (Equipe de Higiene)
- **Tipo de Teste:** Aceite
- **Técnica Aplicada:** Tabela de Decisão (Regra 3)
- **Pré-condições:** Ricardo autenticado no painel de Higiene.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|------|-----------------|--------------------|
| 1 | Um paciente abre um chamado de limpeza. | O chamado é registrado no sistema com a categoria "Limpeza". |
| 2 | Ricardo acessa o painel operacional da equipe de Higiene. | O chamado aparece na lista operacional da equipe de Higiene. |
| 3 | Verificar as informações apresentadas no chamado. | O sistema exibe corretamente os dados do leito e o horário da solicitação. |

## Dados de Teste

- **Entradas:** Categoria = Limpeza.
- **Resultados Esperados:** O chamado é exibido exclusivamente para o perfil Higiene, conforme definido na Regra 3 da matriz de decisão. As informações do leito e horário da solicitação são apresentadas corretamente para execução do atendimento.