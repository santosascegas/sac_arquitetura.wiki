# Classes

## Classe: Agenda
Gerência todas as datas disponíveis para trajetos.

### Estrutura
| Campo         |Descrição                                      | Tipo         | Auto-inserido |
|---------------|-----------------------------------------------|--------------|:-------------:|
|id             |Número de identificação da data                | Long         | Sim           |
|date           |Data e hora para o trajeto                     | Date         | Não           |
|isAvailable    |Telefone do usuário                            | Boolean      | Sim           |

* O campo `isAvailable` tem como valor padrão o "SIM"(1), e só é alterado quando um agendamento for feito.

## Classe: Appointment
Esta classe é responsável por gerenciar os agendamentos dos usuários.

### Estrutura
| Campo         |Descrição                                      | Tipo         | Auto-inserido |
|---------------|-----------------------------------------------|--------------|:-------------:|
|id             |Número de identificação do agendamento         | Long         | Sim           |
|name           |Nome do usuário                                | String       | Não           |
|email          |Email do usuário                               | String       | Não           |
|doctorsNote    |Atestado Médico                                | Date         | Sim           |
|phone          |Telefone do usuário                            | Boolean      | Não           |
|idDocument     |RG ou CPF do usuário                           | Boolean      | Não           |
|agenda         |Data que será realizada o trajeto              | @Agenda      | Não           |

> * O símbolo `@` faz referência a outra classe.

* A classe `Appointment` tem uma relação de 1 para 1 com a classe `@Agenda`, logo, marcar um horário para o trajeto só pode ser concluído se houver uma data válida na agenda.