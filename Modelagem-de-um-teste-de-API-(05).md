## Integrante Responsável

- Nome: Rômulo
- Quantidade de Testes: 2

# Teste de API – Avaliação de Atendimento

## Modelagem de Teste de API – Particionamento de Equivalência e Análise de Valor Limite

### Endpoint

```http
POST /api/avaliacoes
```

### Partições de Equivalência – Estrutura da Requisição

| Índice | Partição        | Descrição                                        | Resultado Esperado               |
| ------ | --------------- | ------------------------------------------------ | -------------------------------- |
| P1     | Classe válida   | Payload contendo idInternacao, nota e comentario | Avaliação registrada com sucesso |
| P2     | Classe inválida | Payload sem campo obrigatório idInternacao       | Erro de validação (400)          |

### Análise de Valor Limite – Campo Nota

| Índice | Limite                   | Descrição      | Resultado Esperado               |
| ------ | ------------------------ | -------------- | -------------------------------- |
| V1     | Limite inferior inválido | Nota igual a 0 | Erro de validação                |
| V2     | Limite inferior válido   | Nota igual a 1 | Avaliação registrada com sucesso |

### Casos de Teste

#### CT01 – Avaliação sem idInternacao

**Técnica Aplicada:** Particionamento de Equivalência (Classe Inválida)

**Objetivo:** Verificar se a API rejeita avaliações enviadas sem o identificador da internação.

**Resultado esperado:** Erro de validação (400 Bad Request)

##### Body (JSON)

```json
{
  "nota": 4,
  "comentario": "Atendimento satisfatório"
}
```

---

#### CT02 – Avaliação com Nota Mínima

**Técnica Aplicada:** Análise do Valor Limite (Boundary Value Analysis)

**Objetivo:** Validar a aceitação da menor nota permitida pela escala de avaliação.

**Resultado esperado:** Avaliação registrada com sucesso (200 OK)

##### Body (JSON)

```json
{
  "idInternacao": 50,
  "nota": 1,
  "comentario": "Atendimento deixou a desejar"
}
```

---

# Documentação da API – Avaliação de Atendimento

## Endpoint

```http
POST /api/avaliacoes
```

## Descrição

Responsável pelo registro das avaliações dos atendimentos realizados durante a internação dos pacientes.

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
POST http://localhost:8080//api/avaliacoes
```

### Headers

| Key          | Value            |
| ------------ | ---------------- |
| Content-Type | application/json |

### Autenticação

Não aplicável.

---

## Caso de Teste 01 – Avaliação sem idInternacao

### Body (Request)

```json
{
  "nota": 4,
  "comentario": "Atendimento satisfatório"
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Rejeita avaliação sem idInternacao com Status 400", function () {
    pm.response.to.have.status(400);
});
```

---

## Caso de Teste 02 – Avaliação com Nota Mínima

### Body (Request)

```json
{
  "idInternacao": 50,
  "nota": 1,
  "comentario": "Atendimento deixou a desejar"
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Status 200 OK para nota mínima válida (1)", function () {
    pm.response.to.have.status(200);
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
* Base URL: http://localhost:8080
* Data de execução: ****/****/____

## Casos de Teste e Evidências

### CT01 – Avaliação sem idInternacao

**Resultado esperado:** 400 Bad Request

**Resultado obtido:** 400 Bad Request

**Status:** Aprovado

**Evidência:** Inserir print do Postman demonstrando o erro causado pela ausência do campo obrigatório `idInternacao`.

---

### CT02 – Avaliação com Nota Mínima

**Resultado esperado:** 200 OK

**Resultado obtido:** 200 OK

**Status:** Aprovado

**Evidência:** Inserir print do Postman demonstrando o sucesso da avaliação com nota mínima válida.

---

## Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 2               | 2         | 0          |

## Conclusão

Os testes executados validaram corretamente as regras de estrutura da requisição e os limites mínimos da escala de avaliação definidos na HU-014. O sistema rejeitou payloads incompletos e aceitou a menor nota válida permitida, garantindo a integridade e a confiabilidade dos dados de avaliação registrados.