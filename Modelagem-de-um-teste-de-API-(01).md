<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Teste de API – Triagem de Paciente</h1><h2>Modelagem de Teste de API – Particionamento de Equivalência e Análise de Valor Limite</h2><h3>Endpoint</h3><pre><code class="language-http">POST /api/triagem
</code></pre>

<h3>Partições de Equivalência – Campo Idade</h3>

Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Idade inválida | Idade negativa ou valor textual | Erro de validação
P2 | Limite inferior válido | Idade igual a 0 | Processado com sucesso
P3 | Idade válida | Idades entre 1 e 120 anos | Processado com sucesso
P4 | Idade inválida | Idade acima de 120 anos | Erro de validação

</html># Teste de API – Triagem de Paciente

## Modelagem de Teste de API – Particionamento de Equivalência e Análise de Valor Limite

### Endpoint

```http
POST /api/triagem
```

### Partições de Equivalência – Campo Idade

| Índice | Partição               | Descrição                       | Resultado Esperado     |
| ------ | ---------------------- | ------------------------------- | ---------------------- |
| P1     | Idade inválida         | Idade negativa ou valor textual | Erro de validação      |
| P2     | Limite inferior válido | Idade igual a 0                 | Processado com sucesso |
| P3     | Idade válida           | Idades entre 1 e 120 anos       | Processado com sucesso |
| P4     | Idade inválida         | Idade acima de 120 anos         | Erro de validação      |

### Partições de Equivalência – Campo Nível de Urgência

| Índice | Partição       | Descrição                  | Resultado Esperado     |
| ------ | -------------- | -------------------------- | ---------------------- |
| P5     | Valor válido   | AMARELO, VERMELHO ou VERDE | Processado com sucesso |
| P6     | Valor inválido | Valor inexistente ou nulo  | Erro de validação      |

### Casos de Teste

#### CT01 – Partição P3 e P5 (Paciente padrão)

```json
{
  "pacienteNome": "Carlos Silva",
  "cpf": "12345678900",
  "idade": 45,
  "pressaoArterial": "12/8",
  "temperatura": 37.2,
  "sintomas": "Dores abdominais",
  "nivelUrgencia": "AMARELO"
}
```

**Resultado esperado:** Processado com sucesso (200 OK)

---

#### CT02 – Limite Inferior Válido (P2)

```json
{
  "pacienteNome": "Bebê Souza",
  "cpf": "00000000000",
  "idade": 0,
  "pressaoArterial": "N/A",
  "temperatura": 36.5,
  "sintomas": "Choro contínuo",
  "nivelUrgencia": "VERDE"
}
```

**Resultado esperado:** Processado com sucesso (200 OK)

---

# Documentação da API – Triagem

## Endpoint

```http
POST /api/triagem
```

## Descrição

Responsável por realizar a triagem inicial dos pacientes com base nos sintomas informados e no nível de urgência.

## Requisição

### Headers

```http
Content-Type: application/json
```

### Body

```json
{
  "pacienteNome": "string",
  "cpf": "string",
  "idade": "integer",
  "pressaoArterial": "string",
  "temperatura": "float",
  "sintomas": "string",
  "nivelUrgencia": "string"
}
```

## Respostas

### 200 – Triagem realizada com sucesso

```json
{
  "status": "sucesso",
  "mensagem": "Triagem realizada com sucesso"
}
```

### 400 – Dados inválidos

```json
{
  "status": "erro",
  "mensagem": "Dados inválidos"
}
```

---

# Implementação no Postman

## Configuração padrão da requisição

### URL

```http
POST http://localhost:8080/api/triagem
```

### Headers

| Key          | Value            |
| ------------ | ---------------- |
| Content-Type | application/json |

### Autenticação

Não aplicável.

---

## Caso de Teste 01 – Paciente padrão

### Body (Request)

```json
{
  "pacienteNome": "Carlos Silva",
  "cpf": "12345678900",
  "idade": 45,
  "pressaoArterial": "12/8",
  "temperatura": 37.2,
  "sintomas": "Dores abdominais",
  "nivelUrgencia": "AMARELO"
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
```

---

## Caso de Teste 02 – Recém-nascido

### Body (Request)

```json
{
  "pacienteNome": "Bebê Souza",
  "cpf": "00000000000",
  "idade": 0,
  "pressaoArterial": "N/A",
  "temperatura": 36.5,
  "sintomas": "Choro contínuo",
  "nivelUrgencia": "VERDE"
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
```

---

# Relatório de Execução de Testes – API de Triagem

## Endpoint testado

```http
POST /api/triagem
```

## Ambiente de Testes

* Ferramenta: Postman
* Ambiente: Localhost
* Base URL: http://localhost:8080/
* Data de execução: ****/****/____

## Casos de Teste e Evidências

### CT01 – Paciente padrão

**Resultado esperado:** 200 OK

**Resultado obtido:** 200 OK

**Status:** Aprovado

**Evidência:** Inserir print do Response Body no Postman.

---

### CT02 – Recém-nascido

**Resultado esperado:** 200 OK

**Resultado obtido:** 200 OK

**Status:** Aprovado

**Evidência:** Inserir print do Response Body no Postman.

---

## Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 2               | 2         | 0          |

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint de Triagem, não sendo identificadas falhas de validação ou inconsistências relacionadas às regras de negócio avaliadas.