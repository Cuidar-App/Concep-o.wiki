
# Relatório de Testes de Interface de Usuário (UI)

## Integrante Responsável

| Campo | Informação |
|---------|---------|
| Responsável | Guilherme |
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
http://localhost:8080/triagem
```

---

## Caso de Teste 01 – Cadastro Front-end Válido

### Técnica Aplicada

Particionamento de Equivalência.

### Objetivo

Validar se a interface gráfica coleta corretamente os dados pertencentes à classe válida, envia as informações para o backend e exibe a mensagem de sucesso ao usuário.

### Critérios de Teste

- Permitir o preenchimento dos campos obrigatórios.
- Enviar dados válidos para a API.
- Exibir confirmação visual após o processamento.
- Atualizar corretamente os elementos da interface.

### Dados de Entrada

| Campo | Valor |
|---------|---------|
| Paciente | Carlos Silva |
| Idade | 45 |
| Temperatura | 37.2 |
| Sintomas | Dores abdominais |
| Nível de Urgência | AMARELO |

### Resultado Esperado

Triagem registrada com sucesso.

### Implementação (Robot Framework)

```robot
*** Settings ***
Library    SeleniumLibrary
Test Teardown    Close Browser

*** Test Cases ***
CT01 - Validar Particao de Equivalencia Positiva na Interface
    Open Browser    http://localhost:8080/triagem    chrome
    Maximize Browser Window
    Wait Until Element Is Visible    id=pacienteNome    5s

    Input Text    id=pacienteNome       Carlos Silva
    Input Text    id=idade              45
    Input Text    id=temperatura        37.2
    Input Text    id=sintomas           Dores abdominais
    Select From List By Label    id=nivelUrgencia    AMARELO

    Click Button    id=btnSalvarTriagem

    Wait Until Page Contains    Triagem registrada com sucesso    5s
    Page Should Contain    Triagem registrada com sucesso
```

---

## Caso de Teste 02 – Aceitação de Input no Limite Inferior

### Técnica Aplicada

Análise de Valor Limite (Boundary Value Analysis).

### Objetivo

Validar se o frontend aceita o limite inferior permitido pela regra de negócio para o campo idade.

### Critérios de Teste

- Permitir o preenchimento da idade igual a 0.
- Não bloquear o envio por validações HTML incorretas.
- Encaminhar a requisição para a API.
- Exibir confirmação visual de sucesso.

### Dados de Entrada

| Campo | Valor |
|---------|---------|
| Paciente | Bebê Souza |
| Idade | 0 |
| Temperatura | 36.5 |
| Sintomas | Choro contínuo |
| Nível de Urgência | VERDE |

### Resultado Esperado

- O navegador não deve exibir mensagens de bloqueio.
- A operação deve ser concluída com sucesso.
- A mensagem de confirmação deve ser apresentada ao usuário.

### Implementação (Robot Framework)

```robot
*** Settings ***
Library    SeleniumLibrary
Test Teardown    Close Browser

*** Test Cases ***
CT02 - Validar Limite Inferior Válido no Input do HTML
    Open Browser    http://localhost:8080/triagem    chrome
    Maximize Browser Window
    Wait Until Element Is Visible    id=idade    5s

    Input Text    id=pacienteNome       Bebê Souza
    Input Text    id=idade              0
    Input Text    id=temperatura        36.5
    Input Text    id=sintomas           Choro contínuo
    Select From List By Label    id=nivelUrgencia    VERDE

    Click Button    id=btnSalvarTriagem

    Page Should Not Contain    A idade deve ser maior que zero
    Wait Until Page Contains    Triagem registrada com sucesso    5s
```

---

# Relatório de Execução dos Testes

## Ambiente de Testes

| Item | Valor |
|---------|---------|
| Ferramenta de Automação | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL Base | http://localhost:8080/triagem |

---

## Resultados Obtidos

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------|---------|---------|---------|
| CT01 – Cadastro Front-end Válido | Mensagem de sucesso exibida | Mensagem exibida corretamente | Aprovado |
| CT02 – Limite Inferior Válido | Idade 0 aceita pelo sistema | Operação realizada com sucesso | Aprovado |

---

## Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
|---------|---------|---------|
| 2 | 2 | 0 |

---

# Conclusão

A execução dos testes de interface do módulo de Triagem demonstrou que a aplicação atende aos requisitos funcionais definidos na História de Usuário HU-012.

Os testes baseados nas técnicas de Particionamento de Equivalência e Análise de Valor Limite confirmaram que a interface permite o preenchimento correto dos dados, realiza a integração com o backend sem falhas e apresenta o retorno esperado ao usuário.

Além disso, foi validado que o limite inferior da regra de negócio para o campo idade (valor igual a 0) é aceito tanto pela interface quanto pela API, garantindo o correto atendimento de recém-nascidos e evitando bloqueios indevidos por validações do navegador.
