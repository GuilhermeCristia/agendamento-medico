# Agendamento Médico

Sistema web para agendamento de consultas médicas, com uma API REST em Node.js/Express, interface em React e banco de dados MySQL.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

## Funcionalidades

- Agendar uma consulta escolhendo data e horário
- Listar as consultas cadastradas
- API REST separada do front-end, com CORS habilitado

## Estrutura

```
agendamento-medico/
├── backend/            # API REST (Express + TypeScript)
│   └── src/
│       ├── config/     # Conexão com o MySQL
│       ├── models/     # Consultas SQL
│       ├── routes/     # Rotas /api/consultas
│       ├── app.ts
│       └── server.ts
└── frontend/           # Interface (React + Vite)
    └── src/
        ├── pages/      # Tela de agendamento
        └── services/   # Cliente da API (axios)
```

## Endpoints

| Método | Rota | Descrição |
| --- | --- | --- |
| GET | `/api/consultas` | Lista todas as consultas |
| POST | `/api/consultas` | Agenda uma nova consulta |

Exemplo de corpo do POST:

```json
{
  "paciente_id": 1,
  "medico_id": 1,
  "data": "2024-07-25T14:00:00",
  "status": "agendado"
}
```

## Como executar

### 1. Banco de dados

```sql
CREATE DATABASE agendamento_medico;
USE agendamento_medico;

CREATE TABLE consultas (
  id INT AUTO_INCREMENT PRIMARY KEY,
  paciente_id INT NOT NULL,
  medico_id INT NOT NULL,
  data DATETIME NOT NULL,
  status VARCHAR(20) NOT NULL
);
```

### 2. Back-end

```bash
cd backend
npm install
cp .env.example .env   # preencha DB_HOST, DB_USER, DB_PASSWORD, DB_NAME e PORT
npm run dev
```

A API sobe em `http://localhost:3000`.

### 3. Front-end

```bash
cd frontend
npm install
npm run dev
```

A interface abre em `http://localhost:5174`.

## Autor

Guilherme Cristian · [LinkedIn](https://www.linkedin.com/in/guilherme-cristian01/) · [GitHub](https://github.com/GuilhermeCristia)
