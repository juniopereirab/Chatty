**English** · [Português](README.pt-BR.md)

# Chatty

**A real-time support chat in Node.js + TypeScript: visitors open a ticket from a web widget and an agent answers them one-on-one over WebSockets.**

![Status: completed](https://img.shields.io/badge/status-completed-16a34a)
![Bootcamp: NLW 5 (2021)](https://img.shields.io/badge/bootcamp-NLW%205%20%C2%B7%202021-8257e5)

## Goal

I built this following Rocketseat's **Next Level Week 5** (Node.js track) in May 2021. After a plain REST API in NLW 4, the new piece here was real-time communication: a WebSocket server running next to Express, sharing the same database and service layer.

## What it does

1. `http://localhost:3333/pages/client` shows a support widget. The visitor types an email and a first message. The server creates the user (or reuses an existing one), stores which socket they're on and saves the message.
2. `http://localhost:3333/pages/admin` lists everyone waiting for help, updated live. The agent picks a visitor, the conversation history loads, and from then on the two of them chat privately; messages are routed to each other's socket id.
3. A small REST API sits alongside it:
   - `POST /settings`, `GET /settings/:username`, `PUT /settings/:username` — an agent's `chat` on/off setting
   - `POST /users`
   - `POST /messages`, `GET /messages/:id` — a user's message history

## What I learned

- Running **Socket.IO** on the same HTTP server as **Express**, and designing a small event protocol (`client_first_access`, `admin_list_all_users`, `admin_send_message`, `client_send_to_admin`, ...).
- Tracking connections in the database (`connections` table with `socket_id` and `admin_id`) so a message can be sent to one specific socket instead of broadcast.
- A **routes → controllers → services → repositories** structure, with the same services used by both HTTP controllers and socket handlers.
- **TypeORM** entities, custom repositories and migrations on SQLite.
- Serving HTML views with **EJS** and rendering messages in the browser with **Mustache** templates and **Day.js**.

## Looking back

- In `public/js/admin.js` some messages are inserted with template strings into `innerHTML`, including the visitor's email and text. A visitor could inject HTML into the agent's page. Today I'd escape it or use `textContent`.
- The `chat` setting can be created and updated through the API, but the client widget never checks it, so turning chat off doesn't actually do anything.
- `src/database/database.sqlite` is committed with test data. I'd leave it out of git and create it from the migrations.

## Stack

Node.js · TypeScript · Express · Socket.IO · TypeORM · SQLite · EJS · Mustache · Day.js

## Run locally

```bash
yarn install
yarn typeorm migration:run   # creates the SQLite tables
yarn dev                     # server on http://localhost:3333
```

Then open the visitor and agent pages side by side:

- http://localhost:3333/pages/client
- http://localhost:3333/pages/admin
