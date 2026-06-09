<html>
<body>
<!--StartFragment--><h2><span>CT-05 - Bloqueio de Categoria Inexistente (Controle de Falha)</span></h2><ul data-spread="false"><li><span>História de Usuário Relacionada: 1. Sr. Joaquim (Paciente)</span></li><li><span>Tipo de Teste: Controle de Falha</span></li><li><span>Técnica Aplicada: Partição de Equivalência</span></li><li><span>Pré-condições: Aplicativo em funcionamento.</span></li></ul><h3><span>Partições consideradas</span></h3><ul data-spread="false"><li><span>Válidas: Dor, Higiene, Conforto e Dúvidas.</span></li><li><span>Inválidas: Categoria "CAT_99".</span></li></ul><h3><span>Cenário de Teste</span></h3>
Passo | Ação do Usuário | Resultado Esperado
-- | -- | --
1 | Enviar solicitação com categoria inexistente. | Sistema rejeita a operação.
2 | Verificar retorno. | Mensagem de erro apresentada.

<h3><span>Dados de Teste</span></h3><ul data-spread="false"><li><span>Entradas: Categoria = CAT_99.</span></li><li><span>Resultados Esperados: Nenhum registro criado.</span></li></ul><!--EndFragment-->
</body>
</html>