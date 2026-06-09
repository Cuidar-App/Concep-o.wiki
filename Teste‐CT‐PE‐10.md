<html>
<body>
<!--StartFragment--><h2><span>CT-10 - Ocultação de Chamado Clínico para Higiene (Controle de Falha)</span></h2><ul data-spread="false"><li><span>História de Usuário Relacionada: Ricardo (Equipe de Higiene)</span></li><li><span>Tipo de Teste: Controle de Falha</span></li><li><span>Técnica Aplicada: Partição de Equivalência</span></li></ul><h3><span>Partições consideradas</span></h3><ul data-spread="false"><li><span>Permitidas: Limpeza.</span></li><li><span>Proibidas: Dor Forte.</span></li></ul><h3><span>Cenário de Teste</span></h3>
Passo | Ação do Usuário | Resultado Esperado
-- | -- | --
1 | Gerar chamado de Dor Forte. | Chamado é registrado.
2 | Acessar painel da Higiene. | Chamado não aparece.

<h3><span>Dados de Teste</span></h3><ul data-spread="false"><li><span>Entradas: Tipo_Chamado = Dor Forte.</span></li><li><span>Resultados Esperados: Nenhuma visualização para o perfil de Higiene.</span></li></ul><!--EndFragment-->
</body>
</html>