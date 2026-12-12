# crm_frontend

Web app for **[CRM-AI](https://github.com/GabrielMr10/CRM-AI)**, a multi-tenant CRM with a FastAPI backend. It covers leads, a sales pipeline, WhatsApp conversations, appointments and the AI agent settings. The interface is in Portuguese (Brazil).

## Stack

- **Vue 3** (`<script setup>`) with **TypeScript**
- **Vite** for development and builds
- **Pinia** for state (auth, UI, users, WebSocket)
- **Vue Router** with a login guard
- **Tailwind CSS 4**
- **Axios** for the REST API
- FullCalendar (calendar), vuedraggable (Kanban), lucide icons, date-fns, emoji-mart and maska (input masks)

## Screens

| Route | Screen |
|---|---|
| `/login`, `/register` | Login and sign-up (sign-up creates the company and its owner account) |
| `/` | Dashboard (layout only for now; see Known issues) |
| `/leads`, `/leads/:id` | Lead list with filters, lead form and lead detail |
| `/pipeline` | Kanban board of deals by stage, with drag and drop |
| `/conversations` | WhatsApp inbox: conversation list, chat window with emoji picker, live updates over WebSocket, and a per-conversation switch for the bot |
| `/ai-agent` | AI agent settings and on/off switch |
| `/calendar` | Appointment calendar with create, confirm, cancel, complete and no-show |
| `/users` | Team members: create, edit, activate and deactivate |
| `/settings`, `/settings/profile` | Settings and profile, including password change |
| `/settings/whatsapp` | Connect a WhatsApp number by QR code and see the connection status |

Routes other than login and sign-up require a session. The API client sends the access token on every request and refreshes it once when the API answers 401.

## Getting started

Requirements: Node.js and npm, plus the [CRM-AI](https://github.com/GabrielMr10/CRM-AI) API running.

```bash
git clone https://github.com/GabrielMr10/crm_frontend.git
cd crm_frontend
npm install
npm run dev
```

The dev server runs on `http://localhost:3000`.

Other scripts:

- `npm run build`: type-check with `vue-tsc` and build to `dist/`
- `npm run preview`: serve the production build locally

## Configuration

| Variable | Used for | Default |
|---|---|---|
| `VITE_API_BASE_URL` | REST API base URL | `http://localhost:8000/api/v1` |
| `VITE_API_URL` | Host for the WebSocket connection (`/api/v1/ws`) | `http://localhost:8000/api/v1` |

The calendar, the WhatsApp connection screen and the live updates use endpoints that are on the backend's [`develop`](https://github.com/GabrielMr10/CRM-AI/tree/develop) branch, so run that branch of CRM-AI to use them.

## Known issues

- **Deal and stage actions:** the app calls `/deals/...` and `/stages/...`, but the backend serves them under `/pipelines/...`, so moving, editing, winning, losing or deleting a deal and editing or deleting a stage return 404.
- **Profile update:** the app sends `PUT /users/me`, but the backend only accepts `PATCH /users/me`.
- **Dashboard:** the cards show fixed placeholder values and are not connected to the API yet.
- **Tests:** there are no automated tests yet.
