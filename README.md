# WordPress - Ficha Laboratorial 6

Projeto desenvolvido no âmbito da unidade curricular de Engenharia de Software.

## Descrição

Configuração de um ambiente WordPress utilizando Docker Compose.

A aplicação utiliza três serviços:
- WordPress
- MySQL
- phpMyAdmin

## Funcionalidades

- Instalação do WordPress em português.
- Criação de um site pessoal com Curriculum Vitae.
- Gestão da base de dados através do phpMyAdmin.
- Persistência dos dados através de volumes Docker.

## Execução

É necessário ter o Docker Desktop instalado.

A configuração utiliza um ficheiro `.env` local com as variáveis de ambiente necessárias.

Para iniciar os serviços:

```bash
docker compose up -d

```

## Acesso aos serviços

- WordPress: http://localhost/
- Administração: http://localhost/wp-admin/
- phpMyAdmin: http://localhost:8081/

## Administração WordPress

- Utilizador: admin_miguel
- Palavra-passe: definida localmente durante a instalação (não publicada por segurança).

## Estrutura do projeto

- docker-compose.yml: configuração dos três serviços.
- db/backup.sql: cópia de segurança da base de dados WordPress, preparada para partilha pública.
- Por segurança, o backup não inclui os dados das contas de utilizador nem as sessões de autenticação. Após a restauração, é necessário configurar uma nova conta de administrador.- wp-content/: temas, plugins e ficheiros do WordPress.

## Autor

Miguel Monteiro de Aguiar

Licenciatura em Engenharia de Telecomunicações e Informática — ISCTE
