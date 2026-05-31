**Responsável:** Ricardo

Testes de Interface de Usuário (UI) com Robot Framework

Teste Automatizado 1: Validação de Erro Estrutural no Front-end

Técnica Aplicada: Particionamento de Equivalência (Exceção UI).

Modelagem Detalhada e Critérios:

Objetivo do Critério: Garantir que o formulário da Persona Dona Marta não seja enviado se o sistema não puder vincular a avaliação a uma internação válida.

Código Fonte (Robot):

*** Settings ***
Library    SeleniumLibrary
Test Teardown    Close Browser

*** Test Cases ***
CT09 - Validar bloqueio de avaliação sem ID de internação
    Open Browser    http://localhost:3000/avaliar    chrome
    Maximize Browser Window
    
    # Simula entrada apenas da nota, sem contexto de internação
    Click Element    id=star-4
    Input Text       id=comentario    Atendimento bom
    Click Button     id=btnEnviar
    
    # O sistema deve impedir o envio
    Wait Until Page Contains    Erro de vinculação    5s
    Page Should Contain    Não foi possível identificar o atendimento

Teste Automatizado 2: Seleção de Nota Mínima na Interface
Técnica Aplicada: Análise de Valor Limite (Fronteira UI).

Modelagem Detalhada e Critérios:

Objetivo do Critério: Verificar a usabilidade do componente de rating na interface. A Persona Dona Marta deve conseguir selecionar com sucesso a nota mais baixa da escala sem encontrar falhas de bloqueio do formulário.

Código Fonte (Robot):

*** Settings ***
Library    SeleniumLibrary
Test Teardown    Close Browser

*** Test Cases ***
CT10 - Validar seleção de nota mínima (1) na interface
    Open Browser    http://localhost:3000/avaliar    chrome
    Maximize Browser Window
    
    # Seleção da nota mínima permitida
    Click Element    id=star-1
    Input Text       id=comentario    Serviço básico
    Click Button     id=btnEnviar
    
    # Verificação de sucesso
    Wait Until Page Contains    Obrigado pelo seu feedback!    5s
    Page Should Contain    Sua nota 1 foi registrada.

Conclusão dos Testes - Integrante 05 (Módulo de Avaliação)

A execução dos testes pelo Integrante 05 assegurou que o módulo de feedback do AppCuidar+ opere dentro dos critérios de integridade e usabilidade.
