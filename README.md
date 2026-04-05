# PostgreSQL para desenvolvimento com Docker

Este repositório contém um comando único para subir um PostgreSQL para uso local de desenvolvimento.

## Comando

```bash
docker run --name curso_postgres_dev --rm -d -p 5432:5432 -e POSTGRES_DB=curso_docker -e POSTGRES_USER=docker_usr -e POSTGRES_PASSWORD=docker_pwd postgres:16
```

## O que este comando cria

- Banco: `curso_docker`
- Usuário: `docker_usr`
- Senha: `docker_pwd`

## Parar o container

```bash
docker stop curso_postgres_dev
```
