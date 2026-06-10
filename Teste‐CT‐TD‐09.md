# Teste-CT-TD-09

## Técnica: Tabela de Decisão (TD)

### Matriz de Decisão Base para o Caso 09

| Condições / Variáveis | Regra 1 (Urgência) |
|----------------------|-------------------|
| Tipo de Chamado | Dor Forte |
| Visualizador de Perfil | Enfermagem |
| Ação: Alerta Visual | Vermelho |
| Ação: Vibração | Contínua |
| Ação: Visível na Enfermagem? | Sim |

---

# CT-09 - Priorização Visual de Dor Forte

- **História de Usuário Relacionada:** Enfª. Cláudia
- **Tipo de Teste:** Aceite
- **Técnica Aplicada:** Tabela de Decisão (Regra 1)
- **Pré-condições:** Painel da enfermagem aberto.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|------|-----------------|--------------------|
| 1 | Paciente envia chamado de "Dor Forte". | O chamado é registrado no sistema. |
| 2 | Enfermeira visualiza o painel. | O chamado aparece destacado em vermelho. |
| 3 | Validar prioridade do chamado. | O chamado é apresentado como urgência clínica para o perfil Enfermagem. |

## Dados de Teste

- **Entradas:** Tipo_Chamado = Dor Forte.
- **Resultados Esperados:** Alerta visual vermelho conforme a Regra 1 da matriz de decisão, com classificação do chamado como urgência clínica e visibilidade para o perfil Enfermagem.