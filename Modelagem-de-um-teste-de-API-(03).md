Patrícia: 02 testes

# Relatório de Testes de Software - AppCuidar+

**Responsável:** Patrícia
**Módulo:** Internação e Leitos (História de Usuário: HU-013 - Persona Roberto)  
**Foco:** Caminho Feliz (Integridade Referencial) e Limites Mínimos de Texto  

## Parte 1: Testes de API (Postman)

### Teste de API 1: Cadastro de Internação com IDs Válidos
* **Técnica Aplicada:** Particionamento de Equivalência.
* **Modelagem Detalhada e Critérios:**
    * **Objetivo do Critério:** Garantir a integridade referencial do banco de dados. O sistema deve pertencer à "classe válida" de operações apenas se os IDs fornecidos para paciente e leito realmente existirem previamente cadastrados.
    * **Mapeamento das Classes:**
        * *Classe Válida (Alvo deste teste):* `idPaciente` e `idLeito` correspondem a chaves primárias existentes; `motivo` é uma string válida.
        * *Classe Inválida (Testada por outro colega):* IDs inexistentes (fantasmas).
    * **Valores Escolhidos e Justificativa:** Simulamos uma requisição onde o paciente e o leito existem no sistema. Isso valida o "caminho feliz" estipulado no Critério de Aceite 1 da HU-013, assegurando que o relacionamento entre as entidades funciona e retorna sucesso.

**Implementação (Postman):**
* **Endpoint:** `POST /internacoes`
* **Body (JSON):**
```json
{
  "idPaciente": 105,
  "idLeito": 22,
  "motivo": "Cirurgia de apêndice agendada"
}

Validação (Aba Tests):

pm.test("Status code é 200 OK - Internação criada com sucesso", function () {
    pm.response.to.have.status(200);
});

pm.test("A resposta deve conter os dados da internação gerada", function () {
    var jsonData = pm.response.json();

    pm.expect(jsonData).to.have.property("idInternacao");
}); -> (Anexar print do Postman com o Status 200 OK e o JSON de retorno)

Teste de API 2: Motivo de Internação com 1 CaractereTécnica Aplicada: Análise do Valor Limite (Boundary Value Analysis).Modelagem Detalhada e Critérios:Objetivo do Critério: Testar a fronteira inferior de um campo de texto obrigatório. Como o sistema exige justificativa para a auditoria, o campo não pode ser vazio, mas qual o limite mínimo aceitável?Mapeamento das Bordas (Foco no campo motivo):  Limite Inferior Válido (Alvo deste teste): String com tamanho 1 (ex: "A").Limite Inferior Inválido: String com tamanho 0 (vazia "").Valores Escolhidos e Justificativa: Enviamos o texto "E" (simulando "Emergência" abreviado). O sistema deve ser capaz de registrar a internação sem disparar erros de "texto muito curto", garantindo o cumprimento do Critério de Aceite 3 da HU-013.
Implementação (Postman):

Endpoint: POST /internacoes

[cite: 3]

Body (JSON):

{
  "idPaciente": 106,
  "idLeito": 23,
  "motivo": "E"
}

Validação (Aba Tests):

pm.test("Aceita borda válida de string (1 caractere) com Status 200 OK", function () {
    pm.response.to.have.status(200);
});
-> (Anexar print do Postman comprovando a aceitação do limite)