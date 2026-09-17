# Fluxo de Propostas

## Fluxo

1. Usuário seleciona "Iniciar proposta".
2. Sistema abre o formulário.
3. Usuário informa o valor e a mensagem.
4. Sistema envia `POST /garage/proposals`.
5. Middleware valida o token JWT.
6. Usuário autenticado encaminha a requisição.
7. Sistema verifica se existe uma proposta pendente.

## Proposta já existente

Caso já exista uma proposta pendente:

- Sistema retorna HTTP 409.
- A aplicação exibe o erro ao usuário.

## Proposta inexistente

Caso não exista uma proposta pendente:

- Sistema cria a proposta.
- Sistema retorna HTTP 201.
- Aplicação confirma o envio.
- A proposta é criada.