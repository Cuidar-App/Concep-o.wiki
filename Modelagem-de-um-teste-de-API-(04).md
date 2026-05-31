Rômulo: 02 testes

# Relatório de Testes de Software - AppCuidar+

**Responsável:** Rômulo 
**Módulo:** Internação e Leitos (História de Usuário: HU-013 - Persona Roberto)  
**Foco:** Exceções de Integridade e Validações de Obrigatoriedade  

## Parte 1: Testes de API (Postman)

### Teste de API 1: Internação com Paciente Inexistente (Fantasma)
* **Técnica Aplicada:** Particionamento de Equivalência (Classe Inválida).
* **Modelagem Detalhada e Critérios:**
    * **Objetivo do Critério:** Validar a robustez da integridade referencial. O sistema não deve permitir a criação de uma internação vinculada a um registro que não existe na base, evitando a geração de dados órfãos ou inconsistentes (o que geraria problemas para a auditoria de Roberto).
    * **Mapeamento das Classes:**
        * *Classe Válida:* IDs reais.
        * *Classe Inválida (Alvo deste teste):* IDs com formato correto, mas inexistentes no banco (ex: `999999`).
    * **Valores Escolhidos e Justificativa:** Injetamos um `idPaciente` inexistente. Espera-se que a API trate a falha de chave estrangeira com um *Status 404* ou *400*, atendendo ao Critério de Aceite 2 da HU-013.

**Implementação (Postman):**
* **Endpoint:** `POST /internacoes`
* **Body (JSON):**
```json
{
  "idPaciente": 999999,
  "idLeito": 22,
  "motivo": "Emergência confirmada"
}

Validação (Aba Tests):

pm.test("Status code é 400 ou 404 - Registro inexistente bloqueado", function () {
    pm.expect(pm.response.code).to.be.oneOf([400, 404]);
});
-> (Anexar print do Postman mostrando o bloqueio com status de erro)

Teste de API 2: Internação com Motivo Vazio (Obrigatoriedade)
Técnica Aplicada: Análise do Valor Limite (Boundary Value Analysis).

Modelagem Detalhada e Critérios:

Objetivo do Critério: Validar a regra de preenchimento obrigatório para campos textuais. O limite inferior da regra é "ter algum texto".

Mapeamento das Bordas (Foco no campo motivo[cite: 3]):

Limite Inferior Válido: Tamanho 1 (testado pelo Integrante 03).

Limite Inferior Inválido (Alvo deste teste): Tamanho 0 (string vazia "").

Valores Escolhidos e Justificativa: Ao enviar uma string vazia, testamos se o backend possui a validação @NotBlank ou equivalente. Se passar, o sistema falha em não exigir a justificativa de ocupação do leito, violando o Critério de Aceite 4 da HU-013.

Implementação (Postman):

Endpoint: POST /internacoes

[cite: 3]

Body (JSON):

{
  "idPaciente": 105,
  "idLeito": 22,
  "motivo": ""
}

Validação (Aba Tests):

pm.test("Rejeita motivo vazio (limite de 0 caracteres) com Status 400", function () {
    pm.response.to.have.status(400);
});
-> (Anexar print do Postman comprovando a rejeição do campo vazio)