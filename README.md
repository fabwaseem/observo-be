# Observo API

REST API behind [Observo](https://github.com/fabwaseem/observo), a feedback board with wallet login. It handles authentication, boards, posts, upvotes and comments.

## Features

- Wallet authentication: the client signs a message, the API recovers the address with ethers and issues a JWT with a 24 hour expiry
- Anonymous visitors get a temporary session cookie, and their activity is linked to their wallet when they sign in
- Boards with a unique slug and one of eight themes (light, dark, retro, cyberpunk, cupcake, aqua, valentine, synthwave)
- Posts with a status (new, work in progress, shipped, cancelled), upvotes and comments
- Lookup by slug for public board and post pages
- JWT route guards, exception filters, request logging and validation
- Swagger documentation
- Kafka producer and consumer modules (kafkajs), configured for a broker on `localhost:9092`
- Prisma with PostgreSQL migrations

## Endpoints

All routes are prefixed with `/api/v1`.

| Resource | Routes |
| --- | --- |
| Auth | `POST /auth/authenticate` |
| Boards | `POST /boards`, `GET /boards`, `GET /boards/:id`, `GET /boards/by-slug/:slug`, `DELETE /boards/:id` |
| Posts | `POST /posts`, `GET /posts`, `GET /posts/:id`, `GET /posts/by-slug/:slug`, `POST /posts/:id/upvote`, `DELETE /posts/:id` |
| Comments | `POST /comments`, `GET /comments`, `GET /comments/:id`, `PATCH /comments/:id`, `DELETE /comments/:id` |

## Tech stack

NestJS 11, TypeScript, Prisma, PostgreSQL, ethers v6, JWT, kafkajs, Swagger.

## Quick start

```bash
git clone https://github.com/fabwaseem/observo-be.git
cd observo-be
npm install
cp .env.example .env      # fill in the values
npx prisma migrate deploy
npm run dev
```

Other scripts: `npm run build`, `npm run start:prod`, `npm run lint`, `npm test`. A `Procfile` is included for platforms that use one.

## Environment variables

| Name | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_SIGNATURE` | Secret used to sign JWTs |
| `FRONTEND_URL` | Origin of the web app, used for CORS |
| `COOKIE_DOMAIN` | Domain for the anonymous session cookie (production) |
| `PORT` | Port to listen on |

## License

[MIT](LICENSE)

Built by [Waseem Anjum](https://fabwaseem.com).
