
# SENAI
### CURSO: Dev 2B
 
### PROJETO DE SISTEMA
### SALÃO DE BELEZA DIGITAL
 
 
### Nome do Aluno: Lana Fabbo de Melo
### Professor: Leonardo Gomes Garcia                             
### Anderson Roberto Mendes Gomes
                                                                            

 

 

#### Presidente Prudente – SP
#### 28/04/2026
 

## SUMÁRIO
 
## 1. Introdução .................................................... 1 
## 2. Visão Geral do Sistema ......................................... 2 
## 3. Matriz de Requisitos Funcionais ............................... 3 
## 4. Detalhamento dos Requisitos ................................... 4 
## 5. Requisitos Não Funcionais ..................................... 6 
## 6. Casos de Uso ................................................. 7 
## 7. Histórias de Usuário ......................................... 8 
## 8. Fluxograma .................................................... 9 
## 9. Considerações Finais .......................................... 10 


 
# _*1. Apresentação do Contexto*_
 

O sistema “Salão de Beleza Digital” tem como objetivo facilitar o agendamento de serviços estéticos, permitindo que clientes marquem horários online e que administradores gerenciem atendimentos, serviços e usuários.

 

Atualmente, muitos salões utilizam métodos manuais (telefone ou agenda física), o que pode gerar erros, conflitos de horário e dificuldade de organização. O sistema proposto resolve esses problemas com uma plataforma digital integrada.

 

# _*2. Definição do Escopo*_
 

*O sistema permitirá:*

 

Cadastro e login de usuários

Visualização de serviços (corte, manicure, maquiagem, etc.)

Agendamento de horários

Cancelamento de agendamentos

Gestão de serviços (admin)

Gestão de usuários (admin)

 

*Fora do escopo:*

 

Pagamento online (opcional)

Integração com sistemas externos complexos

 

# _*3. Requisitos Funcionais*_


RF-001: Sistema deve permitir cadastro de usuários

RF-002: Sistema deve permitir login de usuários

RF-003: Sistema deve permitir agendamento de serviços

RF-004: Sistema deve permitir cancelamento de agendamentos

RF-005: Sistema deve permitir gerenciamento de serviços

RF-006: Sistema deve permitir gerenciamento de usuários

 

 # _*4. Histórias de Usuário*_
 

HU-01: Como cliente, quero me cadastrar para usar o sistema

HU-02: Como cliente, quero fazer login para acessar minha conta

HU-03: Como cliente, quero agendar um serviço para ser atendido

HU-04: Como cliente, quero cancelar um agendamento

HU-05: Como administrador, quero gerenciar serviços

HU-06: Como administrador, quero gerenciar usuários

 

#  _*5. Kanban – Projeto ( Planner )*_
 

_Pendência:_

 

Planejamento do sistema

Definição de requisitos

Criação do banco de dados

 


_Fazendo:_

 

Desenvolvimento da API

Desenvolvimento do front-end

 

 

_Feito:_

 

(preencher conforme progresso)

 

# _*6. Kanban – Técnico*_
 

_Pendência:_

 

Configurar Node.js

Criar banco de dados

Criar estrutura MVC

 

_Fazendo:_

 

Desenvolvimento das rotas

Integração com banco

 

_Feito:_

 

(preencher depois)

 

 

# _*7. Casos de Uso*_
- _Caso de Uso: Agendar Serviço_

Ator: Cliente
Descrição: Cliente realiza o agendamento de um serviço disponível no salão
Pré-condição:
O cliente deve estar cadastrado e logado no sistema
Fluxo Principal (Caminho Feliz):
Cliente acessa o sistema
Cliente realiza login
Cliente acessa a área de serviços
Cliente escolhe o serviço desejado
Cliente seleciona a data
Cliente seleciona um horário disponível
Cliente confirma o agendamento
Sistema registra o agendamento no banco de dados
Sistema exibe mensagem de confirmação
Fluxos Alternativos:
FA-01 (Usuário não logado):
O sistema solicita que o usuário faça login
FA-02 (Horário indisponível):
O sistema informa que o horário já está ocupado e solicita outro
FA-03 (Cancelamento):
O cliente pode cancelar antes da confirmação
Pós-condição:
O agendamento é salvo com sucesso no sistema
 

- _Caso de Uso: Cancelar Agendamento_

Ator: Cliente
Descrição: Permite ao cliente cancelar um agendamento existente
Fluxo Principal:
Cliente acessa sua lista de agendamentos
Seleciona um agendamento
Clica em “Cancelar”
Sistema solicita confirmação
Cliente confirma
Sistema remove o agendamento
 

- _Caso de Uso: Gerenciar Serviços_

Ator: Administrador
Descrição: Permite cadastrar, editar e excluir serviços
Fluxo Principal:
Administrador acessa o sistema
Acessa painel administrativo
Seleciona “Serviços”
Adiciona, edita ou remove serviços
Sistema salva alterações
 

# _*8. Descrição dos Requisitos Funcionais*_
- RF-001: Cadastro de Usuário

O sistema deve permitir que novos usuários se cadastrem informando nome, e-mail e senha.

 

- RF-002: Login de Usuário

O sistema deve permitir que usuários cadastrados realizem login utilizando e-mail e senha válidos.

 

- RF-003: Agendamento de Serviços

O sistema deve permitir que o cliente selecione um serviço, escolha data e horário disponíveis e confirme o agendamento.

 

- RF-004: Cancelamento de Agendamento

O sistema deve permitir que o cliente cancele um agendamento previamente realizado.

 

- RF-005: Gestão de Serviços

O sistema deve permitir que administradores cadastrem, editem e removam serviços oferecidos pelo salão.

 

- RF-006: Gestão de Usuários

O sistema deve permitir que administradores visualizem, editem ou removam usuários do sistema.

 

 

# _*9. Descrição dos Requisitos de Sistema*_
 

O sistema deve ser desenvolvido em Node.js

Deve utilizar banco de dados relacional

Deve possuir interface web e mobile

Deve seguir padrão MVC (web) e MVVM (mobile)

 

# _*10. Fluxograma (descrição)*_
 

Fluxo:

 

Usuário acessa sistema

Faz login ou cadastro

Escolhe serviço

Seleciona horário

Confirma agendamento

Sistema salva no banco

Exibe confirmação
