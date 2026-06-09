<html>
<body>
<!--StartFragment--><h2 data-start="6113" data-end="6185">CT-11 - Sincronização Exatamente no Limite Máximo (Controle de Falha)</h2>
<ul data-start="6187" data-end="6320">
<li data-start="6187" data-end="6231">
<strong data-start="6189" data-end="6225">História de Usuário Relacionada:</strong> RNF01
</li>
<li data-start="6232" data-end="6270">
<strong data-start="6234" data-end="6252">Tipo de Teste:</strong> Controle de Falha
</li>
<li data-start="6271" data-end="6320">
<strong data-start="6273" data-end="6294">Técnica Aplicada:</strong> Análise de Valor de Borda
</li>
</ul>
<h3 data-start="6322" data-end="6343">Limites Temporais</h3>
<ul data-start="6345" data-end="6371">
<li data-start="6345" data-end="6371">
Borda Limite: 5 segundos
</li>
</ul>
<h3 data-start="6373" data-end="6393">Cenário de Teste</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Passo | Ação do Usuário | Resultado Esperado
-- | -- | --
1 | Gerar novo chamado. | Registro criado.
2 | Aguardar atualização da enfermagem. | Atualização recebida exatamente no limite.
3 | Verificar disponibilidade. | Chamado aparece corretamente no painel.

</div></div>
<h3 data-start="6690" data-end="6708">Dados de Teste</h3>
<ul data-start="6710" data-end="6827">
<li data-start="6710" data-end="6759">
<strong data-start="6712" data-end="6725">Entradas:</strong> Tempo de propagação = 5 segundos.
</li>
<li data-start="6760" data-end="6827">
<strong data-start="6762" data-end="6787">Resultados Esperados:</strong> Limite máximo ainda considerado válido.</li></ul><!--EndFragment-->
</body>
</html>