# Portfolio API

A Bun and Elysia API that stores English and Portuguese portfolio posts in PostgreSQL through Prisma.

The front end that shows these posts is [portfolio-v2](https://github.com/nivdantas/portfolio-v2).

## Local setup

Install Bun and make a PostgreSQL database available. Set `DATABASE_URL` to its connection string and `ADMIN_SECRET` to a strong token in the process environment. Use `Authorization: Bearer <token>` for write requests.

```sh
bun install --frozen-lockfile
bun --bun run prisma generate
bun --bun run prisma migrate deploy
bun run dev
```

The API listens on port 3000. The migration command applies the checked-in schema to the configured database. The Docker image includes the generated client. Apply migrations separately before starting the container and supply the same environment variables at runtime.

## Posts

| Method | Path | Access |
| --- | --- | --- |
| GET | `/posts/` | Public, newest first |
| GET | `/posts/:slug` | Public |
| POST | `/posts/` | Admin |
| PUT | `/posts/:slug` | Admin |
| DELETE | `/posts/:slug` | Admin |

To create a post, send `slug`, `title_en`, `title_pt`, `content_en`, and `content_pt` as strings. `imageUrl` is optional. To update a post, use its current slug in the URL and send a `slug` in the body. The bilingual fields are optional on update, and an `imageUrl` of `null` clears the image.

## Tests

Run `bun --bun run prisma generate` after installing dependencies, then run `bun run test`. The route tests use a mocked database.

## Em português

API em Bun e Elysia que guarda os posts do portfólio, em inglês e português, num banco PostgreSQL acessado pelo Prisma. As rotas de leitura (`GET`) são públicas. As de escrita (`POST`, `PUT` e `DELETE`) exigem o cabeçalho `Authorization: Bearer <token>` com o valor de `ADMIN_SECRET`. Para rodar localmente, defina `DATABASE_URL` e `ADMIN_SECRET` e siga os comandos de "Local setup". Os testes de rota usam um mock do banco de dados, então não precisam de PostgreSQL. O front-end que mostra esses posts é o [portfolio-v2](https://github.com/nivdantas/portfolio-v2).
