# Teste-CT-TD-04

## Técnica: Tabela de Decisão (TD)

### Matriz de Decisão Base para o Caso 04

| Condições / Variáveis | Regra 2 (Conforto) |
|----------------------|-------------------|
| Tipo de Chamado | Conforto |
| Visualizador de Perfil | Enfermagem |
| Ação: Alerta Visual | Azul / Padrão |
| Ação: Vibração | Desativada |
| Ação: Visível na Enfermagem? | Sim |

---

# CT-04 - Ausência de Vibração para Chamado de Conforto

- **História de Usuário Relacionada:** Enfª. Cláudia (Enfermagem)
- **Tipo de Teste:** Controle de Falha
- **Técnica Aplicada:** Tabela de Decisão (Regra 2 – Conforto)
- **Pré-condições:** Aplicativo da enfermagem em primeiro plano.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|------|-----------------|--------------------|
| 1 | Simular abertura de chamado "Conforto". | O sistema recebe e registra a solicitação. |
| 2 | Observar o comportamento do dispositivo. | Nenhuma vibração é acionada durante a exibição do chamado. |
| 3 | Validar o alerta visual. | O alerta visual azul/padrão permanece ativo até que o chamado seja aceito. |

## Dados de Teste

- **Entradas:** Evento Chamado(Tipo="Conforto").
- **Resultados Esperados:** Vibração desativada conforme definido na Regra 2 da matriz de decisão, mantendo apenas o alerta visual azul/padrão para o perfil Enfermagem.