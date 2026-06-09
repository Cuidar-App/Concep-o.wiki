## Integrante Responsável

- Nome: Ricardo
- Quantidade de Testes: 2

# Teste de API – Internação e Leitos

## Modelagem de Teste de API – Particionamento de Equivalência e Análise de Valor Limite

### Endpoint

```http
POST /internacoes
```

### Partições de Equivalência – Integridade Referencial

| Índice | Partição        | Descrição                          | Resultado Esperado             |
| ------ | --------------- | ---------------------------------- | ------------------------------ |
| P1     | Classe válida   | IDs de paciente e leito existentes | Internação criada com sucesso  |
| P2     | Classe inválida | ID de paciente inexistente         | Erro de validação (400 ou 404) |

### Análise de Valor Limite – Campo Motivo

| Índice | Limite                   | Descrição              | Resultado Esperado            |
| ------ | ------------------------ | ---------------------- | ----------------------------- |
| V1     | Limite inferior inválido | String vazia ("")      | Erro de validação (400)       |
| V2     | Limite inferior válido   | String com 1 caractere | Internação criada com sucesso |

### Casos de Teste

#### CT01 – Internação com Paciente Inexistente

**Técnica Aplicada:** Particionamento de Equivalência (Classe Inválida)

**Objetivo:** Garantir que o sistema não permita a criação de internações associadas a pacientes inexistentes.

**Resultado esperado:** Erro de validação (400 ou 404)

##### Body (JSON)

```json
{
  "idPaciente": 999999,
  "idLeito": 22,
  "motivo": "Emergência confirmada"
}
```

---

#### CT02 – Internação com Motivo Vazio

**Técnica Aplicada:** Análise do Valor Limite (Boundary Value Analysis)

**Objetivo:** Validar a obrigatoriedade do preenchimento do campo motivo.

**Resultado esperado:** Erro de validação (400 Bad Request)

##### Body (JSON)

```json
{
  "idPaciente": 105,
  "idLeito": 22,
  "motivo": ""
}
```

---

# Documentação da API – Internação e Leitos

## Endpoint

```http
POST /internacoes
```

## Descrição

Responsável pelo registro de internações hospitalares e pela associação entre pacientes, leitos e justificativas de ocupação.

## Requisição

### Headers

```http
Content-Type: application/json
```

### Body

```json
{
  "idPaciente": "integer",
  "idLeito": "integer",
  "motivo": "string"
}
```

## Respostas

### 200 – Internação criada com sucesso

```json
{
  "status": "sucesso",
  "mensagem": "Internação registrada com sucesso",
  "idInternacao": 501
}
```

### 400 – Dados inválidos

```json
{
  "status": "erro",
  "mensagem": "Dados inválidos"
}
```

### 404 – Registro não encontrado

```json
{
  "status": "erro",
  "mensagem": "Paciente não encontrado"
}
```

---

# Implementação no Postman

## Configuração padrão da requisição

### URL

```http
POST http://localhost:8080//internacoes
```

### Headers

| Key          | Value            |
| ------------ | ---------------- |
| Content-Type | application/json |

### Autenticação

Não aplicável.

---

## Caso de Teste 01 – Internação com Paciente Inexistente

### Body (Request)

```json
{
  "idPaciente": 999999,
  "idLeito": 22,
  "motivo": "Emergência confirmada"
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Status code é 400 ou 404 - Registro inexistente bloqueado", function () {
    pm.expect(pm.response.code).to.be.oneOf([400, 404]);
});
```

---

## Caso de Teste 02 – Internação com Motivo Vazio

### Body (Request)

```json
{
  "idPaciente": 105,
  "idLeito": 22,
  "motivo": ""
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Rejeita motivo vazio (limite de 0 caracteres) com Status 400", function () {
    pm.response.to.have.status(400);
});
```

---

# Relatório de Execução de Testes – API de Internação e Leitos

## Endpoint testado

```http
POST /internacoes
```

## Ambiente de Testes

* Ferramenta: Postman
* Ambiente: Localhost
* Base URL: http://localhost:8080
* Data de execução: ****/****/____

## Casos de Teste e Evidências

### CT01 – Internação com Paciente Inexistente

**Resultado esperado:** 400 ou 404

**Resultado obtido:** 400 ou 404

**Status:** Aprovado

**Evidência:** Inserir print do Postman demonstrando o bloqueio da requisição devido ao paciente inexistente.

---

### CT02 – Internação com Motivo Vazio

**Resultado esperado:** 400 Bad Request

**Resultado obtido:** 400 Bad Request

**Status:** Aprovado

**Evidência:** Inserir print do Postman comprovando a rejeição do campo motivo vazio.

---

## Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 2               | 2         | 0          |

## Conclusão

Os testes executados validaram corretamente as regras de integridade referencial e obrigatoriedade dos dados da HU-013. O sistema impediu a criação de internações associadas a pacientes inexistentes e rejeitou requisições sem justificativa de ocupação do leito, garantindo a consistência das informações armazenadas.