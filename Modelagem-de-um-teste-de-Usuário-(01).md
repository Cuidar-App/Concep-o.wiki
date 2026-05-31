## Responsável: Guilherme

**Testes de Interface de Usuário (UI) com Robot Framework**

**Teste Automatizado 1:** Cadastro Front-end Válido
**Técnica Aplicada:** Particionamento de Equivalência (Fluxo de UI).

**Modelagem Detalhada e Critérios:**

**Objetivo do Critério:** Validar se a interface gráfica consegue coletar os dados de uma partição válida, formatá-los corretamente e exibir o feedback visual adequado após a resposta do backend.

**Critérios de Interação:** O teste simula a Persona Clara inserindo dados da classe válida. A asserção principal é garantir que o DOM (Document Object Model) seja atualizado com a mensagem de sucesso.

### Código Fonte (Robot):

***Settings***
Library    SeleniumLibrary
Test Teardown    Close Browser

***Test Cases***
CT01 - Validar Particao de Equivalencia Positiva na Interface
    Open Browser    http://localhost:3000/triagem    chrome
    Maximize Browser Window
    Wait Until Element Is Visible    id=pacienteNome    5s
    
    # Preenchimento com classe válida representativa
    Input Text    id=pacienteNome       Carlos Silva
    Input Text    id=idade              45
    Input Text    id=temperatura        37.2
    Input Text    id=sintomas           Dores abdominais
    Select From List By Label    id=nivelUrgencia    AMARELO
    
    Click Button    id=btnSalvarTriagem
    
    # Critério de aceite visual
    Wait Until Page Contains    Triagem registrada com sucesso    5s
    Page Should Contain    Triagem registrada com sucesso
->(Anexar print do report.html ou log.html do Robot)


Teste Automatizado 2: Aceitação de Input Limite no Front-end
Técnica Aplicada: Análise de Valor Limite (Fronteira UI / HTML5).

### Modelagem Detalhada e Critérios:

Objetivo do Critério: O frontend possui suas próprias regras de validação nativas. O objetivo é garantir que a interface gráfica respeite o limite inferior válido estipulado pelo negócio (0) e não bloqueie o fluxo do usuário antes mesmo de chegar na API.

Código Fonte (Robot):

***Settings***
Library    SeleniumLibrary
Test Teardown    Close Browser

***Test Cases***
CT02 - Validar Limite Inferior Válido no Input do HTML
    Open Browser    http://localhost:3000/triagem    chrome
    Maximize Browser Window
    Wait Until Element Is Visible    id=idade    5s
    
    Input Text    id=pacienteNome       Bebê Souza
    # Teste de Borda Inferior
    Input Text    id=idade              0
    Input Text    id=temperatura        36.5
    Input Text    id=sintomas           Choro contínuo
    Select From List By Label    id=nivelUrgencia    VERDE
    
    Click Button    id=btnSalvarTriagem
    
    # O navegador não pode bloquear o envio
    Page Should Not Contain    A idade deve ser maior que zero
    Wait Until Page Contains    Triagem registrada com sucesso    5s
-> (Anexar print do log final do Robot Framework)

### Conclusão dos Testes - Integrante 01 (Módulo de Triagem)

A execução da bateria de testes focada no Módulo de Triagem (HU-012) atestou a robustez e a confiabilidade do sistema **AppCuidar+** no registro inicial de pacientes. Através da aplicação rigorosa das técnicas de **Particionamento de Equivalência** e **Análise de Valor Limite**, foi possível validar tanto o comportamento do servidor (via *Postman*) quanto a experiência do usuário final (via *Robot Framework*).

#### Resultados Alcançados:

* **Confiabilidade da API:** O backend demonstrou estar preparado para processar a "classe válida" de dados perfeitamente, retornando o `Status 200 OK` dentro do tempo de resposta aceitável. Mais importante ainda, a API passou com sucesso no teste de limite crítico (`idade = 0`), provando que a lógica de negócio foi bem implementada e não rejeitará o atendimento de recém-nascidos por falhas de validação restritiva (ex: `@Min`).
* **Integração e Interface (UI):** A automação via Robot Framework confirmou que o front-end está se comunicando corretamente com os endpoints documentados no *Swagger*. A interface provou ser fluida, permitindo o preenchimento dos dados do limite inferior sem que o navegador travasse a requisição precocemente com validações HTML5 incorretas.


 