<html>
<body>
<!--StartFragment--><h2 data-start="991" data-end="1044">CT-04 - Conclusão na Borda Final do Fluxo (Aceite)</h2>
<ul data-start="1046" data-end="1249">
<li data-start="1046" data-end="1114">
<strong data-start="1048" data-end="1084">História de Usuário Relacionada:</strong> 2. Enfª. Cláudia (Enfermagem)
</li>
<li data-start="1115" data-end="1142">
<strong data-start="1117" data-end="1135">Tipo de Teste:</strong> Aceite
</li>
<li data-start="1143" data-end="1192">
<strong data-start="1145" data-end="1166">Técnica Aplicada:</strong> Análise de Valor de Borda
</li>
<li data-start="1193" data-end="1249">
<strong data-start="1195" data-end="1213">Pré-condições:</strong> Chamado em status "Em Atendimento".
</li>
</ul>
<h3 data-start="1251" data-end="1281">Limites de Estados Válidos</h3>
<ul data-start="1283" data-end="1345">
<li data-start="1283" data-end="1320">
Borda Intermediária: Em Atendimento
</li>
<li data-start="1321" data-end="1345">
Borda Final: Concluído
</li>
</ul>
<h3 data-start="1347" data-end="1367">Cenário de Teste</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Passo | Ação do Usuário | Resultado Esperado
-- | -- | --
1 | Visualizar chamado em atendimento. | Status exibido corretamente.
2 | Executar a ação "Concluído". | Sistema altera o status.
3 | Consultar acompanhamento. | Status exibido como "Concluído".

</div></div>
<h3 data-start="1658" data-end="1676">Dados de Teste</h3>
<ul data-start="1678" data-end="1783">
<li data-start="1678" data-end="1718">
<strong data-start="1680" data-end="1693">Entradas:</strong> Evento FinalizarChamado.
</li>
<li data-start="1719" data-end="1783">
<strong data-start="1721" data-end="1746">Resultados Esperados:</strong> Transição válida para a borda final.</li></ul><!--EndFragment-->
</body>
</html>