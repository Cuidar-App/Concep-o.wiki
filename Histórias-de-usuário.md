# Histórias de Usuário e Personas – AppCuidar+

Nesta seção, definimos as personas (quem usa) e suas respectivas histórias (o que precisam e por quê), estabelecendo os critérios necessários para os testes de software.

## 1. Persona: Clara (Enfermeira da Triagem)

**Perfil:** 35 anos, trabalha no pronto-socorro há 8 anos. Lida com alta demanda de pacientes diários e precisa de sistemas rápidos, intuitivos e que não travem durante a solicitação de pedidos.

**Dores:** Perde muito tempo digitando dados repetitivos, sente-se ansiosa quando o sistema falha em salvar informações críticas e teme que erros de digitação classifiquem a prioridade do paciente de forma incorreta.

**História da Enfermeira (Foco em Precisão e Velocidade):** Como uma enfermeira da triagem (Clara), eu quero registrar os dados vitais e classificar o nível de urgência do paciente através de solicitações ágil no sistema, para que ele seja direcionado ao atendimento médico correto sem risco de perda de informações.

**Valor:** Reduz o tempo de fila na recepção e garante a segurança clínica do paciente priorizando o atendimento adequadamente.

**Critérios de Aceite (Testável):**
* O sistema deve processar com sucesso a triagem apenas se todos os campos (nome, CPF, idade, pressão arterial, temperatura, sintomas e nível de urgência) estiverem preenchidos com os formatos corretos esperados pela API[cite: 1].
* O sistema deverá bloquear o envio e retornar erro (Status 400) se for inserido texto no campo numérico de `idade`[cite: 1].
* O sistema deve permitir o cadastro de recém-nascidos, aceitando o valor "0" no campo numérico de `idade`[cite: 1].
* O sistema deverá impedir a requisição e exibir um erro de validação caso a `idade` enviada seja negativa (Ex.: "-1")[cite: 1].

## 2. Persona: Roberto (Atendente de Internação)

**Perfil:** 28 anos, muito focado em processos burocráticos. Utiliza o sistema do hospital durante todo o seu turno para cruzar dados de entrada de pacientes com a disponibilidade atual de quartos e leitos.

**Dores:** Sente-se frustrado e sobrecarregado quando o sistema permite alocar pacientes em leitos inexistentes ou não exige a justificativa de internação, causando retrabalho e advertências da equipe de auditoria hospitalar.

**História do Atendente (Foco em Integridade e Rastreabilidade):** Como um atendente de internação (Roberto), eu quero vincular o ID de um paciente a um ID de leito específico e informar o motivo, para que o painel de ocupação do hospital seja atualizado automaticamente e a auditoria tenha o registro da alocação.

**Valor:** Previne a superlotação por registros "fantasmas", evita erros de alocação de leito e mantém a documentação hospitalar íntegra.

**Critérios de Aceite (Testável):**
* O sistema deve criar a internação (Status 200) apenas ao receber identificadores (`idPaciente` e `idLeito`) que já existam previamente no banco de dados[cite: 1].
* O sistema deverá rejeitar a criação da internação (Status 404/400) caso o `idPaciente` informado não conste nos registros do hospital[cite: 1].
* O sistema deve validar a operação com sucesso mesmo que o preenchimento do campo `motivo` contenha apenas 1 caractere[cite: 1].
* O sistema deverá impedir a internação e exigir correção caso o campo `motivo` seja enviado completamente vazio (0 caracteres)[cite: 1].

## 3. Persona: Dona Marta (Paciente Recém-alta)

**Perfil:** 55 anos, acabou de passar por uma internação de 5 dias no hospital. Possui familiaridade média com smartphones, utilizando-os diariamente para aplicativos de mensagens e redes sociais básicas.

**Dores:** Deseja avaliar a equipe e agradecer o bom atendimento de alguns enfermeiros, mas não tem paciência para preencher longos formulários de papel ou questionários complexos na saída do hospital.

**História da Paciente (Foco em Feedback e Simplicidade):** Como uma paciente que acabou de receber alta (Dona Marta), eu quero selecionar uma nota e enviar um comentário curto usando o aplicativo no celular, para que a diretoria do hospital saiba rapidamente como foi a minha experiência de internação.

**Valor:** Facilita a coleta de métricas reais de satisfação e fornece dados valiosos para a melhoria contínua da administração hospitalar.

**Critérios de Aceite (Testável):**
* O sistema deve aceitar e vincular com sucesso a avaliação à internação quando for enviada a nota mínima permitida pela escala, que é o valor "1"[cite: 1].
* O sistema deve aceitar e salvar a requisição quando for enviada a nota máxima da escala de satisfação, que é o valor "5"[cite: 1].
* O sistema deverá retornar erro (Status 400) e não processar a avaliação caso seja enviada uma pontuação abaixo da escala, como o valor "0"[cite: 1].
* O sistema deverá rejeitar a operação e retornar erro (Status 400) caso seja enviada uma nota superior ao máximo permitido, como o valor "6"[cite: 1].