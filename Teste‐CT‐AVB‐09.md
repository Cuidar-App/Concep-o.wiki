<html>
<body>
<!--StartFragment--><h2 data-start="4650" data-end="4720">CT-09 - Validação de Horário Cronológico Mínimo (Controle de Falha)</h2>
<ul data-start="4722" data-end="4909">
<li data-start="4722" data-end="4783">
<strong data-start="4724" data-end="4760">História de Usuário Relacionada:</strong> US21 – Registrar Tempo
</li>
<li data-start="4784" data-end="4822">
<strong data-start="4786" data-end="4804">Tipo de Teste:</strong> Controle de Falha
</li>
<li data-start="4823" data-end="4872">
<strong data-start="4825" data-end="4846">Técnica Aplicada:</strong> Análise de Valor de Borda
</li>
<li data-start="4873" data-end="4909">
<strong data-start="4875" data-end="4893">Pré-condições:</strong> Chamado aberto.
</li>
</ul>
<h3 data-start="4911" data-end="4932">Limites Temporais</h3>
<ul data-start="4934" data-end="4992">
<li data-start="4934" data-end="4992">
Borda Inferior Permitida: Hora_Conclusao &gt; Hora_Abertura
</li>
</ul>
<h3 data-start="4994" data-end="5014">Cenário de Teste</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Passo | Ação do Usuário | Resultado Esperado
-- | -- | --
1 | Registrar abertura às 10:00:00. | Registro criado.
2 | Tentar concluir às 10:00:00. | Sistema rejeita a operação.

</div></div>
<h3 data-start="5224" data-end="5242">Dados de Teste</h3>
<ul data-start="5244" data-end="5354">
<li data-start="5244" data-end="5291">
<strong data-start="5246" data-end="5259">Entradas:</strong> Hora_Abertura = Hora_Conclusao.
</li>
<li data-start="5292" data-end="5354">
<strong data-start="5294" data-end="5319">Resultados Esperados:</strong> Não permitir duração igual a zero.</li></ul><!--EndFragment-->
</body>
</html>