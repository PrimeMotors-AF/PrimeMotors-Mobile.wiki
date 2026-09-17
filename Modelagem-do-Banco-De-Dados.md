# Modelagem do Banco de Dados

## Tecnologias

O modelo de dados foi desenvolvido utilizando:

- Prisma
- MySQL

## Entidades

As principais entidades definidas são:

- User
- Car
- Brand
- Category
- Espec
- Itens
- Image
- Favorite
- Garage
- TestDrive

## Relacionamentos

| Relacionamento | Cardinalidade | Descrição |
|---|---|---|
| User — Favorite | 1:N | Um usuário pode favoritar vários carros. |
| Car — Favorite | 1:N | Um carro pode ser favoritado por vários usuários. |
| User — Garage | 1:N | Um usuário pode criar várias propostas. |
| Car — Garage | 1:N | Um carro pode receber propostas de vários usuários. |
| User — TestDrive | 1:N | Um usuário pode agendar vários test drives. |
| Car — TestDrive | 1:N | Um carro pode possuir vários agendamentos. |
| Brand — Car | 1:N | Uma marca pode possuir vários carros. |
| Category — Car | 1:N | Uma categoria pode conter vários carros. |
| Car — Image | 1:N | Um carro pode possuir várias imagens. |
| Car — Espec | 1:1 | Cada carro possui uma ficha de especificações. |
| Car — Itens | 1:1 | Cada carro possui um conjunto de itens e equipamentos. |