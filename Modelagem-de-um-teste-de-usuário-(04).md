# Módulo de Internação – Testes de Interface de Usuário (UI)

**Responsável:** Rômulo

## Teste Automatizado 1: Validação de ID Inexistente (Front-end)

### Técnica Aplicada

**Particionamento de Equivalência (Exceção UI)**

### Modelagem Detalhada e Critérios

#### Objetivo

Verificar se o front-end fornece feedback visual quando o sistema tenta processar um registro inválido ou inexistente.

#### Código Fonte (Robot Framework)

```robot
*** Settings ***
Library    SeleniumLibrary
Test Teardown    Close Browser

*** Test Cases ***
CT07 - Validar feedback de ID Inexistente no Front-end
    Open Browser    http://localhost:8080/internacoes/nova    chrome
    Maximize Browser Window

    # Tentativa de simular seleção de registro não existente
    Input Text    id=motivoInternacao    Motivo qualquer
    Click Button  id=btnSalvarInternacao

    # Validar se o front-end trata a resposta negativa da API
    Wait Until Page Contains    Paciente não encontrado    5s
    Page Should Contain    O registro selecionado não existe
```

### Resultado Esperado

* O sistema deve exibir a mensagem **"Paciente não encontrado"**.
* O sistema deve informar ao usuário que **o registro selecionado não existe**.
* A operação não deve ser concluída com sucesso.

---

## Teste Automatizado 2: Validação de Obrigatoriedade do Campo Motivo

### Técnica Aplicada

**Análise de Valor Limite (Fronteira UI)**

### Modelagem Detalhada e Critérios

#### Objetivo

Garantir que o formulário impeça o envio de uma internação quando o campo **Motivo da Internação** estiver vazio, obrigando o atendente a informar uma justificativa válida.

#### Código Fonte (Robot Framework)

```robot
*** Settings ***
Library    SeleniumLibrary
Test Teardown    Close Browser

*** Test Cases ***
CT08 - Validar Validação de Campo Obrigatório vazio
    Open Browser    http://localhost:8080/internacoes/nova    chrome
    Maximize Browser Window

    # Deixar o motivo vazio deliberadamente
    Clear Element Text    id=motivoInternacao

    Click Button    id=btnSalvarInternacao

    # O front-end deve impedir a navegação de sucesso
    Page Should Not Contain    Internação registrada com sucesso
    Element Should Be Visible    id=errorMotivoVazio
    Element Text Should Be       id=errorMotivoVazio    Por favor, informe o motivo da internação
```

### Resultado Esperado

* O sistema não deve permitir o envio do formulário.
* A mensagem de sucesso **"Internação registrada com sucesso"** não deve ser exibida.
* O campo deve apresentar a mensagem de validação:

  > Por favor, informe o motivo da internação.
* O elemento de erro deve estar visível para o usuário.

---

# Conclusão dos Testes

Os testes executados no módulo de internação tiveram como objetivo validar os mecanismos de tratamento de exceções e as regras de validação da interface de usuário.

Os cenários avaliados demonstraram que o sistema é capaz de:

* Identificar e tratar referências a registros inexistentes;
* Exibir mensagens de erro adequadas ao usuário;
* Impedir o envio de formulários com informações obrigatórias ausentes;
* Preservar a integridade dos dados por meio de validações no front-end.

Dessa forma, os resultados obtidos evidenciam que o módulo apresenta comportamento consistente diante de entradas inválidas ou incompletas, contribuindo para a confiabilidade e qualidade do processo de internação.
