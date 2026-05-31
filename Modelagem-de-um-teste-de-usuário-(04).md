**Responsável:** Rômulo

Testes de Interface de Usuário (UI) com Robot Framework

Teste Automatizado 1: Validação de ID Inexistente (Front-end)
Técnica Aplicada: Particionamento de Equivalência (Exceção UI).

Modelagem Detalhada e Critérios:

Objetivo do Critério: Verificar se o front-end fornece feedback visual caso o sistema tente processar um dado inválido de registro.

Código Fonte (Robot):

*** Settings ***
Library    SeleniumLibrary
Test Teardown    Close Browser

*** Test Cases ***
CT07 - Validar feedback de ID Inexistente no Front-end
    Open Browser    http://localhost:3000/internacoes/nova    chrome
    Maximize Browser Window
    
    # Tentativa de simular seleção de registro não existente
    Input Text    id=motivoInternacao    Motivo qualquer
    Click Button  id=btnSalvarInternacao
    
    # Validar se o front-end trata a resposta negativa da API
    Wait Until Page Contains    Paciente não encontrado    5s
    Page Should Contain    O registro selecionado não existe

Teste Automatizado 2: Validação de Obrigatoriedade (Motivo)
Técnica Aplicada: Análise de Valor Limite (Fronteira UI).

Modelagem Detalhada e Critérios:

Objetivo do Critério: Garantir que o formulário impeça o envio de internação caso o campo motivo esteja em branco, forçando o atendente (Roberto) a fornecer a justificativa exigida.

Código Fonte (Robot):

*** Settings ***
Library    SeleniumLibrary
Test Teardown    Close Browser

*** Test Cases ***
CT08 - Validar Validação de Campo Obrigatório vazio
    Open Browser    http://localhost:3000/internacoes/nova    chrome
    Maximize Browser Window
    
    # Deixar o motivo vazio deliberadamente
    Clear Element Text    id=motivoInternacao
    
    Click Button    id=btnSalvarInternacao
    
    # O front-end deve impedir a navegação de sucesso
    Page Should Not Contain    Internação registrada com sucesso
    Element Should Be Visible    id=errorMotivoVazio
    Element Text Should Be       id=errorMotivoVazio    Por favor, informe o motivo da internação

Conclusão dos Testes - Integrante 04 (Módulo de Internação)

A execução dos testes conduzidos pelo Integrante 04 foi fundamental para validar os mecanismos de defesa do módulo de internações. O foco em cenários de exceção demonstrou que o sistema é capaz de filtrar entradas incorretas e manter a integridade dos dados, mesmo sob tentativas de alocações mal formadas ou incompletas.