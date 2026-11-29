[English](README.md) · **Português**

# Chatty

**Chat de atendimento em tempo real em Node.js + TypeScript: o visitante abre um atendimento por um widget na página e um atendente responde a ele individualmente via WebSockets.**

![Status: concluído](https://img.shields.io/badge/status-conclu%C3%ADdo-16a34a)
![Bootcamp: NLW 5 (2021)](https://img.shields.io/badge/bootcamp-NLW%205%20%C2%B7%202021-8257e5)

## Objetivo

Desenvolvi este projeto acompanhando a **Next Level Week 5** da Rocketseat (trilha de Node.js) em maio de 2021. Depois de uma API REST simples na NLW 4, a novidade aqui foi a comunicação em tempo real: um servidor WebSocket rodando junto com o Express, compartilhando o mesmo banco e a mesma camada de serviços.

## O que faz

1. `http://localhost:3333/pages/client` mostra um widget de suporte. O visitante informa o e-mail e uma primeira mensagem. O servidor cria o usuário (ou reaproveita um existente), guarda em qual socket ele está e salva a mensagem.
2. `http://localhost:3333/pages/admin` lista, ao vivo, todos que estão aguardando atendimento. O atendente escolhe um visitante, o histórico da conversa é carregado e, a partir daí, os dois conversam em particular; as mensagens são enviadas direto para o socket id de cada um.
3. Uma pequena API REST fica ao lado:
   - `POST /settings`, `GET /settings/:username`, `PUT /settings/:username` — configuração `chat` (ligado/desligado) de um atendente
   - `POST /users`
   - `POST /messages`, `GET /messages/:id` — histórico de mensagens de um usuário

## O que aprendi

- Rodar o **Socket.IO** no mesmo servidor HTTP do **Express** e montar um pequeno protocolo de eventos (`client_first_access`, `admin_list_all_users`, `admin_send_message`, `client_send_to_admin`, ...).
- Registrar as conexões no banco (tabela `connections` com `socket_id` e `admin_id`) para mandar uma mensagem a um socket específico em vez de fazer broadcast.
- Uma estrutura **rotas → controllers → serviços → repositórios**, com os mesmos serviços usados pelos controllers HTTP e pelos handlers de socket.
- Entidades, repositórios customizados e migrations com **TypeORM** sobre SQLite.
- Servir páginas HTML com **EJS** e renderizar as mensagens no navegador com templates **Mustache** e **Day.js**.

## Olhando para trás

- Em `public/js/admin.js`, algumas mensagens são inseridas no `innerHTML` com template strings, incluindo o e-mail e o texto do visitante. Um visitante conseguiria injetar HTML na página do atendente. Hoje eu escaparia esse conteúdo ou usaria `textContent`.
- A configuração `chat` pode ser criada e alterada pela API, mas o widget do cliente nunca a consulta; desligar o chat, na prática, não faz nada.
- O `src/database/database.sqlite` foi versionado com dados de teste. Eu deixaria o arquivo fora do git e o criaria a partir das migrations.

## Stack

Node.js · TypeScript · Express · Socket.IO · TypeORM · SQLite · EJS · Mustache · Day.js

## Rodando localmente

```bash
yarn install
yarn typeorm migration:run   # cria as tabelas do SQLite
yarn dev                     # servidor em http://localhost:3333
```

Depois abra as páginas do visitante e do atendente lado a lado:

- http://localhost:3333/pages/client
- http://localhost:3333/pages/admin
