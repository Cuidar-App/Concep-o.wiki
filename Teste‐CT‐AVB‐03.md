<html>
<body>
<!--StartFragment--><h2 data-start="44" data-end="113">CT-03 - Aceite do Chamado na Borda Inicial do Atendimento (Aceite)</h2>
<ul data-start="115" data-end="325">
<li data-start="115" data-end="183">
<strong data-start="117" data-end="153">História de Usuário Relacionada:</strong> 2. Enfª. Cláudia (Enfermagem)
</li>
<li data-start="184" data-end="211">
<strong data-start="186" data-end="204">Tipo de Teste:</strong> Aceite
</li>
<li data-start="212" data-end="261">
<strong data-start="214" data-end="235">Técnica Aplicada:</strong> Análise de Valor de Borda
</li>
<li data-start="262" data-end="325">
<strong data-start="264" data-end="282">Pré-condições:</strong> Existe um chamado com status "Aguardando".
</li>
</ul>
<h3 data-start="327" data-end="357">Limites de Estados Válidos</h3>
<ul data-start="359" data-end="419">
<li data-start="359" data-end="386">
Borda Inicial: Aguardando
</li>
<li data-start="387" data-end="419">
Borda Seguinte: Em Atendimento
</li>
</ul>
<h3 data-start="421" data-end="441">Cenário de Teste</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Passo | Ação do Usuário | Resultado Esperado
-- | -- | --
1 | A enfermeira visualiza um chamado com status "Aguardando". | O status é exibido corretamente.
2 | A enfermeira executa o aceite do chamado. | O sistema realiza a transição para "Em Atendimento".
3 | Consultar o status atualizado. | O valor exibido corresponde exatamente à borda "Em Atendimento".

</div></div>
<h3 data-start="838" data-end="856">Dados de Teste</h3>
<ul data-start="858" data-end="984">
<li data-start="858" data-end="896">
<strong data-start="860" data-end="873">Entradas:</strong> Evento AceitarChamado.
</li>
<li data-start="897" data-end="984">
<strong data-start="899" data-end="924">Resultados Esperados:</strong> Transição válida da primeira para a segunda borda do ciclo.</li></ul><!--EndFragment-->
</body>
</html>