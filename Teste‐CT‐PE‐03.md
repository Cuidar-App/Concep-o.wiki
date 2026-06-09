<html>
<body>
<!--StartFragment--><h1><span>Técnica: Partição de Equivalência (PE)</span></h1><h2><span>CT-07 - Solicitação de Conforto pelo Paciente (Aceite)</span></h2><ul data-spread="false"><li><span>História de Usuário Relacionada: 1. Sr. Joaquim (Paciente)</span></li><li><span>Tipo de Teste: Aceite</span></li><li><span>Técnica Aplicada: Partição de Equivalência</span></li><li><span>Pré-condições: Paciente autenticado no aplicativo.</span></li></ul><h3><span>Partições consideradas</span></h3><ul data-spread="false"><li><span>Válidas: "Conforto".</span></li><li><span>Inválidas: Categoria inexistente ou vazia.</span></li></ul><h3><span>Cenário de Teste</span></h3>
Passo | Ação do Usuário | Resultado Esperado
-- | -- | --
1 | Acessar a tela de solicitações. | Sistema exibe as categorias disponíveis.
2 | Selecionar "Conforto". | Solicitação é registrada.
3 | Consultar o acompanhamento. | Status exibido como "Aguardando".

<h3><span>Dados de Teste</span></h3><ul data-spread="false"><li><span>Entradas: Categoria = Conforto.</span></li><li><span>Resultados Esperados: Registro criado com sucesso e status "Aguardando".</span></li></ul><!--EndFragment-->
</body>
</html>