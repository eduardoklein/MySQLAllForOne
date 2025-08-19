# MySQL All For One

Projeto desenvolvido durante o curso da Trybe para praticar comandos SQL utilizando o banco de dados Northwind.

## Sumário

- [Sobre o Projeto](#sobre-o-projeto)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Como Executar](#como-executar)
- [Desafios](#desafios)
- [Autores](#autores)

## Sobre o Projeto

Este projeto tem como objetivo aplicar e consolidar conhecimentos em SQL, realizando diversos desafios que envolvem consultas, manipulação e análise de dados no banco Northwind.

## Estrutura do Projeto

- `northwind.sql`: Script para criação e popular o banco de dados Northwind.
- `desafio1.sql` a `desafio27.sql`: Arquivos contendo as soluções dos desafios propostos.
- `docker-compose.yml`: Configuração para rodar o banco de dados em ambiente Docker.
- Arquivos de configuração: `.editorconfig`, `.eslintrc.json`, `.eslintignore`, `.gitignore`, `jest.config.js`, `package.json`.

### Origem dos Arquivos

- Arquivos desenvolvidos por mim: Todos os arquivos de desafio (`desafio1.sql` a `desafio27.sql`).
- Arquivos fornecidos pela Trybe: `northwind.sql`, arquivos de configuração e instruções iniciais.

## Como Executar

1. Clone o repositório.
2. Suba o banco de dados com Docker:
   ```sh
   docker-compose up -d
   ```
3. Importe o banco Northwind:
   ```sh
   docker exec -i <nome_do_container> mysql -u root -p < northwind.sql
   ```
4. Execute os arquivos de desafio utilizando o cliente MySQL.

## Desafios

Cada arquivo `desafioX.sql` contém a solução para um desafio específico. Consulte os arquivos para ver as queries utilizadas.
