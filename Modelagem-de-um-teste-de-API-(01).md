# Relatório de Testes de Software - AppCuidar+

**Responsável:** Guilherme  
**Módulo:** Triagem (História de Usuário: HU-012 - Persona Clara)  

---

## 1. Modelagem de Teste de API

### Endpoint
`POST /api/triagem`

### Tabelas de Partições de Equivalência e Valores Limite

#### Campo: `idade` (Regra de negócio: entre 0 e 120 anos)
| Índice | Partição / Fronteira | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P1** | Classe Inválida | Idades negativas (< 0) ou textos | Erro de validação / Bad Request |
| **P2** | Limite Inferior Válido (AVL) | Idade exatamente igual a 0 (Recém-nascido) | Processado com sucesso (200 OK) |
| **P3** | Classe Válida (Padrão) | Idades representativas normais (1 a 120) | Processado com sucesso (200 OK) |
| **P4** | Classe Inválida | Idades acima do limite (> 120) | Erro de validação / Bad Request |

#### Campo: `nivelUrgencia`
| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P5** | Classe Válida | Valores pertencentes ao Enum (AMARELO, VERMELHO, VERDE) | Processado com sucesso (200 OK) |
| **P6** | Classe Inválida | Textos fora do Enum ou campos nulos | Erro de validação / Bad Request |

---

## 2. Documentação do Endpoint

### Descrição
Responsável por realizar a triagem inicial de pacientes com base em seus sintomas e nível de urgência (Critérios de Aceite 1 e 3 da HU-012).

### Requisição
* **Headers:**
  * `Content-Type: application/json`
* **Body (JSON):**
json
{
  "pacienteNome": "string",
  "cpf": "string",
  "idade": "integer",
  "pressaoArterial": "string",
  "temperatura": "float",
  "sintomas": "string",
  "nivelUrgencia": "string"
}

3. Implementação e Execução de Testes (Postman)
Base URL: http://localhost:8080

Teste de API 1: Triagem de Paciente Padrão
Técnica Aplicada: Particionamento de Equivalência (Partições P3 e P5)

Objetivo: Reduzir o número infinito de possibilidades de testes dividindo os dados de entrada em "classes" tratando o "caminho feliz" (Critério de Aceite 1 da HU-012).

Justificativa dos Valores: Selecionamos os valores idade: 45 e nivelUrgencia: "AMARELO" como representantes perfeitos da classe válida, simulando um paciente adulto comum sem tocar em bordas do sistema.

### Requisição (Request Body)

{
  "pacienteNome": "Carlos Silva",
  "cpf": "12345678900",
  "idade": 45,
  "pressaoArterial": "12/8",
  "temperatura": 37.2,
  "sintomas": "Dores abdominais",
  "nivelUrgencia": "AMARELO"
}

### Validação (Aba Tests)

pm.test("Status code é 200 OK - Partição Válida Aceita", function () {
    pm.response.to.have.status(200);
});

Evidência de Sucesso:
[Insira aqui o print do Postman demonstrando o Status 200 OK]

### Teste de API 2: Triagem de Recém-nascido
### Técnica Aplicada: Análise do Valor Limite (Boundary Value Analysis - Fronteira P2)

Objetivo: Avaliar as extremidades das partições de equivalência, onde falhas lógicas frequentemente ocorrem.

Justificativa dos Valores: Injetamos estritamente o valor 0 no campo idade (idade mínima biológica), garantindo que a API atenda ao Critério de Aceite 3 da HU-012 e não possua restrições incorretas como @Min(1).

Requisição (Request Body)

{
  "pacienteNome": "Bebê Souza",
  "cpf": "00000000000",
  "idade": 0,
  "pressaoArterial": "N/A",
  "temperatura": 36.5,
  "sintomas": "Choro contínuo",
  "nivelUrgencia": "VERDE"
}

Validação (Aba Tests)

pm.test("Processa limite inferior válido (Idade 0) sem gerar exceção de validação", function () {
    pm.response.to.have.status(200);
});

Evidência de Sucesso:
[Insira aqui o print do Postman evidenciando o sucesso do caso limite]

<html>
<body>
<!--StartFragment--><html><head></head><body><h2 data-path-to-node="21" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">4. Resumo dos Resultados</h2>
Total de Testes | Aprovados | Reprovados
-- | -- | --
2 | 2 | 0

<h3 data-path-to-node="23" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Conclusão</h3><p data-path-to-node="24" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Os testes executados para as partições válidas e análise de valor limite do módulo de Triagem apresentaram total conformidade com o comportamento esperado do endpoint, sem apresentar exceções de validação ou divergências nas fronteiras lógicas.</p></body></html><!--EndFragment-->
</body>
</html>