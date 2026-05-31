Ricardo: 02 testes

# Relatório de Testes de Software - AppCuidar+

**Responsável:** Ricardo
**Módulo:** Avaliação de Atendimento (História de Usuário: HU-014 - Persona Dona Marta)  
**Foco:** Exceções de Estrutura de Dados e Limite Mínimo de Avaliação  

## Parte 1: Testes de API (Postman)

### Teste de API 1: Avaliação com Falha de Estrutura (Ausência de idInternacao)
* **Técnica Aplicada:** Particionamento de Equivalência (Classe Inválida).
* **Modelagem Detalhada e Critérios:**
    * **Objetivo do Critério:** Validar se a API protege sua integridade ao receber payloads incompletos. Avaliações sem uma internação de origem violam a rastreabilidade do atendimento.
    * **Mapeamento das Classes:**
        * *Classe Válida:* Payload contendo `idInternacao`, `nota` e `comentario`.
        * *Classe Inválida (Alvo deste teste):* Payload ausente de campos obrigatórios.
    * **Valores Escolhidos e Justificativa:** Removemos a chave `idInternacao` do JSON. O sistema deve rejeitar a avaliação, pois ela não possui referência de qual paciente ou atendimento está sendo avaliado (Critério de Aceite da HU-014).

**Implementação (Postman):**
* **Endpoint:** `POST /api/avaliacoes`[cite: 3]
* **Body (JSON):**
```json
{
  "nota": 4,
  "comentario": "Atendimento satisfatório"
}

Validação (Aba Tests):

pm.test("Rejeita avaliação sem idInternacao com Status 400", function () {
    pm.response.to.have.status(400);
});
-> (Anexar print do Postman mostrando o status 400 por erro de contrato)

Teste de API 2: Avaliação com Nota Mínima (Limite Inferior)
Técnica Aplicada: Análise do Valor Limite (Boundary Value Analysis).

Modelagem Detalhada e Critérios:

Objetivo do Critério: Validar a fronteira inferior da escala numérica (1 a 5).

Mapeamento das Bordas (Foco no campo nota[cite: 3]):

Limite Inferior Válido (Alvo deste teste): 1.

Limite Inferior Inválido (Testado pelo Integrante 06): 0.

Valores Escolhidos e Justificativa: Enviamos a nota 1. O sistema deve processar o registro com sucesso, validando que o piso da escala de qualidade foi respeitado.

Implementação (Postman):

Endpoint: POST /api/avaliacoes

[cite: 3]

Body (JSON):

{
  "idInternacao": 50,
  "nota": 1,
  "comentario": "Atendimento deixou a desejar"
}

Validação (Aba Tests):

pm.test("Status 200 OK para nota mínima válida (1)", function () {
    pm.response.to.have.status(200);
});
-> (Anexar print do Postman com status 200)
