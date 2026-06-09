<html>
<body>
<!--StartFragment--><h2><span>CT-12 - Ocultação de Dados Clínicos para Higiene (Controle de Falha)</span></h2><ul data-spread="false"><li><span>História de Usuário Relacionada: Ricardo (Equipe de Higiene)</span></li><li><span>Tipo de Teste: Controle de Falha</span></li><li><span>Técnica Aplicada: Partição de Equivalência</span></li></ul><h3><span>Partições consideradas</span></h3><ul data-spread="false"><li><span>Permitidas: Dados logísticos.</span></li><li><span>Proibidas: Dados clínicos do paciente.</span></li></ul><h3><span>Cenário de Teste</span></h3>
Passo | Ação do Usuário | Resultado Esperado
-- | -- | --
1 | Acessar detalhes de um chamado de limpeza. | Informações operacionais são exibidas.
2 | Verificar conteúdo apresentado. | Dados clínicos não são exibidos.

<h3><span>Dados de Teste</span></h3><ul data-spread="false"><li><span>Entradas: Chamado de Limpeza.</span></li><li><span>Resultados Esperados: Conformidade com RNF06 e segregação de informações.</span></li></ul><!--EndFragment-->
</body>
</html>