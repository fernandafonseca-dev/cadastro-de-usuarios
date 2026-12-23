# 👥 User Registration (Cadastro de Usuários)

Web application to add, list and delete users, with its own REST API and a PostgreSQL database.

<img src="https://skillicons.dev/icons?i=html,css,js,nodejs,express,postgres" height="40" alt="html, css, js, nodejs, express, postgres">

## ✨ Features

- Add users with name and email
- List users in alphabetical order
- Delete users directly from the table
- Required field check and feedback messages for each action

## 🛠️ Technologies

- **Front-end:** HTML5, CSS3, JavaScript
- **Back-end:** Node.js, Express, dotenv
- **Database:** PostgreSQL, with parameterized queries through `pg`

## 🚀 How to run

You need [Node.js](https://nodejs.org/) 18 or later and [PostgreSQL](https://www.postgresql.org/).

```bash
git clone https://github.com/fernandafonseca-dev/cadastro-de-usuarios.git
cd cadastro-de-usuarios
npm install
```

Create the table in your database:

```sql
CREATE TABLE users (
    id_user SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL
);
```

Create a `.env` file in the project folder:

```env
PORT=3003
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_USER=your_user
POSTGRES_PASSWORD=your_password
POSTGRES_DB=your_database
```

You can also use a single `DATABASE_URL` instead of the `POSTGRES_*` variables.

Start the application and open `http://localhost:3003`:

```bash
npm start
```

## 🔌 API

| Method | Route | Description | Success |
|:--|:--|:--|:--|
| `GET` | `/users` | Lists all users | `200` |
| `POST` | `/users` | Adds a user | `201` |
| `DELETE` | `/users/:id` | Deletes a user | `200`, or `404` if not found |

Example body for `POST /users`:

```json
{
  "name": "Maria Silva",
  "email": "maria@example.com"
}
```

## 📁 Structure

```text
cadastro-de-usuarios/
├── public/          # Page, CSS and JavaScript
└── src/
    ├── database/    # Connection and queries
    ├── routes/      # API routes
    └── server.js    # Express server
```

## 👩‍💻 Author

**Fernanda Fonseca** · [GitHub](https://github.com/fernandafonseca-dev) · [LinkedIn](https://www.linkedin.com/in/fernanda-fonseca-37b9893b6/) · [Portfolio](https://fatec-jacarei-dsm-portfolio.github.io/ra2581392613004/)
