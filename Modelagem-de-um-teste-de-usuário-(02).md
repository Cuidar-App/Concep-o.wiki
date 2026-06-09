
# Relatório de Testes de Interface de Usuário (UI)

## Integrante Responsável

| Campo | Informação |
|---------|---------|
| Responsável | Michelle |
| Módulo | Triagem |
| História de Usuário | HU-012 |
| Ferramenta | Robot Framework |
| Tipo de Teste | Teste Funcional de Interface (UI) |

---

# Modelagem de Teste de Interface

## Funcionalidade Testada

Tela de Triagem de Pacientes.

### URL da Aplicação

```http
http://localhost:3000/triagem
```

---

## Caso de Teste 03 – Bloqueio de Caracteres no Front-end

### Técnica Aplicada

Particionamento de Equivalência (Prevenção de Erros na Interface).

### Objetivo

Validar se o front-end impede a inserção de caracteres inválidos em campos numéricos, evitando que erros de digitação sejam enviados para a API.

### Critérios de Teste

- Bloquear a entrada de letras em campos numéricos.
- Exibir mensagem de erro ao usuário.
- Impedir o envio da requisição com dados inválidos.
- Garantir a validação na camada de interface.

### Dados de Entrada

| Campo | Valor |
|---------|---------|
| Idade | ABC |

### Resultado Esperado

Apenas números são permitidos.

### Implementação (Robot Framework)

```robot
*** Settings ***
Library    SeleniumLibrary
Test Teardown    Close Browser

*** Test Cases ***
CT03 - Validar Bloqueio de Tipagem Invalida no Front-end
    Open Browser    http://localhost:3000/triagem    chrome
    Maximize Browser Window
    Wait Until Element Is Visible    id=idade    5s

    Input Text    id=idade    ABC

    Click Button    id=btnSalvarTriagem

    Wait Until Page Contains Element    css=.error-msg-idade    5s
    Element Text Should Be    css=.error-msg-idade    Apenas números são permitidos
```

### Evidência

Inserir print do arquivo report.html ou log.html gerado pelo Robot Framework.

---

## Caso de Teste 04 – Bloqueio de Idade Negativa no Front-end

### Técnica Aplicada

Análise de Valor Limite (Boundary Value Analysis).

### Objetivo

Validar se o front-end impede a submissão de valores inferiores ao limite mínimo permitido para o campo idade.

### Critérios de Teste

- Impedir o envio de valores negativos.
- Respeitar as restrições HTML5 definidas para o campo.
- Exibir mensagem de erro adequada.
- Não permitir o processamento da requisição.

### Dados de Entrada

| Campo | Valor |
|---------|---------|
| Paciente | João Fictício |
| Idade | -1 |
| Nível de Urgência | VERMELHO |

### Resultado Esperado

- O formulário não deve ser enviado.
- A mensagem de sucesso não deve ser exibida.
- O sistema deve apresentar a mensagem: A idade não pode ser negativa.

### Implementação (Robot Framework)

```robot
*** Settings ***
Library    SeleniumLibrary
Test Teardown    Close Browser

*** Test Cases ***
CT04 - Validar Limite Inferior Invalido (HTML5)
    Open Browser    http://localhost:3000/triagem    chrome
    Maximize Browser Window
    Wait Until Element Is Visible    id=idade    5s

    Input Text    id=pacienteNome    João Fictício
    Input Text    id=idade           -1
    Select From List By Label    id=nivelUrgencia    VERMELHO

    Click Button    id=btnSalvarTriagem

    Page Should Not Contain    Triagem registrada com sucesso
    Page Should Contain    A idade não pode ser negativa
```

### Evidência

Inserir print do arquivo log.html ou report.html demonstrando a rejeição do valor inválido.

---

# Relatório de Execução dos Testes

## Ambiente de Testes

| Item | Valor |
|---------|---------|
| Ferramenta de Automação | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL Base | http://localhost:3000/triagem |

---

## Resultados Obtidos

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------|---------|---------|---------|
| CT03 – Bloqueio de Caracteres | Mensagem de erro para caracteres inválidos | Mensagem exibida corretamente | Aprovado |
| CT04 – Bloqueio de Idade Negativa | Bloqueio do envio e exibição da mensagem de erro | Comportamento validado | Aprovado |

---

## Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
|---------|---------|---------|
| 2 | 2 | 0 |

---

# Conclusão

A execução dos testes negativos do módulo de Triagem demonstrou que a interface do AppCuidar+ possui mecanismos adequados para prevenir erros de entrada de dados antes que as informações sejam enviadas ao backend.

Os testes baseados nas técnicas de Particionamento de Equivalência e Análise de Valor Limite comprovaram que a aplicação bloqueia caracteres incompatíveis com campos numéricos e impede a submissão de valores inferiores ao limite permitido pela regra de negócio.

Dessa forma, o sistema contribui para uma melhor experiência do usuário, reduzindo erros de preenchimento e aumentando a confiabilidade das informações registradas durante o processo de triagem.
