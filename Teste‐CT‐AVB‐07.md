<html>
<body>
<!--StartFragment--><h2 data-start="3151" data-end="3213">CT-07 - Tempo de Atendimento na Borda de 1 Segundo (Aceite)</h2>
<ul data-start="3215" data-end="3399">
<li data-start="3215" data-end="3284">
<strong data-start="3217" data-end="3253">História de Usuário Relacionada:</strong> 3. Ricardo (Equipe de Higiene)
</li>
<li data-start="3285" data-end="3312">
<strong data-start="3287" data-end="3305">Tipo de Teste:</strong> Aceite
</li>
<li data-start="3313" data-end="3362">
<strong data-start="3315" data-end="3336">Técnica Aplicada:</strong> Análise de Valor de Borda
</li>
<li data-start="3363" data-end="3399">
<strong data-start="3365" data-end="3383">Pré-condições:</strong> Chamado aberto.
</li>
</ul>
<h3 data-start="3401" data-end="3421">Limites de Tempo</h3>
<ul data-start="3423" data-end="3457">
<li data-start="3423" data-end="3457">
Borda Inferior Válida: 1 segundo
</li>
</ul>
<h3 data-start="3459" data-end="3479">Cenário de Teste</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Passo | Ação do Usuário | Resultado Esperado
-- | -- | --
1 | Abrir chamado às 15:00:00. | Registro criado.
2 | Concluir às 15:00:01. | Sistema aceita a conclusão.
3 | Consultar auditoria. | Diferença registrada em 1 segundo.

</div></div>
<h3 data-start="3743" data-end="3761">Dados de Teste</h3>
<ul data-start="3763" data-end="3854">
<li data-start="3763" data-end="3799">
<strong data-start="3765" data-end="3778">Entradas:</strong> 15:00:00 → 15:00:01.
</li>
<li data-start="3800" data-end="3854">
<strong data-start="3802" data-end="3827">Resultados Esperados:</strong> Tempo positivo registrado.</li></ul><!--EndFragment-->
</body>
</html>