<html>
<body>
<!--StartFragment--><h2 data-start="5361" data-end="5413">CT-10 - Sincronização no Limite de RNF01 (Aceite)</h2>
<ul data-start="5415" data-end="5587">
<li data-start="5415" data-end="5459">
<strong data-start="5417" data-end="5453">História de Usuário Relacionada:</strong> RNF01
</li>
<li data-start="5460" data-end="5487">
<strong data-start="5462" data-end="5480">Tipo de Teste:</strong> Aceite
</li>
<li data-start="5488" data-end="5537">
<strong data-start="5490" data-end="5511">Técnica Aplicada:</strong> Análise de Valor de Borda
</li>
<li data-start="5538" data-end="5587">
<strong data-start="5540" data-end="5558">Pré-condições:</strong> Serviço de mensageria ativo.
</li>
</ul>
<h3 data-start="5589" data-end="5610">Limites Temporais</h3>
<ul data-start="5612" data-end="5650">
<li data-start="5612" data-end="5650">
Borda Superior Permitida: 5 segundos
</li>
</ul>
<h3 data-start="5652" data-end="5672">Cenário de Teste</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Passo | Ação do Usuário | Resultado Esperado
-- | -- | --
1 | Paciente abre um chamado. | Registro criado.
2 | Monitorar o painel da enfermagem. | Atualização recebida.
3 | Medir o tempo de propagação. | Atualização ocorre em até 5 segundos.

</div></div>
<h3 data-start="5952" data-end="5970">Dados de Teste</h3>
<ul data-start="5972" data-end="6106">
<li data-start="5972" data-end="6018">
<strong data-start="5974" data-end="5987">Entradas:</strong> Evento de abertura de chamado.
</li>
<li data-start="6019" data-end="6106">
<strong data-start="6021" data-end="6046">Resultados Esperados:</strong> Atendimento ao RNF01.</li></ul><!--EndFragment-->
</body>
</html>