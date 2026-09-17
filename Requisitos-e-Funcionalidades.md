# Requisitos e Funcionalidades

## Usuários

O sistema permite que o usuário:

- Realize cadastro
- Realize login
- Receba um token JWT após autenticação
- Acesse as funcionalidades relacionadas à sua conta

## Veículos

O usuário pode:

- Consultar veículos
- Filtrar veículos por marca ou categoria
- Selecionar um veículo
- Consultar os detalhes do veículo

## Favoritos

O usuário autenticado pode:

- Adicionar um veículo aos favoritos
- Consultar seus favoritos
- Remover um veículo dos favoritos

## Propostas

O usuário pode:

- Iniciar uma proposta
- Informar um valor
- Informar uma mensagem
- Enviar a proposta
- Consultar a proposta na Garagem
- Editar ou excluir propostas

O sistema verifica se já existe uma proposta pendente antes de criar uma nova.

## Test Drive

O usuário pode:

- Selecionar um veículo
- Solicitar um test drive
- Informar data e horário
- Adicionar uma mensagem opcional
- Consultar posteriormente o agendamento

O sistema verifica a existência de agendamento duplicado e registra o test drive com status Pendente.
