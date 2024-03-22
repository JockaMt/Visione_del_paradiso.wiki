# Documentação do Projeto API VDP

## Introdução
API VDP é um projeto que fornece uma interface para gerenciar clientes, quartos, eventos e serviços em um sistema de hospedagem. Ele utiliza Flask como framework web e SQLAlchemy para interagir com o banco de dados.

## Classes

### `Client`
Representa um cliente no sistema.

#### Atributos
- `id`: Identificador único do cliente.
- `email`: Endereço de e-mail do cliente.
- `encrypted_password`: Senha criptografada do cliente.
- `name`: Nome do cliente.
- `sex`: Sexo do cliente.
- `age`: Idade do cliente.
- `phone`: Número de telefone do cliente.
- `admin`: Indica se o cliente é um administrador ou não.

### `Room`
Representa um quarto disponível para reserva.

#### Atributos
- `id`: Identificador único do quarto.
- `client_id`: ID do cliente que reservou o quarto (se aplicável).
- Outros atributos não especificados no código fornecido.

### `Event`
Representa um evento disponível para participação.

#### Atributos
- `id`: Identificador único do evento.
- Outros atributos não especificados no código fornecido.

### `Service`
Representa um serviço disponível para reserva.

#### Atributos
- `id`: Identificador único do serviço.
- Outros atributos não especificados no código fornecido.

### `Client_event`
Relacionamento entre clientes e eventos.

#### Atributos
- `event_id`: ID do evento.
- `client_id`: ID do cliente.

### `Client_service`
Relacionamento entre clientes e serviços.

#### Atributos
- `service_id`: ID do serviço.
- `client_id`: ID do cliente.

## Funções

### `go_home(message=None)`
Redireciona o usuário para a página inicial, opcionalmente exibindo uma mensagem.

### `home_page()`
Rota para a página inicial, exibindo informações sobre um quarto em destaque.

### `login_page(app)`
Rota para a página de login, permitindo que os usuários façam login no sistema.

### `register_page(app)`
Rota para a página de registro, permitindo que novos usuários se cadastrem no sistema.

### `edit_profile_page()`
Rota para a página de edição de perfil, permitindo que os usuários atualizem suas informações pessoais.

### `profile_page()`
Rota para a página de perfil do usuário, exibindo informações sobre o cliente logado.

### `rooms_page()`
Rota para a página de visualização de quartos disponíveis.

### `my_rooms_page()`
Rota para a página de visualização de quartos reservados pelo cliente logado.

### `events_page()`
Rota para a página de visualização de eventos disponíveis.

### `my_events_page()`
Rota para a página de visualização de eventos nos quais o cliente logado está inscrito.

### `services_page()`
Rota para a página de visualização de serviços disponíveis.

### `my_services_page()`
Rota para a página de visualização de serviços reservados pelo cliente logado.

### `support_page()`
Rota para a página de suporte.

### `catalog_item(class_id, class_name)`
Rota para visualizar detalhes e realizar ações em itens do catálogo, como quartos, eventos e serviços.

### `logout_page()`
Rota para realizar logout do sistema.

### `remove_account_action()`
Rota para remover a conta do cliente do sistema.

## Conclusão
Esta documentação fornece uma visão geral das classes e funções principais do projeto API VDP. Para informações mais detalhadas sobre parâmetros, comportamentos e casos de uso específicos, consulte a implementação do código-fonte.
