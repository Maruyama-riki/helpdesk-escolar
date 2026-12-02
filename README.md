# HelpDesk Escolar

Sistema de chamados de suporte técnico em containers Docker.
Grupo: Gabriel Riki, Joao Gabriel

## Infraestrutura
- **web**: PHP 8.3 + Apache (extensão `pdo_mysql`), build pelo `Dockerfile`. Porta 8080.
- **db**: MySQL 8.0, banco `helpdesk` criado por `banco/init.sql`. Dados guardados no volume `dados-mysql`.
- **phpmyadmin**: gerenciador do banco. Porta 8081.
- **Rede**: `rede-helpdesk` (bridge) liga os três serviços.
- **Volume**: `dados-mysql` mantém os dados mesmo se os containers forem removidos.

## Como executar
1. Instale o Docker Desktop.
2. Clone o repositório e entre na pasta.
3. Copie `.env.example` para `.env` e defina as senhas.
4. Rode: `docker compose up -d --build`
5. Acesse a aplicação em http://localhost:8080 e o phpMyAdmin em http://localhost:8081
6. Para parar: `docker compose down` (use `-v` apenas se quiser apagar os dados).

## Pipeline (GitHub Actions)
O workflow `.github/workflows/docker.yml` roda a cada push na branch `main`:
faz login no Docker Hub, constrói a imagem e publica as tags `latest` e o SHA do commit.
Secrets necessários: `DOCKERHUB_USERNAME` e `DOCKERHUB_TOKEN`.

## Imagem
https://hub.docker.com/r/grtzx/helpdesk-escolar
