Wemerson: 02 testes

# Relatório de Testes de Software - AppCuidar+

**Responsável:** Wemerson

**Módulo:** Avaliação de Atendimento (História de Usuário: HU-014 - Persona Dona Marta)  

**Foco:** Limite Superior (Teto) e Proteção de Dados fora de Escala  

## Parte 1: Testes de API (Postman)

### Teste de API 1: Avaliação com Nota Máxima Válida (Teto)
* **Técnica Aplicada:** Análise do Valor Limite (Boundary Value Analysis).
* **Modelagem Detalhada e Critérios:**
    * **Objetivo do Critério:** Validar a fronteira superior da escala de pontuação (1 a 5).
    * **Mapeamento das Bordas (Foco no campo `nota`):**
        * *Limite Superior Válido (Alvo deste teste):* `5`.
        * *Limite Superior Inválido (Testado neste relatório):* `6`.
    * **Valores Escolhidos e Justificativa:** Enviamos a nota `5`. O sistema deve processar o registro com sucesso, validando que o teto da escala de qualidade foi atingido e aceito pelo backend, garantindo o Critério de Aceite 2 da HU-014.

**Implementação (Postman):**
* **Endpoint:** `POST /api/avaliacoes`[cite: 3]
* **Body (JSON):**
```json
{
  "idInternacao": 55,
  "nota": 5,
  "comentario": "Excelente atendimento"
}

Validação (Aba Tests):

pm.test("Status 200 OK para nota máxima válida (5)", function () {
    pm.response.to.have.status(200);
});
-> (Anexar print do Postman com status 200)

Teste de API 2: Avaliação Fora do Limite Superior (Nota 6)
Técnica Aplicada: Análise do Valor Limite (Boundary Value Analysis).

Modelagem Detalhada e Critérios:

Objetivo do Critério: Validar se o sistema bloqueia valores que extrapolam a métrica de negócio.

Mapeamento das Bordas:

Limite Superior Inválido (Alvo deste teste): 6.

Valores Escolhidos e Justificativa: Injetamos a nota 6. O sistema deve rejeitar a operação (Status 400), pois notas acima de 5 distorcem as métricas de performance do hospital. Isso cumpre o Critério de Aceite 4 da HU-014.

Implementação (Postman):

Endpoint: POST /api/avaliacoes

[cite: 3]

Body (JSON):

{
  "idInternacao": 55,
  "nota": 6,
  "comentario": "Nota além do permitido"
}

Validação (Aba Tests):

pm.test("Rejeita nota fora do limite superior (6) com Status 400", function () {
    pm.response.to.have.status(400);
}); -> (Anexar print do Postman com status 400 por violação de regra)