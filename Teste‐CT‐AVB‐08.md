<html>
<body>
<!--StartFragment--><h2 data-start="3861" data-end="3937">CT-08 - Tempo de Atendimento na Borda Superior de SLA (Controle de Falha)</h2>
<ul data-start="3939" data-end="4133">
<li data-start="3939" data-end="4008">
<strong data-start="3941" data-end="3977">História de Usuário Relacionada:</strong> 3. Ricardo (Equipe de Higiene)
</li>
<li data-start="4009" data-end="4047">
<strong data-start="4011" data-end="4029">Tipo de Teste:</strong> Controle de Falha
</li>
<li data-start="4048" data-end="4097">
<strong data-start="4050" data-end="4071">Técnica Aplicada:</strong> Análise de Valor de Borda
</li>
<li data-start="4098" data-end="4133">
<strong data-start="4100" data-end="4118">Pré-condições:</strong> Chamado ativo.
</li>
</ul>
<h3 data-start="4135" data-end="4155">Limites de Tempo</h3>
<ul data-start="4157" data-end="4200">
<li data-start="4157" data-end="4200">
Borda Superior: 86400 segundos (24 horas)
</li>
</ul>
<h3 data-start="4202" data-end="4222">Cenário de Teste</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Passo | Ação do Usuário | Resultado Esperado
-- | -- | --
1 | Abrir chamado às 08:00:00. | Registro criado.
2 | Concluir às 08:00:00 do dia seguinte. | Sistema registra o encerramento.
3 | Verificar auditoria. | Tempo registrado exatamente em 86400 segundos.

</div></div>
<h3 data-start="4519" data-end="4537">Dados de Teste</h3>
<ul data-start="4539" data-end="4643">
<li data-start="4539" data-end="4574">
<strong data-start="4541" data-end="4554">Entradas:</strong> 24 horas completas.
</li>
<li data-start="4575" data-end="4643">
<strong data-start="4577" data-end="4602">Resultados Esperados:</strong> Registro preservado para análise de SLA.</li></ul><!--EndFragment-->
</body>
</html>