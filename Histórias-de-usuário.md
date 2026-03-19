# Histórias de Usuário e Personas – AppCuidar+

Nesta seção, definimos as personas (quem usa) e suas respectivas histórias (o que precisam e por quê), estabelecendo os critérios necessários para os testes de software.

# 1. Persona: Sr. Joaquim (Paciente Idoso)
Perfil: 72 anos, em recuperação pós-cirúrgica, possui dificuldade de locomoção, mas utiliza smartphone para falar com a família.

Dores: Sente-se ansioso por não saber quando será atendido e tem receio de "atrapalhar" a enfermagem com dúvidas simples.

História do Paciente (Foco em Autonomia e Redução de Ansiedade): Como um paciente internado (Sr. Joaquim), eu quero selecionar o motivo da minha assistência (ex.: dor, higiene ou conforto) através de ícones simples em um dispositivo móvel, para que eu receba o atendimento correto sem precisar esperar que um enfermeiro venha apenas para perguntar o que eu preciso.

Valor: Reduz o tempo de triagem e dá visibilidade ao status do atendimento para o paciente.

Critérios de Aceite (Testável):

* O sistema deve exibir pelo menos 4 categorias de botões grandes com ícones e texto.

* Ao clicar, o sistema deverá exibir uma mensagem confirmando: "Solicitação enviada com sucesso".

* O paciente deve conseguir visualizar o status atual: "Aguardando", "Em atendimento" ou "Concluído".

# 2. Persona: Enfª. Cláudia (Enfermagem de Plantão)
Perfil: 35 anos, lida com alta carga de trabalho e múltiplos pacientes simultâneos.

Dores: Sofre com o excesso de alarmes sonoros irrelevantes que interrompem procedimentos clínicos críticos.

História da Enfermagem (Foco em Priorização e Foco Clínico): Como enfermeira de plantão (Cláudia), eu quero receber notificações categorizadas por cores (Vermelho para Urgência, Azul para Conforto) no dispositivo na área hospitalar, para que eu possa priorizar casos críticos e ignorar chamados que não são de competência da enfermagem.

Valor: Evita a fadiga de alarmes e otimiza o ritmo da equipe técnica.

Critérios de Aceite (Testável):

* Chamados de "Dor Forte" (Urgência) devem disparar um alerta visual vermelho e vibração contínua.

* A enfermeira deve conseguir dar o "Aceite" no chamado com apenas um toque na tela.

* RN01: Chamados de "Limpeza" não devem aparecer na lista da enfermagem.

# 3. Persona: Ricardo (Equipe de Apoio e Higiene)
Perfil: 40 anos, responsável pela logística de limpeza dos leitos.

Dores: Depende de o enfermeiro ligar ou passar o rádio para saber que um leito precisa de limpeza, gerando atrasos.

História da Equipe de Apoio (Foco em Descentralização): Como colaborador da equipe de Higiene/Limpeza (Ricardo), eu quero visualizar no meu painel apenas as comunicações de higienização de leito enviadas pelos pacientes, para que eu possa atender a demanda diretamente sem depender de intermediação da enfermagem.

Valor: Desafoga o posto de enfermagem e agiliza a rotina operacional de limpeza.

Critérios de Aceite (Testável):

* O sistema deve listar o número do leito e a hora exata da solicitação.

* O colaborador deve poder marcar o chamado como "Concluído" no app.

* O tempo de atendimento (abertura até a conclusão) deve ser registrado automaticamente no banco de dados para auditoria.