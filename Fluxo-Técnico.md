## Fluxo técnico

O processo envolve:

- Detalhes do veículo
- Modal de test drive
- Middleware JWT
- TestDriveController
- Prisma/MySQL

A requisição é enviada para:

`POST /test-drives`

O middleware valida o token antes do processamento.

O sistema verifica agendamento duplicado.

Quando disponível, o test drive é criado e retorna HTTP 201.