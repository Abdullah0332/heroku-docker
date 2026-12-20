# Heroku Docker

A minimal Express server with a Dockerfile, made to practise deploying a Dockerized Node.js app to Heroku. Every route returns the text "Node JS backend is running".

## Built with

- Node.js and Express
- dotenv
- nodemon for development
- Docker

## Project structure

```
index.js     Express server
Dockerfile   image based on node:alpine
```

## Getting started

Without Docker:

```bash
npm install
npm start
```

`npm run dev` starts the server with nodemon.

With Docker:

```bash
docker build -t heroku-docker .
docker run -p 3000:3000 heroku-docker
```

The server listens on http://localhost:3000 by default.

## Environment variables

| Name | Purpose |
| --- | --- |
| `PORT` | Port the server listens on. Defaults to 3000. Heroku sets it for deployed apps. |

## Status and limitations

- Learning project from 2022. It uses older library versions.
- The repository has no `heroku.yml` or deployment script, so the Heroku steps are manual.
- The base image tag is not pinned to a Node.js version, and there is no `.dockerignore`.
