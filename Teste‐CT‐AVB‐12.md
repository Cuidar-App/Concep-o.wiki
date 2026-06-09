<html>
<body>
<!--StartFragment--><h2 data-start="6834" data-end="6923">CT-12 - Transição Imediata para Concluído sem Estado Intermediário (Controle de Falha)</h2>
<ul data-start="6925" data-end="7073">
<li data-start="6925" data-end="6984">
<strong data-start="6927" data-end="6963">História de Usuário Relacionada:</strong> RN03 – Ciclo de Vida
</li>
<li data-start="6985" data-end="7023">
<strong data-start="6987" data-end="7005">Tipo de Teste:</strong> Controle de Falha
</li>
<li data-start="7024" data-end="7073">
<strong data-start="7026" data-end="7047">Técnica Aplicada:</strong> Análise de Valor de Borda
</li>
</ul>
<h3 data-start="7075" data-end="7105">Limites de Estados Válidos</h3>
<ul data-start="7107" data-end="7148">
<li data-start="7107" data-end="7148">
Aguardando → Em Atendimento → Concluído
</li>
</ul>
<h3 data-start="7150" data-end="7170">Cenário de Teste</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Passo | Ação do Usuário | Resultado Esperado
-- | -- | --
1 | Criar chamado com status "Aguardando". | Registro criado.
2 | Tentar alterar diretamente para "Concluído". | Sistema bloqueia a transição.
3 | Consultar status. | Chamado permanece em estado válido.

</div></div>
<h3 data-start="7469" data-end="7487">Dados de Teste</h3>
<ul data-start="7489" data-end="7635">
<li data-start="7489" data-end="7528">
<strong data-start="7491" data-end="7504">Entradas:</strong> Aguardando → Concluído.
</li>
<li data-start="7529" data-end="7635">
<strong data-start="7531" data-end="7556">Resultados Esperados:</strong> Rejeição da tentativa de salto de borda.</li></ul><!--EndFragment-->
</body>
</html>