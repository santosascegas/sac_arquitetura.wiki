Na primeira página o usuário irá escolher a melhor data disponível para ele:

![Tela das Escolha de datas](https://raw.githubusercontent.com/santosascegas/sac_arquitetura/main/images/mobile/agendamento.png "Página onde o usuário escolhe a melhor data para fazer o trajeto.")

Será no Menu _Agendar_ onde os usuários conseguirão de fato marcar uma Data para realizar o Passeio. Esse Menu é o mais completo e interativo do Sistema, onde o usuário conseguirá:

1. _Preencher um Formulário para Cadastro dentro da Plataforma_
 O Formulário contém os Campos: Nome Completo, E-mail, Número do RG e Telefone

![Formulário de Cadastro](https://raw.githubusercontent.com/santosascegas/sac_arquitetura/main/images/mobile/agendamento_cadastro.png "Página onde o usuário preenche os dados dele.")

2. _Responder uma Pesquisa referente a Saúde do Participante_
O Formulário de pesquisa é formado por 8 (oito) Perguntas e caso o usuário responda qualquer uma delas com "Sim" significa que no dia do Passeio, para realizar o Trajeto, será necessário a apresentação de um Atestado Médico permitindo que o Participante realize o Trajeto. Exemplo de Pergunta a ser feita no Questionário: 

![Questionário](https://raw.githubusercontent.com/santosascegas/sac_arquitetura/main/images/mobile/agendamento_questionario.png "Página onde o usuário responde questões de saúde.")

3. _Consentimento de Participação_
Como toda finalização de Cadastro de Sistema, a Aplicação do Santos às Cegas desenvolveu uma tela de _Consentimento de Participação_ onde o usuário irá concordar com os Termos do Projeto, como por exemplo:

![Consentimento](https://raw.githubusercontent.com/santosascegas/sac_arquitetura/main/images/mobile/agendamento_questionario_finalizar.png "Página onde tem o consentimento de participação.")

O usuário realizando todo o Preenchimento do Primeiro Formulário, Respondendo as 8 Questões referente à sua Saúde e concordando com os Termos de Participação do Projeto, ele irá clicar em "Finalizar" conforme a imagem acima demonstra. Assim que essa ação for realizada temos dois cenários possíveis:

1. _Sucesso_
1.1 O Sistema realiza um envio de E-mail Automático com a Confirmação do Passeio para o endereço de e-mail que o Usuário preencheu no primeiro formulário com todos as informações de seu trajeto/passeio, local de encontro, horários e mais algumas outras informações.
1.2 O Sistema realiza o um Envio de E-mail Automático para o CEO da Empresa alertando-o que o participante em questão fez a sua inscrição para realizar o Trajeto. Nesse e-mail irá conter todas as informações preenchidas pelo o Usuário e  informará também ao CEO se o Usuário precisará ou não de Assistência Médica no dia do Passeio.
![Marcar Trajeto](https://raw.githubusercontent.com/santosascegas/sac_arquitetura/main/images/mobile/agendamento_sucesso.png "Página que o usuário é redirecionado caso o sistema consiga marcar o trajeto.")

2. _Falha_
2.1 Caso dê Falha ao finalizar a Conclusão de Agendamento, por algum motivo sistêmico ou preenchimento de informações incorretas, o Sistema irá alertar na tela do Usuário "cuspindo" a seguinte informação:

![Marcar Trajeto Erro](https://raw.githubusercontent.com/santosascegas/sac_arquitetura/main/images/mobile/agendamento_erro.png "Página que o usuário é redirecionado caso o sistema não consiga marcar o trajeto.")

No caso de Sucesso, assim que o usuário finalizar o seu cadastro e realizar o agendamento do Passeio ele será redirecionado para a tela inicial.