**Responsável:** Wemerson

Testes de Interface de Usuário (UI) com Robot Framework
Teste Automatizado 1: Seleção de Nota Máxima na Interface
Técnica Aplicada: Análise de Valor Limite (Fronteira UI).

Modelagem Detalhada e Critérios:

Objetivo do Critério: Garantir que o componente de avaliação da Persona Dona Marta permita a seleção da nota máxima (5) sem erros visuais.

Código Fonte (Robot):

*** Settings ***
Library    SeleniumLibrary
Test Teardown    Close Browser

*** Test Cases ***
CT11 - Validar seleção de nota máxima (5) na interface
    Open Browser    http://localhost:3000/avaliar    chrome
    Maximize Browser Window
    
    # Seleção da nota máxima permitida
    Click Element    id=star-5
    Input Text       id=comentario    Excelente serviço!
    Click Button     id=btnEnviar
    
    # Verificação de sucesso
    Wait Until Page Contains    Obrigado pelo seu feedback!    5s
    Page Should Contain    Sua nota 5 foi registrada.
-> (Anexar print do resultado de sucesso)

Teste Automatizado 2: Verificação de Segurança (Integridade da Escala)
Técnica Aplicada: Análise de Valor Limite (Segurança de Front-end).

Modelagem Detalhada e Critérios:

Objetivo do Critério: Validar a segurança contra injeção de valores inválidos. O teste verifica que não existem elementos visuais (como uma 6ª estrela) que permitam a seleção de uma nota proibida.

Código Fonte (Robot):

*** Settings ***
Library    SeleniumLibrary
Test Teardown    Close Browser

*** Test Cases ***
CT12 - Validar integridade da escala (não permitir nota 6)
    Open Browser    http://localhost:3000/avaliar    chrome
    Maximize Browser Window
    
    # Conta quantos elementos de estrela existem
    ${count}=    Get Element Count    css=.star-icon
    
    # Deve haver exatamente 5 estrelas na interface
    Should Be Equal As Integers    ${count}    5
-> (Anexar print da execução confirmando a contagem de elementos)

Conclusão dos Testes - Integrante 06 (Módulo de Avaliação)

A execução dos testes conduzidos pelo Integrante 06 completou a validação do módulo de avaliações, estabelecendo os limites de segurança da métrica de qualidade do hospital.