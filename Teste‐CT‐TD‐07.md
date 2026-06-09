<html>
<body>
<!--StartFragment--><h1 data-start="3421" data-end="3473">CT-07 - Tratamento de Tipo de Chamado Desconhecido</h1>
<ul data-start="3475" data-end="3672">
<li data-start="3475" data-end="3533">
<strong data-start="3477" data-end="3513">História de Usuário Relacionada:</strong> Sistema de Chamados
</li>
<li data-start="3534" data-end="3572">
<strong data-start="3536" data-end="3554">Tipo de Teste:</strong> Controle de Falha
</li>
<li data-start="3573" data-end="3624">
<strong data-start="3575" data-end="3596">Técnica Aplicada:</strong> Tabela de Decisão (Regra 4)
</li>
<li data-start="3625" data-end="3672">
<strong data-start="3627" data-end="3645">Pré-condições:</strong> Sistema operacional ativo.
</li>
</ul>
<h2 data-start="3674" data-end="3693">Cenário de Teste</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Passo | Ação do Usuário | Resultado Esperado
-- | -- | --
1 | Enviar requisição contendo categoria inexistente. | Sistema recebe a solicitação.
2 | Verificar painel operacional. | Nenhum chamado é exibido.
3 | Verificar alertas. | Nenhum alerta visual ou vibração é acionado.

</div></div>
<h2 data-start="4007" data-end="4024">Dados de Teste</h2>
<ul data-start="4026" data-end="4116">
<li data-start="4026" data-end="4066">
<strong data-start="4028" data-end="4041">Entradas:</strong> Tipo_Chamado = "ABC123".
</li>
<li data-start="4067" data-end="4116">
<strong data-start="4069" data-end="4094">Resultados Esperados:</strong> Aplicação da Regra 4.</li></ul><!--EndFragment-->
</body>
</html>