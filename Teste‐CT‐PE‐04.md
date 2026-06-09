<html>
<body>
<!--StartFragment--><h2><span>CT-04 - Solicitação de Dúvidas pelo Paciente (Aceite)</span></h2><ul data-spread="false"><li><span>História de Usuário Relacionada: 1. Sr. Joaquim (Paciente)</span></li><li><span>Tipo de Teste: Aceite</span></li><li><span>Técnica Aplicada: Partição de Equivalência</span></li><li><span>Pré-condições: Paciente autenticado.</span></li></ul><h3><span>Partições consideradas</span></h3><ul data-spread="false"><li><span>Válidas: "Dúvidas".</span></li><li><span>Inválidas: Categoria nula.</span></li></ul><h3><span>Cenário de Teste</span></h3>
Passo | Ação do Usuário | Resultado Esperado
-- | -- | --
1 | Acessar o painel principal. | Categorias disponíveis são exibidas.
2 | Selecionar "Dúvidas". | Sistema registra a solicitação.
3 | Verificar retorno ao usuário. | Mensagem de sucesso apresentada.

<h3><span>Dados de Teste</span></h3><ul data-spread="false"><li><span>Entradas: Categoria = Dúvidas.</span></li><li><span>Resultados Esperados: Chamado registrado corretamente.</span></li></ul><!--EndFragment-->
</body>
</html>