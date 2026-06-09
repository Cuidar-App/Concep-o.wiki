<html>
<body>
<!--StartFragment--><h1 data-start="6212" data-end="6254">CT-11 - Separação de Chamados por Perfil</h1>
<ul data-start="6256" data-end="6495">
<li data-start="6256" data-end="6315">
<strong data-start="6258" data-end="6294">História de Usuário Relacionada:</strong> Enfermagem e Higiene
</li>
<li data-start="6316" data-end="6354">
<strong data-start="6318" data-end="6336">Tipo de Teste:</strong> Controle de Falha
</li>
<li data-start="6355" data-end="6414">
<strong data-start="6357" data-end="6378">Técnica Aplicada:</strong> Tabela de Decisão (Regras 1, 2 e 3)
</li>
<li data-start="6415" data-end="6495">
<strong data-start="6417" data-end="6435">Pré-condições:</strong> Painéis da Enfermagem e Higiene conectados simultaneamente.
</li>
</ul>
<h2 data-start="6497" data-end="6516">Cenário de Teste</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Passo | Ação do Usuário | Resultado Esperado
-- | -- | --
1 | Gerar um chamado de Dor Forte e um chamado de Limpeza. | Ambos são registrados.
2 | Consultar painel da enfermagem. | Apenas o chamado clínico é exibido.
3 | Consultar painel da higiene. | Apenas o chamado de limpeza é exibido.

</div></div>
<h2 data-start="6844" data-end="6861">Dados de Teste</h2>
<ul data-start="6863" data-end="7002">
<li data-start="6863" data-end="6899">
<strong data-start="6865" data-end="6878">Entradas:</strong> Dor Forte e Limpeza.
</li>
<li data-start="6900" data-end="7002">
<strong data-start="6902" data-end="6927">Resultados Esperados:</strong> Cada perfil visualiza apenas os chamados definidos pela matriz de decisão.</li></ul><!--EndFragment-->
</body>
</html>