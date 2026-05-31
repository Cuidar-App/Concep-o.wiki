Patrícia: 02 testes

# 🧪 Relatório de Testes de Software - AppCuidar+

**Responsável:** Integrante 03  
**Módulo:** Internação e Leitos (História de Usuário: HU-013 - Persona Roberto)  
**Foco:** Caminho Feliz (Integridade Referencial) e Limites Mínimos de Texto  
**Data:** 31/05/2026  

---

## ⚙️ Parte 1: Testes de API (Postman)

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

