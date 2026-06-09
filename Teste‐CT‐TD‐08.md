<html>
<body>
<!--StartFragment--><h1 data-start="4123" data-end="4172">CT-09 - Ausência de Alerta para Dados Inválidos</h1>
<ul data-start="4174" data-end="4370">
<li data-start="4174" data-end="4226">
<strong data-start="4176" data-end="4212">História de Usuário Relacionada:</strong> Enfª. Cláudia
</li>
<li data-start="4227" data-end="4265">
<strong data-start="4229" data-end="4247">Tipo de Teste:</strong> Controle de Falha
</li>
<li data-start="4266" data-end="4317">
<strong data-start="4268" data-end="4289">Técnica Aplicada:</strong> Tabela de Decisão (Regra 4)
</li>
<li data-start="4318" data-end="4370">
<strong data-start="4320" data-end="4338">Pré-condições:</strong> Aplicativo da enfermagem ativo.
</li>
</ul>
<h2 data-start="4372" data-end="4391">Cenário de Teste</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Passo | Ação do Usuário | Resultado Esperado
-- | -- | --
1 | Simular recebimento de categoria inválida. | Requisição processada pelo sistema.
2 | Observar a interface da enfermagem. | Nenhuma notificação é exibida.
3 | Verificar vibração do dispositivo. | Não ocorre vibração.

</div></div>
<h2 data-start="4707" data-end="4724">Dados de Teste</h2>
<ul data-start="4726" data-end="4812">
<li data-start="4726" data-end="4762">
<strong data-start="4728" data-end="4741">Entradas:</strong> Tipo_Chamado = NULL.
</li>
<li data-start="4763" data-end="4812">
<strong data-start="4765" data-end="4790">Resultados Esperados:</strong> Nenhum alerta gerado.</li></ul><!--EndFragment-->
</body>
</html>