# Fluxo de Test Drive

## Fluxo

1. Usuário acessa os veículos.
2. Usuário seleciona um veículo.
3. Sistema exibe os detalhes.
4. Usuário seleciona "Agendar test drive".
5. Sistema verifica se o usuário está autenticado.
6. Usuário escolhe data e horário.
7. Usuário pode adicionar uma mensagem opcional.
8. Sistema verifica se a data e o horário são válidos.
9. Sistema verifica se o veículo existe.
10. Sistema verifica se já existe um agendamento igual.
11. Sistema registra o test drive.
12. Sistema define o status como Pendente.
13. Sistema confirma o agendamento.
14. Usuário pode consultar o agendamento posteriormente.

## Agendamento duplicado

Caso já exista um agendamento igual, o sistema exibe uma mensagem informando que o horário está reservado ou duplicado.