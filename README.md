# PostgreSQL para Desenvolvimento com Docker

Este repositório disponibiliza uma forma simples, rápida e padronizada de subir um banco PostgreSQL local em container para uso durante o desenvolvimento.

O objetivo é eliminar fricção de setup local e dar autonomia ao time sem instalação manual de banco no sistema operacional.

## Requisitos

- Docker instalado e em execução
- Porta `5432` livre na máquina local

## Comando oficial para subir o banco

```bash
docker run --name curso_postgres_dev --rm -d -p 5432:5432 -e POSTGRES_DB=curso_docker -e POSTGRES_USER=docker_usr -e POSTGRES_PASSWORD=docker_pwd postgres:16
```

## Configuração entregue pelo comando

- Container: `curso_postgres_dev`
- Imagem: `postgres:16`
- Banco de dados: `curso_docker`
- Usuário: `docker_usr`
- Senha: `docker_pwd`
- Porta local: `5432` (mapeada para a `5432` do container)

## Como usar no dia a dia

1. Suba o banco com o comando acima.
2. Conecte sua aplicação usando:
   - Host: `localhost`
   - Port: `5432`
   - Database: `curso_docker`
   - User: `docker_usr`
   - Password: `docker_pwd`
3. Ao finalizar, pare o container:

```bash
docker stop curso_postgres_dev
```

## Observações importantes

- Este setup é voltado para desenvolvimento pontual.
- O uso de `--rm` remove automaticamente o container ao parar.
- Não há persistência de dados garantida, conforme o objetivo deste desafio.
