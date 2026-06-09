 Técnica: Partição de Equivalência (PE)

**CT-01 - Validação de Categorias de Solicitação do Paciente (Aceite)**

*   **História de Usuário Relacionada:** 1. Sr. Joaquim (Paciente)
*   **Tipo de Teste:** Aceite
*   **Técnica Aplicada:** Partição de Equivalência
*   **Pré-condições:** O paciente está logado no aplicativo móvel em seu leito.

Partições consideradas:

- Válidas: Categorias existentes ("Dor", "Higiene", "Conforto", "Dúvidas").
- Inválidas: Códigos de categorias inexistentes ou nulas enviados por falha de interface.

 **Cenário de Teste**

| Passo | Ação do Usuário | Resultado Esperado |
| :---: | :--- | :--- |
| 1 | Visualizar a tela inicial do aplicativo no dispositivo móvel. | O sistema exibe pelo menos 4 botões grandes com ícones e textos claros. |
| 2 | Tocar no botão "Dor". | O sistema exibe a mensagem: "Solicitação enviada com sucesso". |
| 3 | Verificar o painel de status do paciente. | O status do chamado é exibido como "Aguardando". |

 **Dados de Teste**

*   **Entradas:** Clique no ID de categoria válido (Ex: CAT_01 - Dor).
*   **Resultados Esperados:** Mensagem de sucesso em tela e criação do registro com status "Aguardando".