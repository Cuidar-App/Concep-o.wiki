# Modelo de Caso de Teste — Cuidar+

> Esta página define o **template padrão** e as **instruções** para criação de casos de teste no projeto Cuidar+.  
> Todos os casos de teste documentados na Wiki devem seguir este modelo.

---

## Template de Caso de Teste

```
ID:               CT-[TÉCNICA]-[NÚMERO][LETRA]
  Técnica:        Partição de Equivalência | Análise de Valor de Borda | Tabela de Decisão
  Referência:     [ID do teste de aceite (T#) ou controle de falha (TF#)]
  Integrante:     [Nome ou número do integrante responsável]

Título:           [Nome descritivo do caso de teste]
Objetivo:         [O que este caso verifica]

Pré-condições:
  - [Estado do sistema antes da execução]
  - [Dados necessários / configurações]

Entrada:
  - [Dado(s) de entrada utilizados]

Passos de Execução:
  1. [Passo 1]
  2. [Passo 2]
  3. [...]

Resultado Esperado:
  - [Comportamento esperado do sistema]
  - [Código HTTP esperado, se aplicável]
  - [Mensagem esperada, se aplicável]

Resultado Obtido:    [ A preencher durante a execução ]
Status:              [ Pendente | Em Construção | Implementado | Aprovado | Reprovado ]
```

---

## Instruções de Preenchimento

### ID do Caso de Teste
O ID segue o padrão `CT-[TÉCNICA]-[NÚMERO][LETRA]`:
- **CT** = Caso de Teste
- **TÉCNICA** = `PE` (Partição de Equivalência), `AVB` (Análise de Valor de Borda) ou `TD` (Tabela de Decisão)
- **NÚMERO** = número sequencial do grupo de casos (ex: 01, 02...)
- **LETRA** = letra que identifica o caso dentro do grupo (ex: a, b, c...)

Exemplos: `CT-PE-01a`, `CT-AVB-03b`, `CT-TD-02c`

### Técnicas de Teste de Caixa Preta

#### Partição de Equivalência (PE)
Divide os dados de entrada em **classes de equivalência** — grupos de valores que devem ser tratados da mesma forma pelo sistema. Para cada classe, cria-se ao menos um caso de teste.
- **Classe válida:** valores que o sistema deve aceitar
- **Classe inválida:** valores que o sistema deve rejeitar

#### Análise de Valor de Borda (AVB)
Testa os **limites** entre classes de equivalência, pois erros tendem a ocorrer nas fronteiras. Para cada limite, testa-se:
- O valor imediatamente abaixo do limite
- O valor exatamente no limite
- O valor imediatamente acima do limite

#### Tabela de Decisão (TD)
Modela combinações de **condições de entrada** e suas respectivas **ações (saídas)**. Cada coluna da tabela representa uma regra (combinação única de condições). Útil para lógicas complexas com múltiplos critérios.

### Status do Caso de Teste

| Status | Significado |
|--------|-------------|
| Pendente | Caso definido, ainda não implementado |
| Em Construção | Implementação em andamento |
| Implementado | Caso automatizado ou roteirizado, aguardando execução |
| Aprovado | Executado com resultado conforme o esperado |
| Reprovado | Executado com resultado diferente do esperado |

### Referência aos Testes de Aceite e Controle de Falha
Cada caso de teste deve referenciar ao menos um teste de aceite (T#) ou de controle de falha (TF#) definido na [Matriz de Rastreabilidade](./Monitoramento:-Rastreabilidade).

---

## Distribuição Mínima por Integrante

Cada integrante deve contribuir com pelo menos:
- **2 casos** usando Partição de Equivalência
- **2 casos** usando Análise de Valor de Borda
- **2 casos** usando Tabela de Decisão

**Total mínimo: 6 casos por integrante / 36 casos para o grupo de 6.**

---

## Páginas de Casos de Teste

Cada caso de teste está documentado em uma página filha de [Modelagem](./Modelagem).  
Consulte o índice completo em: **[Modelagem](./Modelagem)**
