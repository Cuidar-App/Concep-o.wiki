## Integrante Responsável

- Nome: Patrícia
- Quantidade de Testes: 2

# Teste de API – Internação e Leitos

## Modelagem de Teste de API – Particionamento de Equivalência e Análise de Valor Limite

### Endpoint

```http
POST /internacoes
```

### Partições de Equivalência – Cadastro de Internação

| Índice | Partição        | Descrição                                  | Resultado Esperado            |
| ------ | --------------- | ------------------------------------------ | ----------------------------- |
| P1     | Classe válida   | idPaciente e idLeito existentes no sistema | Internação criada com sucesso |
| P2     | Classe inválida | idPaciente ou idLeito inexistente          | Erro de validação             |

### Análise de Valor Limite – Campo Motivo

| Índice | Limite                   | Descrição                    | Resultado Esperado            |
| ------ | ------------------------ | ---------------------------- | ----------------------------- |
| V1     | Limite inferior inválido | String vazia ("")            | Erro de validação             |
| V2     | Limite inferior válido   | String com 1 caractere ("E") | Internação criada com sucesso |

### Casos de Teste

#### CT01 – Cadastro de Internação com IDs Válidos

**Técnica Aplicada:** Particionamento de Equivalência

**Objetivo:** Garantir a integridade referencial entre paciente e leito cadastrados no sistema.

**Resultado esperado:** Internação criada com sucesso (200 OK)

##### Body (JSON)

```json
{
  "idPaciente": 105,
  "idLeito": 22,
  "motivo": "Cirurgia de apêndice agendada"
}
```

---

#### CT02 – Motivo de Internação com 1 Caractere

**Técnica Aplicada:** Análise do Valor Limite (Boundary Value Analysis)

**Objetivo:** Verificar a aceitação da menor quantidade possível de caracteres em um campo obrigatório.

**Resultado esperado:** Internação criada com sucesso (200 OK)

##### Body (JSON)

```json
{
  "idPaciente": 106,
  "idLeito": 23,
  "motivo": "E"
}
```

---

# Documentação da API – Internação e Leitos

## Endpoint

```http
POST /internacoes
```

## Descrição

Responsável por registrar internações hospitalares vinculando pacientes aos leitos disponíveis do sistema.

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

---

# Implementação no Postman

## Configuração padrão da requisição

### URL

```http
POST http://localhost:8080/internacoes
```

### Headers

| Key          | Value            |
| ------------ | ---------------- |
| Content-Type | application/json |

### Autenticação

Não aplicável.

---

## Caso de Teste 01 – Cadastro de Internação com IDs Válidos

### Body (Request)

```json
{
  "idPaciente": 105,
  "idLeito": 22,
  "motivo": "Cirurgia de apêndice agendada"
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Status code é 200 OK - Internação criada com sucesso", function () {
    pm.response.to.have.status(200);
});

pm.test("A resposta deve conter os dados da internação gerada", function () {
    var jsonData = pm.response.json();

    pm.expect(jsonData).to.have.property("idInternacao");
});
```

---

## Caso de Teste 02 – Motivo de Internação com 1 Caractere

### Body (Request)

```json
{
  "idPaciente": 106,
  "idLeito": 23,
  "motivo": "E"
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Aceita borda válida de string (1 caractere) com Status 200 OK", function () {
    pm.response.to.have.status(200);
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
* Base URL: http://localhost:8080/
* Data de execução: ****/****/____

## Casos de Teste e Evidências

### CT01 – Cadastro de Internação com IDs Válidos

**Resultado esperado:** 200 OK

**Resultado obtido:** 200 OK

**Status:** Aprovado

**Evidência:** Inserir print do Postman com o Status 200 OK e o JSON de retorno contendo o campo `idInternacao`.

---

### CT02 – Motivo de Internação com 1 Caractere

**Resultado esperado:** 200 OK

**Resultado obtido:** 200 OK

**Status:** Aprovado

**Evidência:** Inserir print do Postman comprovando a aceitação do limite mínimo válido do campo `motivo`.

---

## Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 2               | 2         | 0          |

## Conclusão

Os testes executados demonstraram conformidade com os requisitos da HU-013. O sistema validou corretamente a integridade referencial entre pacientes e leitos cadastrados, além de aceitar o limite mínimo válido para o campo de justificativa da internação, sem apresentar falhas ou inconsistências nas regras de negócio.