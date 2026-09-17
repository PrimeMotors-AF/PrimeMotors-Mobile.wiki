# Fluxo de Favoritos

## Fluxo

1. Usuário navega pela lista de veículos.
2. Usuário clica no ícone de Favoritar.
3. Sistema verifica se o usuário está autenticado.
4. Caso não esteja autenticado, o sistema redireciona para o Login.
5. Sistema verifica se o veículo já está nos favoritos.

### Veículo já favoritado

Caso o veículo já esteja nos favoritos:

1. Usuário confirma a remoção.
2. Sistema remove o veículo dos favoritos.
3. Sistema atualiza a interface para o estado desmarcado.

### Veículo ainda não favoritado

Caso o veículo ainda não esteja nos favoritos:

1. Sistema verifica se o veículo ainda existe.
2. Caso o veículo esteja indisponível, exibe uma mensagem.
3. Sistema vincula o veículo ao usuário.
4. Sistema atualiza a interface com o ícone destacado.