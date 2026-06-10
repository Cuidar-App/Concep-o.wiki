# Teste-CT-AVB-05

## Técnica: Análise de Valor de Borda (AVB)

# CT-05 - Validação do Menor Número de Leito Permitido (Aceite)

- **História de Usuário Relacionada:** 3. Ricardo (Equipe de Higiene)
- **Tipo de Teste:** Aceite
- **Técnica Aplicada:** Análise de Valor de Borda aplicada ao menor número de leito permitido.
- **Pré-condições:** Existe um chamado de limpeza associado a um leito hospitalar.

## Limites de Entrada

A análise considera o menor número de leito permitido pelo sistema para exibição no painel operacional da equipe de Higiene.

```text
Número mínimo permitido de leito = 1
```

- **Valor inválido abaixo da borda inferior:** NumeroLeito = 0.
- **Borda inferior válida:** NumeroLeito = 1.
- **Valor imediatamente acima da borda inferior:** NumeroLeito = 2.
- **Regra esperada:** o sistema deve aceitar apenas números de leito maiores ou iguais a 1.

## Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
|------|-----------------|--------------------|
| 1 | Abrir um chamado de limpeza associado ao Leito 1. | O chamado é registrado corretamente, pois o Leito 1 representa a borda inferior válida. |
| 2 | Acessar o painel operacional da equipe de Higiene. | O sistema exibe corretamente o chamado associado ao Leito 1. |
| 3 | Tentar registrar ou exibir um chamado associado ao Leito 0. | O sistema bloqueia ou rejeita o registro, pois o número do leito está abaixo da borda mínima permitida. |
| 4 | Abrir um chamado associado ao Leito 2. | O chamado é registrado corretamente, pois o valor está imediatamente acima da borda inferior válida. |

## Dados de Teste

- **Entrada inválida abaixo da borda:** NumeroLeito = 0.
- **Entrada válida na borda inferior:** NumeroLeito = 1.
- **Entrada válida acima da borda inferior:** NumeroLeito = 2.

## Resultados Esperados

- O sistema deve rejeitar ou impedir chamados com NumeroLeito = 0.
- O sistema deve aceitar e exibir corretamente chamados associados ao NumeroLeito = 1.
- O sistema deve aceitar e exibir corretamente chamados associados ao NumeroLeito = 2.
- O painel da equipe de Higiene deve apresentar o número do leito de forma correta, sem campo vazio, nulo ou inválido.