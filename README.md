# Projeto SQL – Mini-mundo "empresa_db"

Este projeto demonstra a criação e manipulação de um banco de dados relacional MySQL para uma empresa fictícia.

## Estrutura dos arquivos

Execute os scripts na ordem indicada, revisando cada comando antes de rodá-lo em qualquer banco que contenha dados importantes.

| Nº | Arquivo | Descrição |
|---|---|---|
| 01 | `01_create_database.sql` | Cria o banco `empresa_db` somente se ele não existir. |
| 02 | `02_create_tables.sql` | Cria as tabelas Cliente, Produto, Pedido e ItemPedido somente se ainda não existirem. |
| 03 | `3_Insert_data.sql` | Insere dados de exemplo. |
| 04 | `4_Select_QUERIES.sql` | Executa consultas SELECT e JOIN. |
| 05 | `5_Update_data.sql` | Atualiza um registro de exemplo. |
| 06 | `6_Delete_data.sql` | Arquivo reservado para exemplos de exclusão; atualmente está vazio. |

## Segurança e preservação de dados

- Os scripts 01 e 02 não executam `DROP DATABASE` nem `DROP TABLE`; usam `IF NOT EXISTS` para evitar exclusões automáticas.
- `IF NOT EXISTS` não atualiza a estrutura de tabelas já existentes. Alterações de esquema devem ser feitas com migrações revisadas.
- Antes de executar scripts em um banco real, faça backup e confira o banco selecionado no MySQL Workbench.
- Revise cuidadosamente qualquer comando `UPDATE` ou `DELETE` e confirme se a cláusula `WHERE` identifica somente os registros desejados.
- Para reiniciar um ambiente de testes, faça backup e remova manualmente apenas o banco de testes correto. Nunca use comandos destrutivos em bases com dados importantes.

## Como executar

1. Abra o MySQL Workbench.
2. Conecte-se ao servidor local.
3. Confira o nome do banco selecionado.
4. Abra os scripts e execute um de cada vez, na ordem, verificando o resultado de cada etapa.

## Objetivo

Praticar criação de banco e tabelas, inserção, consultas, atualizações, exclusões, integridade referencial e versionamento de scripts SQL.
