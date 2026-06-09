# Módulo de Avaliação – Testes de Interface de Usuário (UI)

**Responsável:** Ricardo

## Teste Automatizado 1: Validação de Erro Estrutural no Front-end

### Técnica Aplicada

**Particionamento de Equivalência (Exceção UI)**

### Modelagem Detalhada e Critérios

#### Objetivo

Garantir que o formulário utilizado pela persona **Dona Marta** não seja enviado caso o sistema não consiga vincular a avaliação a uma internação válida.

#### Código Fonte (Robot Framework)

```robot
*** Settings ***
Library    SeleniumLibrary
Test Teardown    Close Browser

*** Test Cases ***
CT09 - Validar bloqueio de avaliação sem ID de internação
    Open Browser    http://localhost:8080/avaliar    chrome
    Maximize Browser Window

    # Simula entrada apenas da nota, sem contexto de internação
    Click Element    id=star-4
    Input Text       id=comentario    Atendimento bom
    Click Button     id=btnEnviar

    # O sistema deve impedir o envio
    Wait Until Page Contains    Erro de vinculação    5s
    Page Should Contain    Não foi possível identificar o atendimento
```

### Resultado Esperado

* O sistema deve impedir o envio da avaliação.
* A mensagem **"Erro de vinculação"** deve ser exibida.
* O usuário deve receber a informação:

  > Não foi possível identificar o atendimento.
* Nenhum registro de avaliação deve ser criado sem uma internação válida associada.

---

## Teste Automatizado 2: Seleção de Nota Mínima na Interface

### Técnica Aplicada

**Análise de Valor Limite (Fronteira UI)**

### Modelagem Detalhada e Critérios

#### Objetivo

Verificar a usabilidade do componente de avaliação (rating) na interface, assegurando que a persona **Dona Marta** consiga selecionar corretamente a menor nota da escala sem encontrar bloqueios indevidos no formulário.

#### Código Fonte (Robot Framework)

```robot
*** Settings ***
Library    SeleniumLibrary
Test Teardown    Close Browser

*** Test Cases ***
CT10 - Validar seleção de nota mínima (1) na interface
    Open Browser    http://localhost:8080/avaliar    chrome
    Maximize Browser Window

    # Seleção da nota mínima permitida
    Click Element    id=star-1
    Input Text       id=comentario    Serviço básico
    Click Button     id=btnEnviar

    # Verificação de sucesso
    Wait Until Page Contains    Obrigado pelo seu feedback!    5s
    Page Should Contain    Sua nota 1 foi registrada.
```

### Resultado Esperado

* O sistema deve permitir a seleção da nota mínima da escala.
* O formulário deve ser enviado com sucesso.
* A mensagem **"Obrigado pelo seu feedback!"** deve ser exibida.
* O usuário deve visualizar a confirmação:

  > Sua nota 1 foi registrada.
* O registro da avaliação deve ser persistido corretamente no sistema.

---

# Conclusão dos Testes

Os testes realizados no módulo de avaliação tiveram como objetivo validar tanto os mecanismos de integridade dos dados quanto a experiência de uso da interface.

Os cenários executados demonstraram que o sistema é capaz de:

* Impedir o envio de avaliações sem vínculo com uma internação válida;
* Exibir mensagens de erro claras em situações de inconsistência estrutural;
* Garantir o correto funcionamento do componente de avaliação por estrelas;
* Permitir a seleção e o registro da menor nota prevista na escala de avaliação;
* Fornecer feedback visual adequado para ações realizadas pelo usuário.

Dessa forma, os resultados obtidos indicam que o módulo de avaliação atende aos requisitos de usabilidade e integridade, contribuindo para a confiabilidade do processo de coleta de feedback do AppCuidar+.
