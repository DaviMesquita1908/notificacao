# API de Notificações

## Sobre o Projeto

Esta API é responsável pelo envio de notificações por e-mail dentro do sistema de gerenciamento e agendamento de tarefas. Desenvolvida com Java e Spring Boot, utiliza Spring Mail para integração com serviços de envio de e-mails e Thymeleaf para a elaboração de modelos de mensagens.

Sua implementação permite incorporar a comunicação por e-mail à solução, complementando as funcionalidades oferecidas pelas demais aplicações do sistema.

```mermaid
flowchart TD
    A[Cliente / Frontend] --> B[BFF]

    B --> C[API de Usuários]
    B --> D[API de Agendamento de Tarefas]
    B --> E[API de Notificações]

    C --> F[(PostgreSQL)]
    D --> G[(MongoDB)]
    E --> H[Envio de E-mails]
```

## Tecnologias Utilizadas

- Java
- Spring Boot
- Spring Web
- Spring Mail
- Thymeleaf

## Arquitetura e Repositórios Relacionados

Esta aplicação integra uma solução backend composta por três APIs independentes e uma aplicação BFF (Backend for Frontend), responsável por intermediar a comunicação entre o cliente e os serviços.

- **API de Notificações:** responsável pelo envio de notificações por e-mail.
- **API de Agendamento de Tarefas:** responsável pela criação e gerenciamento de tarefas.
- **API de Usuários:** responsável pelo gerenciamento de usuários.
- **BFF:** centraliza e intermedeia a comunicação entre o cliente e os serviços.

### Outros repositórios do sistema

- [API de Agendamento de Tarefas](https://github.com/DaviMesquita1908/agendador-tarefas)
- [API de Usuários](https://github.com/DaviMesquita1908/usuario)
- [BFF do Agendador](https://github.com/DaviMesquita1908/bff-agendador-tarefas)

**Repositório principal:** [API de Notificações](https://github.com/DaviMesquita1908/notificacao)
