# GDME Stock — Script SQL do banco de dados

Script SQL (SQL Server, T-SQL) do banco de dados do sistema de estoque **GDME Stock**, criado com o DBeaver. O arquivo principal é o `GDME_STOCK.sql`.

Este repositório guarda a parte de banco de dados do projeto. A aplicação web completa (API FastAPI + front-end) fica no repositório [gdme-estoque](https://github.com/GuilhermeStyvem/gdme-estoque).

## O que o script faz

Ao ser executado, o `GDME_STOCK.sql`:

1. Apaga o banco `GDME_STOCK` se ele já existir e o recria do zero.
2. Cria as 6 tabelas do sistema, com chaves primárias, chaves estrangeiras e restrições de unicidade:
   - `usuario` — usuários do sistema, com e-mail único e tipo de usuário (admin, gerente, operador);
   - `produto` — catálogo de produtos, com preço, categoria e quantidade em estoque;
   - `clientes` — cadastro de clientes, com CPF/CNPJ único;
   - `pedidos` — pedidos vinculados a um cliente e a um usuário;
   - `itens_pedido` — itens de cada pedido, com quantidade, preço unitário e subtotal;
   - `movimentacoes_estoque` — histórico de entradas e saídas de estoque por produto.
3. Insere dados de exemplo em todas as tabelas (usuários, produtos, clientes, pedidos, itens e movimentações) e ajusta o valor total dos pedidos para bater com os itens.
4. Termina com consultas `SELECT` em cada tabela, para conferir o resultado.

## Como executar

Pré-requisito: SQL Server instalado e em execução (local ou em um servidor acessível).

1. Abra o arquivo `GDME_STOCK.sql` em uma ferramenta conectada ao SQL Server, como o DBeaver ou o SQL Server Management Studio (SSMS).
2. Execute o script inteiro.

> Atenção: o script apaga e recria o banco `GDME_STOCK`. Não execute em um banco com dados que você precise manter.

## Relação com o projeto GDME Stock

O sistema web [gdme-estoque](https://github.com/GuilhermeStyvem/gdme-estoque) usa este banco: a API em FastAPI se conecta ao SQL Server e trabalha sobre as tabelas criadas aqui (usuários, produtos, clientes, pedidos, itens e movimentações de estoque).
