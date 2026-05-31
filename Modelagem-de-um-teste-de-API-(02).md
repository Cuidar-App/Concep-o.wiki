Michelle: 2 testes

# Relatório de Testes de Software - AppCuidar+

**Responsável:** Michelle  
**Módulo:** Triagem (História de Usuário: HU-012 - Persona Clara)  
**Foco:** Exceções de Tipagem e Limites Inferiores Inválidos  

##  Parte 1: Testes de API (Postman)

### Teste de API 1: Triagem com Tipo de Dado Inválido
* **Técnica Aplicada:** Particionamento de Equivalência.
* **Modelagem Detalhada e Critérios:**
    * **Objetivo do Critério:** Validar como a API reage ao receber um dado que pertence a uma "classe inválida" estrutural. A garantia de tipagem protege o banco de dados contra corrupção e erros de conversão não tratados (`NumberFormatException`).
    * **Mapeamento das Classes:**
        * *Classe Válida:* Números inteiros.
        * *Classe Inválida (Alvo deste teste):* Strings ou caracteres não numéricos enviados em campos fortemente tipados como `idade`.
    * **Valores Escolhidos e Justificativa:** Injetamos a string `"trinta"` no campo `idade`. Espera-se que a API bloqueie o processamento e retorne um erro explícito de validação (Status 400), em conformidade com o Critério de Aceite 2 da HU-012.

**Implementação (Postman):**
* **Endpoint:** `POST /api/triagem`
* **Body (JSON):**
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

Validação (Aba Tests):

pm.test("Status code é 400 Bad Request - Partição Inválida de Tipo Rejeitada", function () {
    pm.response.to.have.status(400);
});
pm.test("Tempo de resposta menor que 500ms para erros de validação", function () {
    pm.expect(pm.response.responseTime).to.be.below(500);
}); -> (Anexar print do Postman evidenciando o Erro 400)

Teste de API 2: Triagem com Idade Fora do Limite (Negativa)
Técnica Aplicada: Análise do Valor Limite (Boundary Value Analysis).

Modelagem Detalhada e Critérios:

Objetivo do Critério: Testar a robustez da regra de negócio que impede idades impossíveis. Testar a borda imediatamente anterior à partição válida.

Mapeamento das Bordas (Foco no campo idade[cite: 3]):

Limite Inferior Válido: 0.

Limite Inferior Inválido (Alvo deste teste): -1.

Valores Escolhidos e Justificativa: O valor -1 é a fronteira exata onde o sistema deve começar a rejeitar os dados. Se a API aceitar -1, significa que faltam anotações de validação (@PositiveOrZero) no backend. O sistema deve barrar a operação, atendendo ao Critério de Aceite 4 da HU-012.

Implementação (Postman):

Endpoint: POST /api/triagem

[cite: 3]

Body (JSON):

{
  "pacienteNome": "Marcos Antônio",
  "cpf": "99988877766",
  "idade": "- um",
  "pressaoArterial": "13/9",
  "temperatura": 36.8,
  "sintomas": "Tontura",
  "nivelUrgencia": "VERDE"
}

Validação (Aba Tests):

pm.test("Impede cadastro na borda inferior inválida (Idade -1) com Status 400", function () {
    pm.response.to.have.status(400);
}); -> (Anexar print do Postman mostrando o bloqueio com Status 400)