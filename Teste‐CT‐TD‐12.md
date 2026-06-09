<html>
<body>
<!--StartFragment--><h1 data-start="7009" data-end="7067">CT-12 - Validação Simultânea das Quatro Regras da Matriz</h1>
<ul data-start="7069" data-end="7294">
<li data-start="7069" data-end="7127">
<strong data-start="7071" data-end="7107">História de Usuário Relacionada:</strong> Sistema de Chamados
</li>
<li data-start="7128" data-end="7155">
<strong data-start="7130" data-end="7148">Tipo de Teste:</strong> Aceite
</li>
<li data-start="7156" data-end="7228">
<strong data-start="7158" data-end="7179">Técnica Aplicada:</strong> Tabela de Decisão (Cobertura Completa da Matriz)
</li>
<li data-start="7229" data-end="7294">
<strong data-start="7231" data-end="7249">Pré-condições:</strong> Painéis da Enfermagem e Higiene disponíveis.
</li>
</ul>
<h2 data-start="7296" data-end="7315">Cenário de Teste</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Passo | Ação do Usuário | Resultado Esperado
-- | -- | --
1 | Criar chamados de Dor Forte, Conforto, Limpeza e categoria inválida. | Todos os registros são processados.
2 | Consultar painel da enfermagem. | Exibe apenas Dor Forte e Conforto.
3 | Consultar painel da higiene. | Exibe apenas Limpeza.
4 | Verificar categoria inválida. | Nenhum alerta ou exibição é realizada.

</div></div>
<h2 data-start="7731" data-end="7748">Dados de Teste</h2>
<ul data-start="7750" data-end="7902" data-is-last-node="" data-is-only-node="">
<li data-start="7750" data-end="7810">
<strong data-start="7752" data-end="7765">Entradas:</strong> Dor Forte, Conforto, Limpeza e Desconhecido.
</li>
<li data-start="7811" data-end="7902" data-is-last-node="">
<strong data-start="7813" data-end="7838">Resultados Esperados:</strong> Aplicação integral das Regras 1, 2, 3 e 4 da matriz de decisão.</li></ul><!--EndFragment-->
</body>
</html>