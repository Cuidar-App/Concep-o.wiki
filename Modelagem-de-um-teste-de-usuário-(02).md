Michelle 

**Responsável:** Michelle 

Teste Automatizado 1: Bloqueio de Caracteres no Front-end
Técnica Aplicada: Particionamento de Equivalência (Prevenção de Erros na UI).

Modelagem Detalhada e Critérios:

Objetivo do Critério: A melhor experiência para o usuário (Persona Clara) é ser impedido de cometer erros de digitação antes mesmo da requisição ir para a API. O teste valida se o front-end (HTML/JS) barra a entrada de letras no input numérico.

Código Fonte (Robot):

***Settings***
Library    SeleniumLibrary
Test Teardown    Close Browser

***Test Cases***
CT03 - Validar Bloqueio de Tipagem Invalida no Front-end
    Open Browser    http://localhost:3000/triagem    chrome
    Maximize Browser Window
    Wait Until Element Is Visible    id=idade    5s
    
    # Tentativa de injetar classe inválida (Letras em campo numérico)
    Input Text    id=idade    ABC
    
    # Ação de submissão
    Click Button    id=btnSalvarTriagem
    
    # O sistema não deve processar e deve exibir alerta visual de validação
    Wait Until Page Contains Element    css=.error-msg-idade    5s
    Element Text Should Be    css=.error-msg-idade    Apenas números são permitidos

-> (Anexar print do report.html ou log.html do Robot)

Teste Automatizado 2: Bloqueio de Idade Negativa no Front-end
Técnica Aplicada: Análise de Valor Limite (Fronteira UI / HTML5).

Modelagem Detalhada e Critérios:

Objetivo do Critério: Garantir que atributos nativos do front-end (como type="number" e min="0") estão ativados para impedir o envio de valores pertencentes ao limite inferior inválido (-1).

Código Fonte (Robot):

***Settings***
Library    SeleniumLibrary
Test Teardown    Close Browser

*** Test Cases ***
CT04 - Validar Limite Inferior Invalido (HTML5)
    Open Browser    http://localhost:3000/triagem    chrome
    Maximize Browser Window
    Wait Until Element Is Visible    id=idade    5s
    
    # Teste de Borda Inferior Inválida
    Input Text    id=pacienteNome    João Fictício
    Input Text    id=idade           -1
    Select From List By Label    id=nivelUrgencia    VERMELHO
    
    Click Button    id=btnSalvarTriagem
    
    # O navegador deve bloquear o formulário e avisar sobre o valor mínimo
    Page Should Not Contain    Triagem registrada com sucesso
    Page Should Contain    A idade não pode ser negativa

-> (Anexar print do log final do Robot Framework)

**Conclusão dos Testes - (Módulo de Triagem)**
A execução dos testes negativos no Módulo de Triagem atestou a resiliência e a segurança de validação do sistema AppCuidar+. Focando nas exceções (entradas fora do padrão e limites não suportados), foi possível mapear a reação do sistema diante de falhas humanas na inserção de dados.