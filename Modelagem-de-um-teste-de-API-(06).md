## Integrante Responsável

- Nome: Wemerson
- Quantidade de Testes: 2

# Teste de API – Avaliação de Atendimento

## Modelagem de Teste de API – Análise do Valor Limite

### Endpoint

```http
POST /api/avaliacoes
```

### Análise de Valor Limite – Campo Nota

| Índice | Limite                   | Descrição      | Resultado Esperado               |
| ------ | ------------------------ | -------------- | -------------------------------- |
| V1     | Limite inferior válido   | Nota igual a 1 | Avaliação registrada com sucesso |
| V2     | Limite superior válido   | Nota igual a 5 | Avaliação registrada com sucesso |
| V3     | Limite superior inválido | Nota igual a 6 | Erro de validação (400)          |

### Casos de Teste

#### CT01 – Avaliação com Nota Máxima Válida

**Técnica Aplicada:** Análise do Valor Limite (Boundary Value Analysis)

**Objetivo:** Validar a aceitação do valor máximo permitido pela escala de avaliação.

**Resultado esperado:** Avaliação registrada com sucesso (200 OK)

##### Body (JSON)

```json
{
  "idInternacao": 55,
  "nota": 5,
  "comentario": "Excelente atendimento"
}
```

---

#### CT02 – Avaliação Fora do Limite Superior

**Técnica Aplicada:** Análise do Valor Limite (Boundary Value Analysis)

**Objetivo:** Verificar se o sistema bloqueia notas acima do valor máximo permitido.

**Resultado esperado:** Erro de validação (400 Bad Request)

##### Body (JSON)

```json
{
  "idInternacao": 55,
  "nota": 6,
  "comentario": "Nota além do permitido"
}
```

---

# Documentação da API – Avaliação de Atendimento

## Endpoint

```http
POST /api/avaliacoes
```

## Descrição

Responsável pelo registro das avaliações realizadas pelos pacientes sobre os atendimentos recebidos durante a internação.

## Requisição

### Headers

```http
Content-Type: application/json
```

### Body

```json
{
  "idInternacao": "integer",
  "nota": "integer",
  "comentario": "string"
}
```

## Respostas

### 200 – Avaliação registrada com sucesso

```json
{
  "status": "sucesso",
  "mensagem": "Avaliação registrada com sucesso"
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
POST http://localhost:8080/api/avaliacoes
```

### Headers

| Key          | Value            |
| ------------ | ---------------- |
| Content-Type | application/json |

### Autenticação

Não aplicável.

---

## Caso de Teste 01 – Avaliação com Nota Máxima Válida

### Body (Request)

```json
{
  "idInternacao": 55,
  "nota": 5,
  "comentario": "Excelente atendimento"
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Status 200 OK para nota máxima válida (5)", function () {
    pm.response.to.have.status(200);
});
```

---

## Caso de Teste 02 – Avaliação Fora do Limite Superior

### Body (Request)

```json
{
  "idInternacao": 55,
  "nota": 6,
  "comentario": "Nota além do permitido"
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Rejeita nota fora do limite superior (6) com Status 400", function () {
    pm.response.to.have.status(400);
});
```

---

# Relatório de Execução de Testes – API de Avaliação de Atendimento

## Endpoint testado

```http
POST /api/avaliacoes
```

## Ambiente de Testes

* Ferramenta: Postman
* Ambiente: Localhost
* Base URL: http://localhost:8080/
* Data de execução: ****/****/____

## Casos de Teste e Evidências

### CT01 – Avaliação com Nota Máxima Válida

**Resultado esperado:** 200 OK

**Resultado obtido:** 200 OK

**Status:** Aprovado

**Evidência:** Inserir print do Postman demonstrando o sucesso da avaliação com nota máxima permitida.

---

### CT02 – Avaliação Fora do Limite Superior

**Resultado esperado:** 400 Bad Request

**Resultado obtido:** 400 Bad Request

**Status:** Aprovado

**Evidência:** Inserir print do Postman demonstrando a rejeição da nota acima do limite permitido.

---

## Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 2               | 2         | 0          |

## Conclusão

Os testes executados validaram corretamente os limites superiores da escala de avaliação definida na HU-014. O sistema aceitou a nota máxima permitida (5) e rejeitou valores acima da faixa estabelecida, garantindo a integridade dos indicadores de qualidade e a confiabilidade das métricas de satisfação dos pacientes.