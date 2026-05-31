Guilherme: dois teste 

# Relatório de Testes de Software - AppCuidar+

**Responsável:** Guilherme  
**Módulo:** Triagem (História de Usuário: HU-012 - Persona Clara)  

## Parte 1: Testes de API (Postman)

### Teste de API 1: Triagem de Paciente Padrão
* **Técnica Aplicada:** Particionamento de Equivalência.
* **Modelagem Detalhada e Critérios:**
    * **Objetivo do Critério:** Reduzir o número infinito de possibilidades de testes dividindo os dados de entrada em "classes" que o sistema trata da mesma forma. Se um dado da classe válida passar, presume-se que todos os outros válidos passarão.
    * **Mapeamento das Classes:**
        * *Classe Válida (Alvo deste teste):* `idade` entre 0 e 120 (inteiro), `nivelUrgencia` pertencente ao Enum do sistema (ex: AMARELO, VERMELHO, VERDE), strings preenchidas corretamente.
        * *Classes Inválidas (Não testadas aqui):* Idades negativas, textos em campos numéricos, campos nulos.
    * **Valores Escolhidos e Justificativa:** Selecionamos os valores `idade: 45` e `nivelUrgencia: "AMARELO"` como representantes perfeitos da classe válida. Eles simulam um paciente adulto comum, sem tocar em nenhuma borda do sistema, garantindo o teste puro do "caminho feliz" (Critério de Aceite 1 da HU-012).

**Implementação (Postman):**
* **Endpoint:** `POST /api/triagem`
* **Body (JSON):**
```json
{
  "pacienteNome": "Carlos Silva",
  "cpf": "12345678900",
  "idade": 45,
  "pressaoArterial": "12/8",
  "temperatura": 37.2,
  "sintomas": "Dores abdominais",
  "nivelUrgencia": "AMARELO"
}

* **Validação (Aba Tests):

pm.test("Status code é 200 OK - Partição Válida Aceita", function () {
    pm.response.to.have.status(200);
}); -> (Anexar print do Postman com o Status 200 OK) <- 

Teste de API 2: Triagem de Recém-nascido
Técnica Aplicada: Análise do Valor Limite (Boundary Value Analysis).

Modelagem Detalhada e Critérios:

Objetivo do Critério: Falhas lógicas frequentemente ocorrem nas fronteiras das regras de negócio. Esta técnica foca exatamente nas extremidades das partições de equivalência.

Mapeamento das Bordas (Foco no campo idade):

Regra de Negócio: A idade mínima de um ser humano vivo é 0 anos (recém-nascido).

Limite Inferior Válido (Alvo deste teste): 0.

Limite Inferior Inválido: -1.

Valores Escolhidos e Justificativa: Injetamos estritamente o valor 0 no campo idade. Isso garante que a API não possui regras de validação incorretas como @Min(1). Atende ao Critério de Aceite 3 da HU-012.

Implementação (Postman):

Endpoint: POST /api/triagem

Body (JSON):

{
  "pacienteNome": "Bebê Souza",
  "cpf": "00000000000",
  "idade": 0,
  "pressaoArterial": "N/A",
  "temperatura": 36.5,
  "sintomas": "Choro contínuo",
  "nivelUrgencia": "VERDE"
}

* **Validação (Aba Tests):

pm.test("Processa limite inferior válido (Idade 0) sem gerar exceção de validação", function () {
    pm.response.to.have.status(200);
}); -> (Anexar print do Postman evidenciando sucesso) <- 
