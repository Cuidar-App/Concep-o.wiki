<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Histórias de Usuário e Personas – AppCuidar+</h1>
<p>Nesta seção, definimos as personas (quem usam) e suas respectivas histórias (o que precisam e por quê), estabelecendo os critérios necessários para os testes de software. As personas foram definidas com foco no público idoso, principal usuário do ambiente de internação hospitalar.</p>
<hr>
<h2>1. Persona: Dona Clara (Enfermeira da Triagem)</h2>
<p><strong>Perfil:</strong> 62 anos, trabalha no pronto-socorro há 8 anos. Lida com alta demanda de pacientes diários e precisa de sistemas rápidos, intuitivos e que não travem durante a solicitação de pedidos.</p>
<p><strong>Dores:</strong> Perde muito tempo escrevendo dados repetitivos, sente-se ansiosa quando o sistema falha ao salvar informações críticas e teme que erros de digitação classifiquem a prioridade do paciente de forma incorreta.</p>
<p><strong>História da Enfermeira (Foco em Precisão e Velocidade):</strong>
Como uma enfermeira da triagem (Dona Clara), eu quero registrar os dados específicos e classificar o nível de urgência do paciente através de atenção ágil no sistema, para que ele seja direcionado ao atendimento médico correto sem risco de perda de informações.</p>
<p><strong>Valor:</strong> Reduz o tempo de fila na recepção e garante a segurança clínica do paciente priorizando o atendimento prioritário.</p>
<hr>
<h3>Critérios de Aceite (Testável)</h3>
<ul>
<li>O sistema deve processar com sucesso o rastreamento apenas se todos os campos obrigatórios (<code>nome</code>, <code>CPF</code>, <code>idade</code>, <code>pressão arterial</code>, <code>temperatura</code>, <code>sintomas</code> e <code>nível de urgência</code>) estiverem preenchidos com os formatos corretos esperados pela API.</li>
<li>O sistema deverá bloquear o envio e retornar erro (<code>Status 400</code>) se for digitado texto no campo numérico de <code>idade</code>.</li>
<li>O sistema deve permitir o cadastro de recém-nascidos, aceitando o valor <code>0</code> no campo numérico de <code>idade</code>.</li>
<li>O sistema deverá impedir a requisição e exibir um erro de validação caso o campo <code>idade</code> receba um valor negativo (Ex.: <code>"-1"</code>).</li>
</ul>
<blockquote>
</blockquote>
<hr>
<h2>2. Persona: Seu Roberto (Atendente de Internação)</h2>
<p><strong>Perfil:</strong> 65 anos, muito focado em processos burocráticos. Utiliza o sistema do hospital durante todo o seu turno para cruzar dados de entrada de pacientes com a disponibilidade atual de quartos e leitos.</p>
<p><strong>Dores:</strong> Sente-se frustrado e sobrecarregado quando o sistema permite alocar pacientes em leitos inexistentes ou não exige uma justificativa de internação, causando retrabalho e advertências da equipe de auditoria hospitalar.</p>
<p><strong>História do Atendente (Foco em Integridade e Rastreabilidade):</strong>
Como um atendente de internação (Seu Roberto), eu quero vincular o ID de um paciente a um ID de leito específico e informar o motivo, para que o painel de ocupação do hospital seja atualizado automaticamente e os auditórios tenham o registro da alocação.</p>
<p><strong>Valor:</strong> Previne a superlotação por registros "fantasmas", evita erros de alocação de leito e mantém a documentação hospitalar íntegra.</p>
<hr>
<h3>Critérios de Aceite (Testável)</h3>
<ul>
<li>O sistema deve criar a internação (<code>Status 200</code>) apenas ao receber identificadores (<code>idPaciente</code> e <code>idLeito</code>) que já existiam anteriormente no banco de dados.</li>
<li>O sistema deverá rejeitar a criação da internação (<code>Status 404/400</code>) caso o <code>idPaciente</code> informado não conste nos registros do hospital.</li>
<li>O sistema deve validar a operação com sucesso mesmo que o preenchimento do campo <code>motivo</code> contenha apenas 1 caractere.</li>
<li>O sistema deverá impedir a internação e exigir correção caso o campo <code>motivo</code> seja enviado completamente vazio (0 caracteres).</li>
</ul>
<blockquote>
</blockquote>
<hr>
<h2>3. Persona: Dona Marta (Paciente Recém-alta)</h2>
<p><strong>Perfil:</strong> 72 anos, acabou de passar por uma internação de 5 dias no hospital. Possui familiaridade básica com smartphones, utilizando-os diariamente para aplicativos de mensagens e redes sociais básicas.</p>
<p><strong>Dores:</strong> Deseja avaliar a equipe e agradecer o bom atendimento de alguns enfermeiros, mas não tem paciência para preencher longos formulários de papel ou questionários complexos na saída do hospital.</p>
<p><strong>História da Paciente (Foco em Feedback e Simplicidade):</strong>
Como uma paciente que acabou de receber alta (Dona Marta), eu quero selecionar uma nota e enviar um comentário curto usando o aplicativo no celular, para que a diretoria do hospital saiba rapidamente como foi a minha experiência de internação.</p>
<p><strong>Valor:</strong> Facilita a coleta de avaliações reais de satisfação e fornece dados valiosos para a melhoria contínua da administração hospitalar.</p>
<hr>
<h3>Critérios de Aceite (Testável)</h3>
<ul>
<li>O sistema deve aceitar e vincular com sucesso a avaliação à internação quando for enviada a nota mínima permitida pela escala, que é o valor <code>1</code>.</li>
<li>O sistema deve aceitar e salvar a requisição quando for enviada a nota máxima da escala de satisfação, que é o valor <code>5</code>.</li>
<li>O sistema deverá retornar erro (<code>Status 400</code>) e não analisar a avaliação caso seja enviada uma pontuação abaixo da escala, como o valor <code>0</code>.</li>
<li>O sistema deverá cancelar a operação e retornar erro (<code>Status 400</code>) caso seja enviada uma nota superior ao máximo permitido, como o valor <code>6</code>.</li>
</ul>
<blockquote>
</blockquote>
<hr>