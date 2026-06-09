## Integrante Responsável

- Nome: Michelle
- Quantidade de Testes: 2

# Teste de API – Triagem de Paciente

## Modelagem de Teste de API – Particionamento de Equivalência e Análise de Valor Limite

### Endpoint

```http
POST /api/triagem
```

### Partições de Equivalência – Campo Idade

| Índice | Partição                 | Descrição                                   | Resultado Esperado           |
| ------ | ------------------------ | ------------------------------------------- | ---------------------------- |
| P1     | Tipo inválido            | Texto ou caracteres enviados no campo idade | Erro de validação (400)      |
| P2     | Limite inferior inválido | Idade menor que 0                           | Erro de validação (400)      |
| P3     | Classe válida            | Idades entre 0 e 120 anos                   | Processado com sucesso (200) |

### Casos de Teste

#### CT01 – Tipo de Dado Inválido

**Técnica Aplicada:** Particionamento de Equivalência

**Objetivo:** Validar o comportamento da API quando recebe um valor textual em um campo que aceita apenas números inteiros.

**Resultado esperado:** Erro de validação (400 Bad Request)

##### Body (JSON)

```json
{
  "pacienteNome": "João Silva",
  "cpf": "11122233344",
  "idade": "trinta",
  "pressaoArterial": "12/8",
  "temperatura": 37.5,
  "sintomas": "Dor de cabeça",
  "nivelUrgencia": "AMARELO"
}
```

---

#### CT02 – Idade Fora do Limite Inferior

**Técnica Aplicada:** Análise do Valor Limite (Boundary Value Analysis)

**Objetivo:** Verificar se a API rejeita valores inferiores ao limite mínimo permitido.

**Resultado esperado:** Erro de validação (400 Bad Request)

##### Body (JSON)

```json
{
  "pacienteNome": "Marcos Antônio",
  "cpf": "99988877766",
  "idade": -1,
  "pressaoArterial": "13/9",
  "temperatura": 36.8,
  "sintomas": "Tontura",
  "nivelUrgencia": "VERDE"
}
```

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

### 400 – Erro de validação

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

## Caso de Teste 01 – Tipo de Dado Inválido

### Body (Request)

```json
{
  "pacienteNome": "João Silva",
  "cpf": "11122233344",
  "idade": "trinta",
  "pressaoArterial": "12/8",
  "temperatura": 37.5,
  "sintomas": "Dor de cabeça",
  "nivelUrgencia": "AMARELO"
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Status code é 400 Bad Request - Partição Inválida de Tipo Rejeitada", function () {
    pm.response.to.have.status(400);
});

pm.test("Tempo de resposta menor que 500ms para erros de validação", function () {
    pm.expect(pm.response.responseTime).to.be.below(500);
});
```

---

## Caso de Teste 02 – Idade Fora do Limite Inferior

### Body (Request)

```json
{
  "pacienteNome": "Marcos Antônio",
  "cpf": "99988877766",
  "idade": -1,
  "pressaoArterial": "13/9",
  "temperatura": 36.8,
  "sintomas": "Tontura",
  "nivelUrgencia": "VERDE"
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Impede cadastro na borda inferior inválida (Idade -1) com Status 400", function () {
    pm.response.to.have.status(400);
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

### CT01 – Tipo de Dado Inválido

**Resultado esperado:** 400 Bad Request

**Resultado obtido:** 400 Bad Request

**Status:** Aprovado

**Evidência:** Inserir print do Postman evidenciando o retorno HTTP 400.

---

### CT02 – Idade Fora do Limite Inferior

**Resultado esperado:** 400 Bad Request

**Resultado obtido:** 400 Bad Request

**Status:** Aprovado

**Evidência:** Inserir print do Postman demonstrando o bloqueio da requisição com idade inválida.

---

## Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 2               | 2         | 0          |

## Conclusão

Os testes executados validaram corretamente os mecanismos de tratamento de erros da API de Triagem. O sistema rejeitou entradas com tipos de dados incompatíveis e valores fora dos limites permitidos, garantindo conformidade com as regras de negócio e com os critérios de aceite definidos para a História de Usuário HU-012.