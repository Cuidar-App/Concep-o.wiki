### CT-02 - Registro do Tempo de Atendimento da Higiene (Controle de Falha)

* **História de Usuário Relacionada:** 3. Ricardo (Equipe de Apoio e Higiene)
* **Tipo de Teste:** Controle de Falha
* **Técnica Aplicada:** Análise de Valor de Borda
* **Pré-condições:** Um chamado de limpeza de leito está ativo no painel do Ricardo.

Limites de Tempo de Auditoria:

- Borda Inferior: t = 0 segundos (Conclusão imediatamente após a abertura - Possível erro operacional).
- Borda Limite Superior: t = 86400 segundos (24 horas - Estouro de SLA).

###  Cenário de Teste

| Passo | Ação do Usuário | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O colaborador Ricardo visualiza a solicitação de higienização contendo o número do leito e a hora exata. | Dados exibidos corretamente. |
| 2 | Ricardo clica em "Concluído" exatamente 1 segundo após a abertura do chamado (Simulação de clique acidental/erro). | O sistema deve processar a conclusão com sucesso. |
| 3 | Verificar o registro gerado no Banco de Dados para auditoria. | O banco de dados deve conter: Hora_Abertura, Hora_Conclusao e o cálculo da diferença não deve ser negativo ou nulo (t > 0). |

###  Dados de Teste

* **Entradas:** Hora_Abertura = 14:00:00; Hora_Conclusao = 14:00:01.
* **Resultados Esperados:** Registro criado no banco de dados com a diferença exata de 1 segundo gravada para fins de auditoria.