Patrícia 

Testes de Interface de Usuário (UI) com Robot Framework

Teste Automatizado 1: Relacionamento de Paciente e Leito na Interface
Técnica Aplicada: Particionamento de Equivalência (Fluxo de UI).

Modelagem Detalhada e Critérios:

Objetivo do Critério: Validar se a interface web permite ao Atendente de Internação (Persona Roberto) selecionar corretamente os IDs existentes através de elementos visuais (como dropdowns ou modais de busca) e submeter o formulário sem quebras.

Código Fonte (Robot):

***Settings***
Library    SeleniumLibrary
Test Teardown    Close Browser

*** Test Cases ***
CT05 - Validar Fluxo Positivo de Internacao no Front-end
    Open Browser    http://localhost:3000/internacoes/nova    chrome
    Maximize Browser Window
    Wait Until Element Is Visible    id=selectPaciente    5s
    
    # Seleção de dados válidos e existentes
    Select From List By Label    id=selectPaciente    Carlos Silva (ID: 105)
    Select From List By Label    id=selectLeito       Quarto 202 - Leito A (ID: 22)
    Input Text                   id=motivoInternacao  Cirurgia de apêndice agendada
    
    Click Button    id=btnSalvarInternacao
    
    # Asserção de sucesso na interface
    Wait Until Page Contains    Internação registrada com sucesso    5s
    Page Should Contain    Internação registrada com sucesso
-> (Anexar print do report.html ou log.html do Robot)

Teste Automatizado 2: Aceitação de Texto Curto no Front-end
Técnica Aplicada: Análise de Valor Limite (Fronteira UI / HTML5).

Modelagem Detalhada e Critérios:

Objetivo do Critério: Assegurar que os formulários do front-end não possuem validações excessivamente restritivas (como minlength="5" no HTML) que impediriam o usuário de salvar um motivo válido de 1 caractere, bloqueando o fluxo do trabalho.

Código Fonte (Robot):

***Settings***
Library    SeleniumLibrary
Test Teardown    Close Browser

***Test Cases***
CT06 - Validar Limite Inferior de Texto no Front-end
    Open Browser    http://localhost:3000/internacoes/nova    chrome
    Maximize Browser Window
    Wait Until Element Is Visible    id=motivoInternacao    5s
    
    Select From List By Index    id=selectPaciente    1
    Select From List By Index    id=selectLeito       1
    
    # Inserindo o limite mínimo de texto
    Input Text    id=motivoInternacao    E
    
    Click Button    id=btnSalvarInternacao
    
    # O navegador não deve travar exibindo "O texto deve ter pelo menos X caracteres"
    Page Should Not Contain Element    css=.error-minlength
    Wait Until Page Contains    Internação registrada com sucesso    5s
-> (Anexar print do log final do Robot Framework)

Conclusão dos Testes - Integrante 03 (Módulo de Internação)
A execução dos testes conduzidos pelo Integrante 03 focou na validação do "Caminho Feliz" e nos limites de aceitação do processo crítico de alocação de leitos (HU-013). Através das abordagens de Equivalência e Borda, cobrimos a espinha dorsal do módulo de internações.