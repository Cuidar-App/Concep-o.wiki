<html>
<body>
<!--StartFragment--><h1 data-start="1950" data-end="2007">CT-05 - Ocultação de Chamado de Limpeza para Enfermagem</h1>
<ul data-start="2009" data-end="2228">
<li data-start="2009" data-end="2074">
<strong data-start="2011" data-end="2047">História de Usuário Relacionada:</strong> Enfª. Cláudia (Enfermagem)
</li>
<li data-start="2075" data-end="2113">
<strong data-start="2077" data-end="2095">Tipo de Teste:</strong> Controle de Falha
</li>
<li data-start="2114" data-end="2172">
<strong data-start="2116" data-end="2137">Técnica Aplicada:</strong> Tabela de Decisão (Regra 3 e RN01)
</li>
<li data-start="2173" data-end="2228">
<strong data-start="2175" data-end="2193">Pré-condições:</strong> Enfermeira autenticada no sistema.
</li>
</ul>
<h2 data-start="2230" data-end="2249">Cenário de Teste</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Passo | Ação do Usuário | Resultado Esperado
-- | -- | --
1 | Paciente solicita "Limpeza". | Chamado é criado.
2 | Enfermeira atualiza o painel. | O chamado não é exibido.
3 | Verificar lista de chamados. | Apenas chamados clínicos permanecem visíveis.

</div></div>
<h2 data-start="2540" data-end="2557">Dados de Teste</h2>
<ul data-start="2559" data-end="2665">
<li data-start="2559" data-end="2598">
<strong data-start="2561" data-end="2574">Entradas:</strong> Tipo_Chamado = Limpeza.
</li>
<li data-start="2599" data-end="2665">
<strong data-start="2601" data-end="2626">Resultados Esperados:</strong> Não exibição para o perfil Enfermagem.</li></ul><!--EndFragment-->
</body>
</html>