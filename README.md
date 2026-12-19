# WordPress – Ficha 6 (Engenharia de Software)

Instância WordPress com o meu CV, a correr em contentores Docker (WordPress + MySQL + phpMyAdmin) com Docker Compose.

## Estrutura

    WordPress/
    |-- docker-compose.yml
    |-- db/
    |   `-- backup.sql      <- mysqldump da base de dados
    |-- wp-content/         <- temas, plugins e uploads
    `-- README.md

## Acessos

| Serviço    | URL                        | Porta |
|------------|----------------------------|-------|
| WordPress  | http://localhost           | 80    |
| wp-admin   | http://localhost/wp-admin/ | 80    |
| phpMyAdmin | http://localhost:8081      | 8081  |

**Credenciais do wp-admin**
- Utilizador: admin
- Password: guxEWlISC@#mSJrSeE

## Como executar

    docker compose up -d