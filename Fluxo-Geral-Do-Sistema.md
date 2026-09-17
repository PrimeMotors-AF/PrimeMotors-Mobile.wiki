# Fluxo Geral do Sistema

## 1. Acesso

O usuário inicia o sistema e verifica se possui uma conta.

Caso não possua, realiza o cadastro.

Após o cadastro, realiza o login.

## 2. Autenticação

O sistema valida as credenciais.

Quando válidas, o usuário recebe um token JWT.

Após a autenticação, o usuário pode acessar a Home e explorar os veículos.

## 3. Consulta de veículos

O usuário pode:

- Consultar os veículos
- Filtrar por marca
- Filtrar por categoria
- Selecionar um veículo
- Consultar seus detalhes

## 4. Ações no veículo

A partir dos detalhes do veículo, o usuário pode:

- Adicionar aos favoritos
- Consultar favoritos
- Enviar uma proposta
- Agendar um test drive

## 5. Proposta

O usuário informa o valor e a mensagem.

O sistema verifica se já existe uma proposta pendente.

Caso não exista, a proposta é salva com status Pendente e exibida na Garagem.

## 6. Test Drive

O usuário informa a data e o horário.

O sistema verifica se o horário já está agendado.

Caso esteja disponível, o agendamento é salvo com status Pendente e exibido na área de Test Drives.