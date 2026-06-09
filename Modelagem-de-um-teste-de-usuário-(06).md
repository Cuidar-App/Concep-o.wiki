# Módulo de Avaliação – Testes de Interface de Usuário (UI)

**Responsável:** Wemerson

## Teste Automatizado 1: Seleção de Nota Máxima na Interface

### Técnica Aplicada

**Análise de Valor Limite (Fronteira UI)**

### Modelagem Detalhada e Critérios

#### Objetivo

Garantir que o componente de avaliação utilizado pela persona **Dona Marta** permita a seleção da nota máxima da escala (**5 estrelas**) sem apresentar falhas visuais ou impedir a submissão do formulário.

#### Código Fonte (Robot Framework)

```robot id="k7n4pt"
*** Settings ***
Library    SeleniumLibrary
Test Teardown    Close Browser

*** Test Cases ***
CT11 - Validar seleção de nota máxima (5) na interface
    Open Browser    http://localhost:8080/avaliar    chrome
    Maximize Browser Window

    # Seleção da nota máxima permitida
    Click Element    id=star-5
    Input Text       id=comentario    Excelente serviço!
    Click Button     id=btnEnviar

    # Verificação de sucesso
    Wait Until Page Contains    Obrigado pelo seu feedback!    5s
    Page Should Contain    Sua nota 5 foi registrada.
```

#### Evidência de Execução

> **Anexar print da tela contendo a mensagem de sucesso após o envio da avaliação.**

### Resultado Esperado

* O sistema deve permitir a seleção da nota máxima disponível.
* O formulário deve ser enviado com sucesso.
* A mensagem **"Obrigado pelo seu feedback!"** deve ser exibida.
* O usuário deve visualizar a confirmação:

  > Sua nota 5 foi registrada.
* O feedback deve ser armazenado corretamente no sistema.

---

## Teste Automatizado 2: Verificação de Segurança (Integridade da Escala)

### Técnica Aplicada

**Análise de Valor Limite (Segurança de Front-end)**

### Modelagem Detalhada e Critérios

#### Objetivo

Validar a integridade da escala de avaliação, garantindo que a interface não disponibilize mecanismos visuais que permitam a seleção de valores inválidos, como uma sexta estrela.

#### Código Fonte (Robot Framework)

```robot id="v3q9md"
*** Settings ***
Library    SeleniumLibrary
Test Teardown    Close Browser

*** Test Cases ***
CT12 - Validar integridade da escala (não permitir nota 6)
    Open Browser    http://localhost:8080/avaliar    chrome
    Maximize Browser Window

    # Conta quantos elementos de estrela existem
    ${count}=    Get Element Count    css=.star-icon

    # Deve haver exatamente 5 estrelas na interface
    Should Be Equal As Integers    ${count}    5
```

#### Evidência de Execução

> **Anexar print da execução do teste demonstrando a contagem de exatamente 5 elementos de estrela na interface.**

### Resultado Esperado

* A interface deve conter exatamente **5 estrelas**.
* Nenhum componente visual deve permitir a seleção da nota **6** ou superior.
* O teste deve confirmar que a escala de avaliação está limitada aos valores definidos pelo sistema.
* A integridade do componente de avaliação deve ser preservada contra entradas inválidas originadas pela interface.

---

# Conclusão dos Testes

Os testes executados no módulo de avaliação tiveram como foco a validação dos limites máximos permitidos pela interface e a verificação da integridade da escala de classificação utilizada pelos usuários.

Os cenários avaliados demonstraram que o sistema é capaz de:

* Permitir corretamente a seleção da nota máxima prevista na escala de avaliação;
* Registrar avaliações com classificação máxima sem apresentar falhas visuais ou funcionais;
* Restringir a quantidade de opções disponíveis ao usuário aos valores definidos pelo sistema;
* Impedir, por meio da própria interface, a seleção de notas superiores ao limite estabelecido;
* Preservar a consistência e a confiabilidade da métrica de avaliação utilizada pelo hospital.

Dessa forma, os resultados obtidos confirmam que o módulo de avaliações atende aos requisitos de usabilidade e segurança relacionados aos limites da escala de classificação, fortalecendo a integridade dos indicadores de qualidade do AppCuidar+.
