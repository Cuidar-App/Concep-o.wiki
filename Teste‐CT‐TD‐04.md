<html>
<body>
<!--StartFragment--><h1 data-start="1176" data-end="1231">CT-04 - Ausência de Vibração para Chamado de Conforto</h1>
<ul data-start="1233" data-end="1454">
<li data-start="1233" data-end="1298">
<strong data-start="1235" data-end="1271">História de Usuário Relacionada:</strong> Enfª. Cláudia (Enfermagem)
</li>
<li data-start="1299" data-end="1337">
<strong data-start="1301" data-end="1319">Tipo de Teste:</strong> Controle de Falha
</li>
<li data-start="1338" data-end="1389">
<strong data-start="1340" data-end="1361">Técnica Aplicada:</strong> Tabela de Decisão (Regra 2)
</li>
<li data-start="1390" data-end="1454">
<strong data-start="1392" data-end="1410">Pré-condições:</strong> Aplicativo da enfermagem em primeiro plano.
</li>
</ul>
<h2 data-start="1456" data-end="1475">Cenário de Teste</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Passo | Ação do Usuário | Resultado Esperado
-- | -- | --
1 | Simular abertura de chamado "Conforto". | O sistema recebe a solicitação.
2 | Observar o comportamento do dispositivo. | Nenhuma vibração é acionada.
3 | Validar o alerta visual. | O alerta azul permanece ativo até o aceite.

</div></div>
<h2 data-start="1800" data-end="1817">Dados de Teste</h2>
<ul data-start="1819" data-end="1943">
<li data-start="1819" data-end="1867">
<strong data-start="1821" data-end="1834">Entradas:</strong> Evento Chamado(Tipo="Conforto").
</li>
<li data-start="1868" data-end="1943">
<strong data-start="1870" data-end="1895">Resultados Esperados:</strong> Vibração desativada conforme matriz de decisão.</li></ul><!--EndFragment-->
</body>
</html>