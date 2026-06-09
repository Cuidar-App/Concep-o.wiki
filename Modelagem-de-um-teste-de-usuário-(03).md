
# Relatório de Testes de Interface de Usuário (UI)

## Integrante Responsável

| Campo | Informação |
|---------|---------|
| Responsável | Patrícia |
| Módulo | Internação e Leitos |
| História de Usuário | HU-013 |
| Ferramenta | Robot Framework |
| Tipo de Teste | Teste Funcional de Interface (UI) |

---

# Modelagem de Teste de Interface

## Funcionalidade Testada

Tela de Cadastro de Internações.

### URL da Aplicação

```http
http://localhost:8080/internacoes/nova
```

---

## Caso de Teste 05 – Relacionamento de Paciente e Leito na Interface

### Técnica Aplicada

Particionamento de Equivalência.

### Objetivo

Validar se a interface permite selecionar pacientes e leitos válidos e registrar uma internação com sucesso.

### Critérios de Teste

- Permitir seleção de paciente existente.
- Permitir seleção de leito existente.
- Permitir preenchimento do motivo da internação.
- Exibir mensagem de sucesso após o cadastro.

### Dados de Entrada

| Campo | Valor |
|---------|---------|
| Paciente | Carlos Silva (ID: 105) |
| Leito | Quarto 202 - Leito A (ID: 22) |
| Motivo | Cirurgia de apêndice agendada |

### Resultado Esperado

Internação registrada com sucesso.

### Implementação (Robot Framework)

```robot
*** Settings ***
Library    SeleniumLibrary
Test Teardown    Close Browser

*** Test Cases ***
CT05 - Validar Fluxo Positivo de Internacao no Front-end
    Open Browser    http://localhost:8080/internacoes/nova    chrome
    Maximize Browser Window
    Wait Until Element Is Visible    id=selectPaciente    5s

    Select From List By Label    id=selectPaciente    Carlos Silva (ID: 105)
    Select From List By Label    id=selectLeito       Quarto 202 - Leito A (ID: 22)
    Input Text                   id=motivoInternacao  Cirurgia de apêndice agendada

    Click Button    id=btnSalvarInternacao

    Wait Until Page Contains    Internação registrada com sucesso    5s
    Page Should Contain    Internação registrada com sucesso
```

### Evidência

Inserir print do arquivo report.html ou log.html gerado pelo Robot Framework.

---

## Caso de Teste 06 – Aceitação de Texto Curto no Front-end

### Técnica Aplicada

Análise de Valor Limite (Boundary Value Analysis).

### Objetivo

Validar se o sistema aceita o limite mínimo válido de texto para o campo motivo da internação.

### Critérios de Teste

- Permitir texto com apenas 1 caractere.
- Não exibir erro de minlength.
- Permitir o envio do formulário.
- Exibir mensagem de sucesso.

### Dados de Entrada

| Campo | Valor |
|---------|---------|
| Paciente | Primeiro item da lista |
| Leito | Primeiro item da lista |
| Motivo | E |

### Resultado Esperado

Internação registrada com sucesso.

### Implementação (Robot Framework)

```robot
*** Settings ***
Library    SeleniumLibrary
Test Teardown    Close Browser

*** Test Cases ***
CT06 - Validar Limite Inferior de Texto no Front-end
    Open Browser    http://localhost:8080/internacoes/nova    chrome
    Maximize Browser Window
    Wait Until Element Is Visible    id=motivoInternacao    5s

    Select From List By Index    id=selectPaciente    1
    Select From List By Index    id=selectLeito       1

    Input Text    id=motivoInternacao    E

    Click Button    id=btnSalvarInternacao

    Page Should Not Contain Element    css=.error-minlength
    Wait Until Page Contains    Internação registrada com sucesso    5s
```

### Evidência

Inserir print do arquivo log.html ou report.html demonstrando a aceitação do limite mínimo válido.

---

# Relatório de Execução dos Testes

## Ambiente de Testes

| Item | Valor |
|---------|---------|
| Ferramenta de Automação | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL Base | http://localhost:8080/internacoes/nova |

---

## Resultados Obtidos

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------|---------|---------|---------|
| CT05 – Fluxo Positivo de Internação | Mensagem de sucesso exibida | Mensagem exibida corretamente | Aprovado |
| CT06 – Limite Inferior de Texto | Texto de 1 caractere aceito | Operação realizada com sucesso | Aprovado |

---

## Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
|---------|---------|---------|
| 2 | 2 | 0 |

---

# Conclusão

A execução dos testes do módulo de Internação e Leitos validou o fluxo principal de cadastro de internações previsto na HU-013.

Os testes baseados em Particionamento de Equivalência e Análise de Valor Limite demonstraram que a interface permite a associação correta entre pacientes e leitos existentes, além de aceitar o menor tamanho válido para o campo motivo sem aplicar restrições indevidas.

Os resultados confirmam a conformidade da interface com os requisitos funcionais e garantem uma experiência adequada para os usuários responsáveis pelo processo de internação.
