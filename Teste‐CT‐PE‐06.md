<html>
<body>
<!--StartFragment--><h2><span>CT-10 - Bloqueio de Categoria Nula (Controle de Falha)</span></h2><ul data-spread="false"><li><span>História de Usuário Relacionada: 1. Sr. Joaquim (Paciente)</span></li><li><span>Tipo de Teste: Controle de Falha</span></li><li><span>Técnica Aplicada: Partição de Equivalência</span></li><li><span>Pré-condições: Aplicativo aberto.</span></li></ul><h3><span>Partições consideradas</span></h3><ul data-spread="false"><li><span>Válidas: Categorias cadastradas.</span></li><li><span>Inválidas: Valor nulo.</span></li></ul><h3><span>Cenário de Teste</span></h3>
Passo | Ação do Usuário | Resultado Esperado
-- | -- | --
1 | Tentar enviar solicitação sem categoria. | Sistema bloqueia o envio.
2 | Verificar resposta. | Mensagem de validação exibida.

<h3><span>Dados de Teste</span></h3><ul data-spread="false"><li><span>Entradas: Categoria = NULL.</span></li><li><span>Resultados Esperados: Solicitação não registrada.</span></li></ul><!--EndFragment-->
</body>
</html>